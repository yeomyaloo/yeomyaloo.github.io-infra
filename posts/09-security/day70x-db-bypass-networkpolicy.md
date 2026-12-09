---
title: "Day 70 번외. DB 우회 접속 차단 — NetworkPolicy가 막는 것과 못 막는 것"
date: 2026-12-08T21:57:18+09:00
weight: 74
tags: ["security", "kubernetes", "networkpolicy", "rbac", "database"]
summary: "DB 파드는 게이트웨이에서 온 접속만 받게 NetworkPolicy로 막고, 정책이 못 막는 kubectl exec·port-forward 는 RBAC와 감사 로그로 다룬다. 결과는 모두 kind CI 실측."
image: "./images/day70x-db-bypass-paths.svg"
draft: false
---
> **Chapter 9 · 보안 (번외)** | 난이도 ★★★★☆ | 예상 소요 1 ~ 2시간 (kind 클러스터 하나, 비용 없음)

> 📦 오늘 쓰는 매니페스트·스크립트는 전부 [db-security-labs](https://github.com/yeomyaloo/db-security-labs) 저장소의 `bypass-block-lab/k8s/` 폴더에 있고, GitHub Actions에서 kind로 매번 돌려 결과를 확인합니다. 아래 결과 표는 모두 그 CI 실행에서 나온 값입니다.

## 🎯 오늘의 목표

- DB 접근제어 솔루션(게이트웨이)을 넣을 때 **"우회 접속"** 이 무엇이고 왜 반드시 같이 막아야 하는지 설명할 수 있다
- Day 70의 NetworkPolicy로 **"DB 파드는 게이트웨이 파드에서 온 접속만 받는다"** 를 걸고, 다른 네임스페이스·같은 네임스페이스에서의 직접 접속이 막히는 것을 확인할 수 있다
- **`kubectl exec`·`kubectl port-forward` 는 NetworkPolicy를 거치지 않는다**는 것을 실측으로 확인하고, 그 이유를 API 서버 → kubelet 경로로 설명할 수 있다
- 그 두 경로를 **RBAC(`pods/exec`·`pods/portforward`)** 로 줄이고, Day 73의 **감사 로그**로 누가 했는지 남기는 구성을 설명할 수 있다

---

## 1. 왜 "우회 접속"인가?

DB 접근제어 솔루션은 크게 두 방식이 있습니다.

| 방식 | 어떻게 | 장점 | 약점 |
|---|---|---|---|
| **게이트웨이(프록시)** | 사용자는 DB가 아니라 게이트웨이에 접속하고, 게이트웨이가 DB로 이어 주며 쿼리를 기록·통제 | DB 서버에 아무것도 안 깔아도 됨 | **DB 주소를 아는 사람이 게이트웨이를 건너뛰면 통제·기록 밖** |
| 에이전트 | DB 서버에 에이전트를 설치해 DB 안에서 보고 막음 | 우회가 어려움 | DB 서버마다 설치·호환성 관리 |

게이트웨이 방식에서 "DB 주소로 바로 붙기"는 공격 기법이라기보다 **설정 누락**입니다. 그래서 도입할 때 반드시 함께 하는 일이 **"DB는 게이트웨이에서 온 접속만 받는다"** 는 설정이고, 보통 세 겹으로 겁니다.

| 겹 | VM·물리 서버 | 쿠버네티스 |
|---|---|---|
| ① 네트워크 | DB 서버 방화벽, 클라우드 보안 그룹 | **NetworkPolicy** ← 오늘 |
| ② DB 자체 설정 | Oracle `TCP.INVITED_NODES`, SQL Server 로그온 트리거 | 같음 |
| ③ 감사(탐지) | DB 감사 로그의 접속 IP | 같음 + **API 서버 감사 로그** ← 오늘 |

VM 판(Docker로 Oracle·SQL Server 두 DB를 띄워 세 겹을 모두 걸어 본 실습)은 [bypass-block-lab README](https://github.com/yeomyaloo/db-security-labs/tree/main/bypass-block-lab)에 정리해 두었습니다. 거기서 얻은 결론 하나가 오늘의 출발점입니다.

> **방화벽으로 막힌 접속은 DB 로그에 아무것도 남지 않았고, 허용 목록에 넣어 둔 localhost 우회는 끝까지 막히지 않아 감사 기록으로만 잡혔다.**
> 차단은 길을 막고, 탐지는 막지 못한 길을 보여 준다.

쿠버네티스로 옮기면 이 "막지 못한 길"이 무엇일까요? 오늘 그걸 직접 확인합니다.

---

## 2. 개념 — NetworkPolicy가 보는 것과 보지 못하는 것

![NetworkPolicy가 막는 길, 못 막는 길](./images/day70x-db-bypass-paths.svg)

Day 70에서 정리했듯이 NetworkPolicy는 **파드 ↔ 파드(그리고 외부 IP) 사이의 L3/L4 트래픽**을 CNI가 걸러 내는 규칙입니다. 그런데 DB 파드에 닿는 길은 파드 네트워크만 있는 게 아닙니다.

| 경로 | 지나는 곳 | NetworkPolicy 대상? |
|---|---|---|
| 다른 파드 → DB Service → DB 파드 | 파드 네트워크(CNI) | ✅ |
| `kubectl exec` 로 DB 파드 안에서 `127.0.0.1` | 사용자 → **API 서버 → kubelet** → 컨테이너 안 프로세스 | ❌ 파드 안의 loopback은 정책 대상이 아님 |
| `kubectl port-forward` | 사용자 → **API 서버 → kubelet** → 파드 네트워크 네임스페이스 안에서 `localhost:1433` | ❌ kubelet이 파드 안쪽에서 연결을 엶 |

그래서 오늘의 가설은 이렇습니다.

1. NetworkPolicy를 걸면 **다른 파드에서 DB로 바로 가는 길**은 막힌다 (같은 네임스페이스라도).
2. `exec`·`port-forward` 는 정책과 상관없이 통과하고, DB에는 **`127.0.0.1`** 로 보인다.
3. 2번은 네트워크가 아니라 **쿠버네티스 권한(RBAC)** 으로 막아야 한다.

---

## 3. 실습 설계

```text
namespace apps                         namespace db
┌─────────────┐                        ┌───────────────────────────────────────┐
│ analyst     │ ──▶ db-gateway:1433 ──▶│ db-gateway (HAProxy) ──▶ mssql:1433    │
│ bypass      │ ─────────────────────▶ │                          (app=mssql)  │
└─────────────┘                        │ bypass-same-ns ─────────▶             │
                                       └───────────────────────────────────────┘
kubectl exec / port-forward ──▶ API 서버 ──▶ kubelet ──▶ mssql 파드 안
```

| 경로 이름 | 누가 | 어디로 |
|---|---|---|
| `gw` | `apps/analyst` | `db-gateway.db.svc` (정상 경로) |
| `direct` | `apps/bypass` | `mssql.db.svc` (다른 네임스페이스에서 우회) |
| `same-ns` | `db/bypass-same-ns` | `mssql.db.svc` (같은 네임스페이스, 다른 라벨) |
| `exec-local` | `kubectl exec` | DB 파드 안에서 `127.0.0.1` |
| `port-fwd` | `kubectl port-forward` | 내 PC `127.0.0.1:14330` → DB 파드 |

모든 접속은 같은 업무 계정(`lab_app`)으로 이 쿼리를 실행합니다.

```sql
SELECT 'ADDR=' + CONVERT(varchar(48), CONNECTIONPROPERTY('client_net_address'))
```

`CONNECTIONPROPERTY('client_net_address')` 는 **DB가 본 접속 출발지**입니다. DB 감사 로그에 찍히는 IP와 같은 값이라, "이 접속이 감사에 어떻게 보일까"를 바로 확인할 수 있습니다.

단계는 세 개입니다.

| 단계 | 상태 |
|---|---|
| `none` | 정책 없음 |
| `netpol` | NetworkPolicy 적용 |
| `rbac` | NetworkPolicy 유지 + `exec`·`port-forward` 를 **보기 권한만 있는 사용자 `dev`** 로 다시 시도 |

---

## 4. 실습 ① 클러스터와 워크로드

kind 기본 CNI(kindnet)는 **v0.24부터 NetworkPolicy를 지원**합니다(Day 70 3장). 이번 CI는 kind v0.33.0, Kubernetes v1.37에서 돌았습니다.

```bash
git clone https://github.com/yeomyaloo/db-security-labs && cd db-security-labs/bypass-block-lab/k8s
kind create cluster --name bypass-lab --wait 180s
kubectl apply -f lab.yaml
```

`lab.yaml` 의 핵심만 보면 이렇습니다.

```yaml
# 게이트웨이: HAProxy TCP 프록시. 원래 접속자 IP를 자기 로그에 남긴다
apiVersion: v1
kind: ConfigMap
metadata: {name: db-gateway, namespace: db}
data:
  haproxy.cfg: |
    global
      log stdout format raw local0
    defaults
      mode tcp
      log global
      option tcplog
      timeout connect 5s
      timeout client 1h
      timeout server 1h
    frontend mssql
      bind :1433
      default_backend mssql
    backend mssql
      server mssql mssql.db.svc.cluster.local:1433
---
# 접속 시도용 파드 3개 (sqlcmd 가 들어 있는 mssql 이미지를 sleep 으로)
apiVersion: v1
kind: Pod
metadata: {name: bypass, namespace: apps, labels: {role: client}}
spec:
  containers: [{name: c, image: "mcr.microsoft.com/mssql/server:2022-latest", command: ["sleep", "infinity"]}]
```

> 💡 접속 파드에 DB 서버 이미지를 쓴 건 `sqlcmd` 가 이미 들어 있어서입니다. 실제 실습장에서는 클라이언트 도구만 있는 작은 이미지를 쓰는 게 맞습니다.

---

## 5. 실습 ② NetworkPolicy — 게이트웨이 라벨만 허용

```yaml
# k8s/netpol.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: mssql-gateway-only, namespace: db}
spec:
  podSelector: {matchLabels: {app: mssql}}     # 이 정책이 지키는 파드: DB
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {matchLabels: {app: db-gateway}}   # 같은 네임스페이스의 게이트웨이만
      ports: [{port: 1433, protocol: TCP}]
```

읽는 법(Day 70 2장 복습):

- `podSelector` 가 `app=mssql` 파드를 고르는 순간 그 파드의 Ingress는 **기본 거부**가 되고, 아래 `ingress` 에 적은 것만 열립니다.
- `from` 에 `namespaceSelector` 없이 `podSelector` 만 쓰면 **정책과 같은 네임스페이스(db)의** 파드만 뜻합니다. 그래서 `apps` 네임스페이스는 라벨이 무엇이든 막힙니다.
- 같은 `db` 네임스페이스라도 **라벨이 `app=db-gateway` 가 아니면** 막힙니다. 네임스페이스는 경계가 아니라는 점이 핵심입니다.

> ⚠️ 이 정책은 **라벨을 믿습니다.** `db` 네임스페이스에 파드를 만들 수 있는 사람이 `app: db-gateway` 라벨을 붙인 파드를 띄우면 통과합니다. 그래서 "누가 db 네임스페이스에 파드를 만들 수 있나"도 RBAC로 함께 좁혀야 합니다(Day 69 PSA, Day 19 RBAC).

---

## 6. 실습 ③ 다섯 가지 접속 — 결과

```bash
bash e2e.sh   # 위 단계를 전부 자동으로: 클러스터 → none/netpol/rbac × 접속 → check.py 로 기대값 비교
```

### 6-1. 정책 없음 vs NetworkPolicy

CI(e2e) 실행 결과 그대로입니다. 파드 IP는 `gateway 10.244.0.6`, `analyst 10.244.0.7`, `bypass 10.244.0.8`, `bypass-same-ns 10.244.0.9` 였습니다.

```text
RESULT none gw OK 10.244.0.6
RESULT none direct OK 10.244.0.8
RESULT none same-ns OK 10.244.0.9
RESULT none exec-local OK 127.0.0.1
RESULT none port-fwd OK 127.0.0.1
RESULT netpol gw OK 10.244.0.6
RESULT netpol direct FAIL Login_timeout_expired
RESULT netpol same-ns FAIL Login_timeout_expired
RESULT netpol exec-local OK 127.0.0.1
RESULT netpol port-fwd OK 127.0.0.1
```

| 경로 | 정책 없음 | NetworkPolicy | DB가 본 출발지 |
|---|---|---|---|
| `gw` | 성공 | 성공 | 게이트웨이 파드 `10.244.0.6` |
| `direct` (다른 ns) | 성공 | **차단** | `10.244.0.8` |
| `same-ns` (같은 ns) | 성공 | **차단** | `10.244.0.9` |
| `exec-local` | 성공 | **성공** | `127.0.0.1` |
| `port-fwd` | 성공 | **성공** | `127.0.0.1` |

가설 1·2가 그대로 나왔습니다. 몇 가지를 더 읽어 보면:

- **차단은 "거절"이 아니라 "무응답"이었습니다.** 막힌 두 접속의 오류는 `Login timeout expired`. 패킷이 조용히 버려져 클라이언트가 10초(`-l 10`)를 기다리다 포기한 것입니다. 장애 문의가 "DB가 느리다/안 붙는다"로 들어온다면 NetworkPolicy부터 의심할 이유입니다.
- **게이트웨이 경유 접속은 DB에 게이트웨이 IP로만 보였습니다.** 실제 사용자 `analyst(10.244.0.7)` 는 게이트웨이(HAProxy) 로그에만 있습니다. 그래서 DB 감사와 게이트웨이 기록을 **합쳐야** "누가"가 완성됩니다. 접근제어 솔루션이 자체 로그를 갖는 이유입니다.
- kind에서는 NAT가 없어 **DB가 실제 파드 IP를 봤습니다.** CNI나 서비스 메시 구성에 따라 노드 IP나 프록시 IP로 보일 수도 있으니, 운영 환경에서는 감사 룰을 쓰기 전에 이 쿼리로 먼저 확인합니다.
- `exec`·`port-forward` 가 둘 다 `127.0.0.1` 이라는 건, **DB 감사만 봐서는 둘을 구분할 수도, 누가 했는지 알 수도 없다**는 뜻입니다.

### 6-2. RBAC로 exec·port-forward 막기

`exec` 와 `port-forward` 는 API 서버에 대한 요청입니다. 권한으로 보면 **`pods/exec`, `pods/portforward` 하위 리소스에 대한 `create`** 입니다. DB 네임스페이스를 "보기만" 하는 역할을 만들고, 두 하위 리소스는 일부러 빼 둡니다.

```yaml
# k8s/rbac.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: db-viewer, namespace: db}
rules:
  - apiGroups: [""]
    resources: [pods, pods/log, services]
    verbs: [get, list, watch]
  # pods/exec, pods/portforward 는 일부러 넣지 않는다
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: dev-db-viewer, namespace: db}
subjects:
  - {kind: User, name: dev, apiGroup: rbac.authorization.k8s.io}
roleRef: {kind: Role, name: db-viewer, apiGroup: rbac.authorization.k8s.io}
```

kind의 관리자 인증서로 `--as=dev` 를 붙이면 **사용자 dev 를 가장(impersonate)** 해서 시험할 수 있습니다.

```bash
kubectl auth can-i get pods -n db --as=dev                  # yes
kubectl auth can-i create pods/exec -n db --as=dev          # no
kubectl auth can-i create pods/portforward -n db --as=dev   # no
kubectl --as=dev -n db exec <mssql 파드> -- /opt/mssql-tools18/bin/sqlcmd ...
kubectl --as=dev -n db port-forward pod/<mssql 파드> 14330:1433
```

CI 실행 결과 그대로입니다(NetworkPolicy는 그대로 둔 상태).

```text
CANI dev get_pods yes
CANI dev create_pods/exec no
CANI dev create_pods/portforward no
RESULT rbac gw OK 10.244.0.6
RESULT rbac exec-local FAIL Forbidden
    | error: unable to upgrade connection: pods "mssql-d78c86d64-87hbp" is forbidden: User "dev" cannot create resource "pods/exec" in API group "" in the namespace "db"
RESULT rbac port-fwd FAIL Forbidden
    | error: error upgrading connection: unable to upgrade connection: pods "mssql-d78c86d64-87hbp" is forbidden: User "dev" cannot create resource "pods/portforward" in API group "" in the namespace "db"
```

| 경로 | NetworkPolicy만 | + RBAC(`dev`) |
|---|---|---|
| `gw` | 성공 | 성공 (게이트웨이는 파드 네트워크라 RBAC와 무관) |
| `exec-local` | 성공 (`127.0.0.1`) | **거절** — `cannot create resource "pods/exec"` |
| `port-fwd` | 성공 (`127.0.0.1`) | **거절** — `cannot create resource "pods/portforward"` |

이번에는 **DB까지 가지도 못했습니다.** 거절은 API 서버에서 일어나므로 DB 로그에는 아무것도 없고, 흔적은 API 서버(감사 로그)에만 남습니다. 확인 항목 21개(13칸 + `can-i` 3개 + 7장의 감사 4개 + 게이트웨이 기록)가 모두 기대와 일치했습니다.

실제로 부딪혀 알게 된 것도 있습니다(8장 트러블슈팅).

- 거절 문구가 흔히 보던 `Error from server (Forbidden)` 이 아니라 **`unable to upgrade connection: … is forbidden`** 이었습니다. exec·port-forward 는 연결을 스트림으로 **업그레이드**하는 요청이라 그 단계에서 거절됩니다.
- `port-forward` 로 연 포트에 붙은 클라이언트(sqlcmd)는 거절 사유를 모른 채 **타임아웃**으로만 끝났고, 거절 사유는 port-forward 쪽 로그에만 있었습니다. 처음에는 "port-forward 는 첫 접속 때 API 서버에 요청해서 거절이 늦게 난다"고 추정했는데, 7장의 감사 로그 시각을 보니 **실행 직후에 이미 거절**돼 있었습니다. 추정은 틀렸고, 원인은 위의 소문자 `forbidden` 하나였습니다.

---

## 7. 누가 했는지 남기기 — API 서버 감사 로그

RBAC로 줄여도 **운영자·DBA처럼 exec 권한이 꼭 필요한 사람**은 남습니다. 그 사람들의 접속은 DB에 `127.0.0.1` 로만 보이므로, 기록은 API 서버 쪽에서 남겨야 합니다. 이 실습에서는 클러스터를 만들 때부터 감사 로그를 켜 둡니다(Day 73 7-3의 방법 A).

### 7-1. 감사 정책 — 파드 안으로 들어가는 요청만

```yaml
# k8s/audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]
rules:
  - level: Metadata
    resources:
      - group: ""
        resources: ["pods/exec", "pods/attach", "pods/portforward"]
  - level: None
```

실습용이라 나머지는 `None` 으로 껐습니다. 실제 클러스터라면 Day 73의 전체 정책에 이 규칙을 **Secret 규칙 아래, 일반 쓰기 규칙보다 위**에 넣습니다. `Metadata` 레벨이면 **누가 · 언제 · 어느 파드에 · 어디서(sourceIPs) · 결과 코드**가 남고 본문은 남지 않습니다.

### 7-2. kind 설정 — 러너 → 노드 → API 서버

```yaml
# k8s/kind.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraMounts:                       # 내 PC(러너) → 노드 컨테이너
      - hostPath: ./audit-policy.yaml
        containerPath: /etc/kubernetes/policies/audit-policy.yaml
        readOnly: true
    kubeadmConfigPatches:              # 노드 → kube-apiserver static Pod
      - |
        apiVersion: kubeadm.k8s.io/v1beta4
        kind: ClusterConfiguration
        apiServer:
          extraArgs:
            - {name: audit-policy-file, value: /etc/kubernetes/policies/audit-policy.yaml}
            - {name: audit-log-path, value: /var/log/kubernetes/audit/audit.log}
          extraVolumes:
            - {name: audit-policies, hostPath: /etc/kubernetes/policies, mountPath: /etc/kubernetes/policies, readOnly: true, pathType: DirectoryOrCreate}
            - {name: audit-logs, hostPath: /var/log/kubernetes/audit, mountPath: /var/log/kubernetes/audit, readOnly: false, pathType: DirectoryOrCreate}
```

Day 73은 버전 없는 map 형식 패치를 썼는데, 여기서는 Kubernetes v1.37의 kubeadm `v1beta4` 형식(`extraArgs` 가 `name`/`value` 리스트)을 **명시**했습니다. 이 설정으로 CI에서 감사 로그가 생성되는 것을 확인했습니다.

### 7-3. 결과 — DB가 못 본 "누가"

실습이 끝나면 노드에서 감사 로그를 꺼내 DB 파드 대상 요청만 요약합니다(`k8s/audit_summary.py`. 한 요청이 여러 단계로 찍히면 `auditID` 로 묶어 마지막 단계만 씁니다).

```bash
docker exec bypass-lab-control-plane cat /var/log/kubernetes/audit/audit.log > out/audit.log
python3 audit_summary.py out/audit.log <mssql 파드 이름>
```

CI 실행 결과에서 접속 시도 구간만 옮겼습니다(앞쪽 두 줄은 준비 단계의 계정 생성 exec이라 생략).

```text
AUDIT 2026-12-08T13:14:53.329523Z exec user=kubernetes-admin as=- code=101 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
AUDIT 2026-12-08T13:14:53.400975Z portforward user=kubernetes-admin as=- code=101 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
AUDIT 2026-12-08T13:15:26.161549Z exec user=kubernetes-admin as=- code=101 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
AUDIT 2026-12-08T13:15:26.237609Z portforward user=kubernetes-admin as=- code=101 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
AUDIT 2026-12-08T13:15:30.585824Z exec user=kubernetes-admin as=dev code=403 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
AUDIT 2026-12-08T13:15:30.588570Z exec user=kubernetes-admin as=dev code=403 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
AUDIT 2026-12-08T13:15:30.631270Z portforward user=kubernetes-admin as=dev code=403 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
AUDIT 2026-12-08T13:15:30.634047Z portforward user=kubernetes-admin as=dev code=403 src=172.18.0.1 pod=mssql-d78c86d64-bjjc8
```

| 시각 | 무엇 | 감사에 남은 것 | DB가 본 것 |
|---|---|---|---|
| 13:14:53 | `none` 단계 exec · port-forward | `user=kubernetes-admin`, `code=101`, 출발 `172.18.0.1` | `127.0.0.1` |
| 13:15:26 | `netpol` 단계 exec · port-forward | 위와 같음 — **NetworkPolicy가 있어도 그대로 성공** | `127.0.0.1` |
| 13:15:30 | `rbac` 단계 `--as=dev` | `user=kubernetes-admin`, **`as=dev`**, **`code=403`** | 없음 (DB까지 못 감) |

읽는 법:

- `code=101` 은 HTTP **Switching Protocols**, 즉 스트림 업그레이드 성공입니다. exec·port-forward 가 실제로 열렸다는 뜻입니다.
- `--as=dev` 로 시도한 요청은 **실제 인증된 사용자(`kubernetes-admin`)와 가장한 사용자(`dev`)가 둘 다** 남습니다. 가장(impersonation)도 감사에서 숨겨지지 않습니다.
- 거절 1번에 기록이 **2줄씩**(약 3ms 간격) 남았습니다. kubectl 이 WebSocket 으로 실패한 뒤 SPDY 로 한 번 더 시도하기 때문으로 보입니다(추정, CI에서는 줄 수만 확인).
- 이 시각들을 DB 감사의 `127.0.0.1` 로그인 시각과 맞추면 "그 시각에 DB 파드로 exec한 사람"이 나옵니다. VM 판에서 DB 감사(`HOST=127.0.0.1`)와 서버 접속 기록을 맞추던 것과 같은 구조입니다.
- 이 기록 덕분에 처음 세웠던 추정 하나("port-forward 는 첫 접속 때 거절된다")가 틀렸다는 것도 알게 됐습니다. `dev` 의 port-forward 는 exec 거절 45ms 뒤, 접속 시도(4초 뒤)보다 훨씬 앞서 이미 403 이었습니다.

정리하면 쿠버네티스에서의 세 겹은 이렇게 됩니다.

| 경로 | ① 막는 것 | ③ 남는 곳 |
|---|---|---|
| 다른 파드 → DB | NetworkPolicy | (막히면) 아무 데도 안 남음 — CNI 정책 로그를 켜야 보임 |
| 게이트웨이 경유 | — (정상) | 게이트웨이 로그(원래 사용자) + DB 감사(게이트웨이 IP) |
| `kubectl exec` / `port-forward` | **RBAC** | **API 서버 감사 로그** + DB 감사(`127.0.0.1`) |

---

## 8. 트러블슈팅

K8s 판 NetworkPolicy 단계는 첫 CI에서 통과했고, RBAC 단계는 한 번 실패했습니다. 아래는 그 실패, **VM 판에서 실제로 겪은 것**, K8s 판을 만들며 확인한 지점입니다.

| 증상 | 원인 | 해결 |
|---|---|---|
| RBAC로 막았는데 판정이 `FAIL unknown` / `Login timeout expired` | 거절 문구가 `Error from server (Forbidden)` 이 아니라 `unable to upgrade connection: … is forbidden`(소문자). 처음엔 port-forward 가 늦게 거절된다고 추정했으나 감사 로그 시각으로 반증됨 | 거절 판정을 `is forbidden` 대소문자 무시로 — [casebook 사례 14](https://github.com/yeomyaloo/db-security-labs/tree/main/troubleshooting-casebook) |
| NetworkPolicy를 걸었는데 아무것도 안 막힘 | CNI가 정책을 지원하지 않음(오래된 kind, flannel 등) | `kind version` 이 v0.24 이상인지, Day 70 3장의 확인 절차 |
| 막힌 접속이 "거절"이 아니라 한참 뒤 `Login timeout expired` | 정책은 패킷을 **버림(drop)**. 클라이언트는 응답을 기다리다 시간 초과 | 정상 동작. 장애 대응 시 "느림/타임아웃" 이면 정책부터 확인 |
| 게이트웨이까지 막혀 정상 접속도 안 됨 | 게이트웨이 파드 라벨이 정책의 `from.podSelector` 와 다름, 또는 게이트웨이가 다른 네임스페이스인데 `namespaceSelector` 없음 | `kubectl get pod -n db --show-labels` 로 라벨 비교 |
| (VM 판) 허용 목록을 켜자 정상 접속까지 `ORA-12514` | Oracle 허용 목록에 **DB 서버 자신의 IP** 가 빠져 서비스 등록이 거절됨 | 허용 목록에 DB 자신 추가 — [casebook 사례 12](https://github.com/yeomyaloo/db-security-labs/tree/main/troubleshooting-casebook) |
| (VM 판) 방화벽이 막았는데 보고서는 "근거 없음" | 카운터를 읽는 스크립트가 규칙을 초기화함 | 근거를 읽는 도구는 읽기 전용으로 — [casebook 사례 13](https://github.com/yeomyaloo/db-security-labs/tree/main/troubleshooting-casebook) |

---

## 9. 핵심 정리

- 게이트웨이 방식 DB 접근제어는 **"DB는 게이트웨이에서 온 접속만 받는다"** 가 함께 걸려야 의미가 있다
- K8s에서 ①은 **NetworkPolicy**: DB 파드 Ingress를 게이트웨이 **파드 라벨**로만 허용. 같은 네임스페이스라도 라벨이 다르면 막힌다
- 막힌 접속은 drop이라 클라이언트에는 **타임아웃**으로 보이고, DB에는 **아무 흔적도 없다**
- **`kubectl exec`·`port-forward` 는 NetworkPolicy를 거치지 않는다.** API 서버 → kubelet → 파드 안이라 DB에는 `127.0.0.1` 로 보인다
- 그 두 경로는 **RBAC(`pods/exec`·`pods/portforward` 의 `create`)** 로 줄이고, 남은 사람은 **API 서버 감사 로그**로 기록한다. 감사에는 사용자·가장한 사용자·시각·출발 IP·결과 코드(성공 `101`, 거절 `403`)가 남는다
- DB 감사만으로는 "누가"가 완성되지 않는다: 게이트웨이 로그(원래 사용자) + API 감사(exec한 사람)를 **합쳐서** 본다

---

## 10. 셀프 체크

<details>
<summary>Q1. NetworkPolicy의 <code>from</code> 에 <code>podSelector</code> 만 쓰면 어느 네임스페이스의 파드를 뜻하나?</summary>

**정책이 있는 네임스페이스**의 파드만 뜻합니다. 다른 네임스페이스의 파드를 허용하려면 같은 `from` 항목 안에 `namespaceSelector` 를 함께 써야 합니다(Day 70 2-3의 AND/OR 주의). 그래서 오늘 정책에서는 `apps` 네임스페이스의 파드가 라벨과 상관없이 막혔습니다.
</details>

<details>
<summary>Q2. NetworkPolicy를 걸었는데도 <code>kubectl port-forward</code> 로 DB에 붙을 수 있었던 이유는?</summary>

port-forward는 사용자 → API 서버 → kubelet 경로로 가고, **kubelet이 파드의 네트워크 네임스페이스 안에서** `localhost:1433` 으로 연결을 엽니다. 파드 사이 트래픽이 아니므로 NetworkPolicy 대상이 아니고, DB에는 `127.0.0.1` 로 보입니다. 막으려면 `pods/portforward` 권한을 빼야 합니다.
</details>

<details>
<summary>Q3. 막힌 직접 접속이 "Connection refused"가 아니라 "Login timeout expired"로 끝난 이유는?</summary>

NetworkPolicy는 허용되지 않은 패킷을 **조용히 버립니다(drop)**. 거절(RST)을 돌려주지 않으므로 클라이언트는 응답을 기다리다 로그인 타임아웃(여기서는 `-l 10`, 10초)에 걸립니다. VM 판에서 iptables `REJECT` 로 막았을 때와 오류 모양이 다른 이유이기도 합니다.
</details>

<details>
<summary>Q4. exec 권한이 꼭 필요한 DBA가 DB 파드 안에서 접속하면, 그 사실은 어디에 어떻게 남나?</summary>

DB 감사에는 업무 계정의 로그인이 **`127.0.0.1`** 에서 온 것으로만 남습니다. 누가 했는지는 **API 서버 감사 로그**의 `pods/exec` 요청(사용자·시각·파드·출발 IP)에 남습니다. 두 기록을 시각으로 맞춰야 "누가 DB 안에서 접속했나"가 나옵니다.
</details>

<details>
<summary>Q5. 이 NetworkPolicy를 무력화할 수 있는 가장 간단한 방법과 그 대비책은?</summary>

`db` 네임스페이스에 파드를 만들 수 있는 사람이 `app: db-gateway` 라벨을 붙인 파드를 띄우는 것입니다. 정책은 라벨을 믿기 때문입니다. 대비책은 `db` 네임스페이스의 파드 생성 권한을 RBAC로 좁히고, 게이트웨이처럼 특별한 라벨은 승인된 배포 경로(GitOps, 어드미션 정책)로만 붙게 하는 것입니다.
</details>

---

## ⏭️ 다음 — [Day 71. 시크릿·인증서 — OpenBao/Vault, cert-manager](day71-vault-cert-manager.md)

오늘은 DB 앞의 **길**을 좁혔습니다. Day 71에서는 그 DB에 들어가는 **열쇠** — DB 비밀번호를 사람마다 짧게 발급하는 OpenBao의 **동적 DB 자격 증명** — 을 다룹니다. 길과 열쇠를 함께 좁히면 우회할 여지가 더 줄어듭니다.
