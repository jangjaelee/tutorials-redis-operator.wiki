---

2022.06. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

## Introduction

Spothome에서 제작한 Redis Operator는 Kubernetes cluster에서 Redis Sentinel 설정을 만들고 감독하는 Open Source를 지원하는 Redis Community를 위한 Golang-based Redis Operator 입니다.

Cloud 및 Bare-metal 환경에서 모범 사례를 사용하여 Redis Cluster 설정을 생성할 수 있으며, [redis-exporter](https://github.com/oliver006/redis_exporter)를 사용하여 내장된 모니터링 기능을 제공합니다.

&nbsp;

## Supported Type

Redis Operator by spotahome은 Redis Sentinel을 지원합니다.

### **Redis Sentinel?**

Redis Sentinel은 장애 발생시 운영 서비스에 영향이 발생하지 않도록 고가용성(HA)를 지원하며, Redis master를 모니터링 하고 자동 장애 극봅 조치(failover)를 제공하는 서비스이며, 주요 기능은 다음과 같습니다.

- 모니터링(monitoring) : Sentinel은 master와 replica nodes가 제대로 동작하는지 지속적으로 감시하는 기능
- 자동 장애조치(failover) : Redis master가 예기치 않은 상황으로 다운될 경우 replica를 새로운 master로 승격시킴
- 알림(notification) : Sentinel은 Redis instances가 failover 되었을때 Pub/Sub으로 애플리케이션(클라이언트)에게 알리거나 스크립트로 관리자에게 Email 또는  SMS 알림을 보낼수 있음

![Redis_Sentinel-02.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis_Sentinel-02.png)

[이미지 출처] [http://intro2libsys.com/focused-redis-topics/day-two/ha-redis-sentinel](http://intro2libsys.com/focused-redis-topics/day-two/ha-redis-sentinel)

&nbsp;

## Supported Features

Redis Operator가 지원하는 기능으로 다음과 같은 것들이 있습니다.

- Redis Sentinel (replication mode의 failover)
- Redis Exporter를 사용한 내장 모니터링 지원으로 자세한 통찰력 제공
- PVC Template을 사용한 동적 스토리지 프로비저닝
- Redis Sentinel 설정에 대한 암호 및 암호 없는 지원
- 기존 Redis 인스턴스의 Bootstrapping
- Redis와 Sentinel에 대한 사용자 정의 구성 및 shutdown 스크립트
- 다음과 같은 몇 가지 Kubernetes 기반 object 지원
    - NodeSelector
    - Affinity
    - Resource and Limits
    - Tolerations
    - SecutiryContext
    - Storage

&nbsp;

## Architecture

![Redis-Operator_architecture_spotahome-01.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis-Operator_architecture_spotahome-01.png)

[이미지 출처] [https://product.spotahome.com/redis-operator-for-kubernetes-released-9c6775e7da9b](https://product.spotahome.com/redis-operator-for-kubernetes-released-9c6775e7da9b)

&nbsp;

## Prerequisites

- Kubernetes cluster v1.11+
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) command-line tool
- [helm](https://helm.sh/) command-line tool v3.0+
- [Persistent Volume](https://kubernetes.io/ko/docs/concepts/storage/persistent-volumes/)
- [Prometheus Operator](https://prometheus-operator.dev/) (option - to use ServiceMonitor)
- [Grafana](https://grafana.com/docs/grafana/next/setup-grafana/installation/kubernetes/) (option - to view metric on Grafana Dashboard)
- [External Load Balancer](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/) (option - to use External Endpoint of Redis) - 필자는  [MetalLB](https://metallb.universe.tf/)를 사용함

✅  ***Prometheus Operator 설치와 소개는 아래 링크를 참조하세요.***

[Prometheus Operator for Beginner](https://awx.notion.site/Prometheus-Operator-for-Beginner-18b4a0914d7a40c9b73997e46b12d27d)

✅ ***MetalLB 설치와 소개는 아래 링크를 참조하세요.***

[MetalLB](https://awx.notion.site/MetalLB-f62393da26e64c9799330bfced1771c6)

---

## Step 1. Installation Redis Operator

Redis Operator 설치는 YAML manifest와 Helm chart를 이용한 두 가지 설치 방법을 제공하고 있으며 편한 방법을 사용하여 Redis Operator를 설치하세요.

Redis Operator v1.1.1을 사용하여 배포되는 Redis 및 Exporter의 기본 이미지 버전은 다음과 같습니다.

*redis operator controller의 최신 버전은 2022-06-27 기준으로 v1.1.1 입니다.*

[참조] [https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/defaults.go](https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/defaults.go)

- Redis Server : Redis v6.2.6 (default)
- Redis Exporter : redis-exporter v1.33.0 (default)
- Sentinel Exporter : redis-exporter v1.33.0 (default)
    - ***redis_sentinel_exporter:1.7.1 (recommend) - 권장사유는 이 글의 하단에 있는 Discovered Bug List을 참고하세요.***

<br>

### Step 1.1. using YAML manifest

제공되는 YAML manifest를 사용하여 Redis Operator를 설치하는 방법 입니다.

*기본제공되는 manifest를 바로 사용하면 Redis Operator를 위한 ServiceAccount가 default namespce에 생성되며,  컨테이너 이미지의 버전이 v1.1.0로 명시되어 있어 namespace와 image tag를 변경후 배포를 권장합니다.*

```bash
# namespace 생성
$ kubectl create namespace redis-operator

# Custom Resource Define 생성
$ kubectl apply -f https://raw.githubusercontent.com/spotahome/redis-operator/master/manifests/databases.spotahome.com_redisfailovers.yaml

# manifest 수정
$ sed -i 's/namespace: default/namespace: redis-operator/g' ./all-redis-operator-resources.yaml
$ sed -i 's/redis-operator:v1.1.0/redis-operator:v1.1.1/g' ./all-redis-operator-resources.yaml

# 변경 내용 확인
$ grep redis-operator all-redis-operator-resources.yaml
        - image: quay.io/spotahome/redis-operator:v1.1.1
    namespace: redis-operator

# Redis Operator 배포
$ kubectl apply -f ./all-redis-operator-resources.yaml -n redis-operator
deployment.apps/redisoperator created
clusterrolebinding.rbac.authorization.k8s.io/redisoperator created
clusterrole.rbac.authorization.k8s.io/redisoperator created
serviceaccount/redisoperator created
```

<br>

### Step 1.2. using Helm chart

Redis Operator를 좀더 쉽게 설치하기 위해 Helm chart를 제공하며 [values.yaml](https://github.com/OT-CONTAINER-KIT/helm-charts/blob/main/charts/redis-operator/values.yaml) 파일을 사용하여 사용자 정의할 수 있습니다.

Redis Operator Helm chart 저장소를 등록하고 설치합니다.

*기본으로 제공되는 Helm chart에 명시된 redis operator 버전은 v1.1.0-rc.1이므로 helm show 명령을 사용하여 기본 values를 YAML 파일로 생성하여 image tag를 변경후 배포를 권장합니다.*

```bash
# Helm repo 등록 및 업데이트
$ helm repo add redis-operator https://spotahome.github.io/redis-operator
$ helm repo update

# Helm chart values 추출
$ helm show values redis-operator/redis-operator > values.yaml

# redis operator controller image tag 변경
$ sed -i 's/tag\: v1.1.0\-rc.1/tag\: v1.1.1/g' ./values.yaml

# redis operator 배포
$ helm install redis-operator redis-operator/redis-operator -n redis-operator --create-namespace -f values.yaml
```

또는, 필자의 values YAML을 사용하셔도 됩니다.

```bash
$ helm install redis-operator redis-operator/redis-operator -n redis-operator --create-namespace \
-f https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/charts/values-without-monitoring.yaml
```

*Helm chart v1.1.0-rc.1의 CRDs에는 몇가지 API가 포함되어 있지 않아 v1.1.1의 CRDs로 업데이트 합니다.* 

```bash
$ kubectl apply -f https://raw.githubusercontent.com/spotahome/redis-operator/master/charts/redisoperator/crds/databases.spotahome.com_redisfailovers.yaml
```

<br>

### Step 1.3. See installed objects

이제 operator 설치를 완료 하였으니 생성된 objects과 구동중인 pod를 확인합니다. *(Helm chart 사용 기준)*

```bash
# redis operator resources 확인
$ kubectl get all -n redis-operator
NAME                                  READY   STATUS    RESTARTS   AGE
pod/redis-operator-55f5cb586b-rwjb6   1/1     Running   0          15s

NAME                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/redis-operator   ClusterIP   10.106.55.152   <none>        9710/TCP   15s

NAME                             READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/redis-operator   1/1     1            1           15s

NAME                                        DESIRED   CURRENT   READY   AGE
replicaset.apps/redis-operator-55f5cb586b   1         1         1       15s

# Custom Resource Define 확인
$ kubectl api-resources | egrep '^NAME|redis'
NAME                              SHORTNAMES         APIVERSION                             NAMESPACED   KIND
redisfailovers                    rf                 databases.spotahome.com/v1             true         RedisFailover

$ kubectl get crds | egrep '^NAME|redis'
NAME                                                  CREATED AT
redisfailovers.databases.spotahome.com                2022-06-27T08:23:53Z
```

Redis Operator에서 제공하는 CRD는  `redisfailovers`라는 것을 알 수 있습니다.

kubectl plugin manager인 Krew의 `get-all` plugins을 설치하면 좀더 쉽게 생성된 objects를 볼 수 있습니다.

🔗  [https://github.com/corneliusweig/ketall](https://github.com/corneliusweig/ketall)

```bash
$ kubectl get-all -n redis-operator
NAME                                                 NAMESPACE       AGE
configmap/kube-root-ca.crt                           redis-operator  2m39s
endpoints/redis-operator                             redis-operator  2m39s
pod/redis-operator-55f5cb586b-rwjb6                  redis-operator  2m39s
secret/default-token-k6pvc                           redis-operator  2m39s
secret/redis-operator-token-zx9kz                    redis-operator  2m39s
secret/sh.helm.release.v1.redis-operator.v1          redis-operator  2m39s
serviceaccount/default                               redis-operator  2m39s
serviceaccount/redis-operator                        redis-operator  2m39s
service/redis-operator                               redis-operator  2m39s
deployment.apps/redis-operator                       redis-operator  2m39s
replicaset.apps/redis-operator-55f5cb586b            redis-operator  2m39s
endpointslice.discovery.k8s.io/redis-operator-br4fx  redis-operator  2m39s
```

&nbsp;

## Step 2. Deploy Redis and Configuration

Redis Operator를 배포 하였으니 Kubernetes cluster 내에 `redisfailovers` CR(custom resource)을 사용하여 Redis Server instance(s)를 배포 해보겠습니다.

<br>

### Step 2.1. RedisFailovers Component

배포에 앞서 Redis Operator가 관리하는 `redisfailovers` CR로 생성되는 objects의 구성 요소는 다음과 같습니다.

- `configmap/rfr-<NAME>`                :  Redis configmap
- `statefulset.apps/rfr-<NAME>`  :  Redis statefulset
- `service/fr-<NAME>`                      :  Redis service (if redis-exporter is enabled)
- `configmap/rfs-<NAME>`                :  Sentinel configmap
- `deployment.apps/rfs-<NAME>`    :  Sentinel deployment
- `service/rfs-<NAME>`                    :  Sentinel service

<br>

### Step 2.2. Enabling Redis Auth

설치에 앞서 Redis 내에서 password 기반 인증을 사용하려는 경우 `secret`을 사용하여 사용할 수 있으며,  `secret`의 기본 이름은 `redis-auth` 이며, key 이름은 `password` 입니다. 

redis auth를 위한 `secret` object를 생성 합니다.

```bash
$ kubectl create secret generic redis-auth --from-literal=password=redispassword -n redis-system
secret/redis-auth created

$ kubectl describe secret/redis-auth -n redis-system
Name:         redis-auth
Namespace:    redis-system
Labels:       <none>
Annotations:  <none>

Type:  Opaque

Data
====
password:  13 bytes
```

<br>

### Step 2.3. Deploy Redis instance(s)

이번 단계에서는 `redisfailovers` CR을 사용하여 Redis instance(s)를 배포 하겠습니다.

```bash
# redis instance 설치할 namespace 생성
$ kubectl create namespace redis-system

# redis instances 배포
$ kubectl apply -n redis-system -f https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/manifest/redisfailover.yaml

# sentinel headless service 생성
$ kubectl apply -f -n redis-system -f https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/manifest/redisfailover-service.yaml
```

이제 배포된 objects를 확인해보겠습니다.

```bash
$ kubectl get all,pvc -n redis-system -o wide
NAME                                     READY   STATUS    RESTARTS   AGE     IP              NODE            NOMINATED NODE   READINESS GATES
pod/rfr-redisfailover-0                  1/1     Running   0          5m57s   172.16.84.97    k8s-w3-dragon   <none>           <none>
pod/rfr-redisfailover-1                  1/1     Running   0          5m57s   172.16.10.96    k8s-w2-dragon   <none>           <none>
pod/rfr-redisfailover-2                  1/1     Running   0          5m57s   172.16.78.91    k8s-w1-dragon   <none>           <none>
pod/rfs-redisfailover-6849478ff6-czvnx   1/1     Running   0          5m57s   172.16.84.114   k8s-w3-dragon   <none>           <none>
pod/rfs-redisfailover-6849478ff6-p7cp8   1/1     Running   0          5m57s   172.16.84.96    k8s-w3-dragon   <none>           <none>
pod/rfs-redisfailover-6849478ff6-p8d4v   1/1     Running   0          5m57s   172.16.10.95    k8s-w2-dragon   <none>           <none>

NAME                                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)     AGE     SELECTOR
service/rfs-redisfailover            ClusterIP   10.110.26.231   <none>        26379/TCP   3h52m   app.kubernetes.io/component=sentinel,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover
service/rfs-redisfailover-headless   ClusterIP   None            <none>        26379/TCP   159m    app.kubernetes.io/component=redis,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover

NAME                                READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES               SELECTOR
deployment.apps/rfs-redisfailover   3/3     3            3           5m57s   sentinel     redis:6.2.7-alpine   app.kubernetes.io/component=sentinel,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover

NAME                                           DESIRED   CURRENT   READY   AGE     CONTAINERS   IMAGES               SELECTOR
replicaset.apps/rfs-redisfailover-6849478ff6   3         3         3       5m57s   sentinel     redis:6.2.7-alpine   app.kubernetes.io/component=sentinel,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover,pod-template-hash=6849478ff6

NAME                                 READY   AGE     CONTAINERS   IMAGES
statefulset.apps/rfr-redisfailover   3/3     5m57s   redis        redis:6.2.7

NAME                                                                      STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE     VOLUMEMODE
persistentvolumeclaim/redisfailover-persistent-data-rfr-redisfailover-0   Bound    pvc-d688dc4f-7c70-46b4-9fda-fb5e9f93ed54   1Gi        RWO            local-path     5m57s   Filesystem
persistentvolumeclaim/redisfailover-persistent-data-rfr-redisfailover-1   Bound    pvc-213e880a-83c0-4852-afeb-76d952d1c5e6   1Gi        RWO            local-path     5m57s   Filesystem
persistentvolumeclaim/redisfailover-persistent-data-rfr-redisfailover-2   Bound    pvc-9ce2f81f-da7c-4830-a244-2dc898f9a328   1Gi        RWO            local-path     5m57s   Filesystem
```

```bash
$ kubectl get-all -n redis-system
NAME                                                                     NAMESPACE     AGE
configmap/kube-root-ca.crt                                               redis-system  17h
configmap/rfr-readiness-redisfailover                                    redis-system  43s
configmap/rfr-redisfailover                                              redis-system  43s
configmap/rfr-s-redisfailover                                            redis-system  43s
configmap/rfs-redisfailover                                              redis-system  43s
endpoints/rfs-redisfailover                                              redis-system  43s
persistentvolumeclaim/redisfailover-persistent-data-rfr-redisfailover-0  redis-system  43s
persistentvolumeclaim/redisfailover-persistent-data-rfr-redisfailover-1  redis-system  43s
persistentvolumeclaim/redisfailover-persistent-data-rfr-redisfailover-2  redis-system  43s
pod/rfr-redisfailover-0                                                  redis-system  43s
pod/rfr-redisfailover-1                                                  redis-system  43s
pod/rfr-redisfailover-2                                                  redis-system  43s
pod/rfs-redisfailover-6849478ff6-czvnx                                   redis-system  43s
pod/rfs-redisfailover-6849478ff6-p7cp8                                   redis-system  43s
pod/rfs-redisfailover-6849478ff6-p8d4v                                   redis-system  43s
secret/default-token-x2vqk                                               redis-system  17h
secret/redis-auth                                                        redis-system  16h
serviceaccount/default                                                   redis-system  17h
service/rfs-redisfailover                                                redis-system  43s
controllerrevision.apps/rfr-redisfailover-7cb697775f                     redis-system  43s
deployment.apps/rfs-redisfailover                                        redis-system  43s
replicaset.apps/rfs-redisfailover-6849478ff6                             redis-system  43s
statefulset.apps/rfr-redisfailover                                       redis-system  43s
redisfailover.databases.spotahome.com/redisfailover                      redis-system  43s
endpointslice.discovery.k8s.io/rfs-redisfailover-878fn                   redis-system  43s
poddisruptionbudget.policy/rfr-redisfailover                             redis-system  43s
poddisruptionbudget.policy/rfs-redisfailover                             redis-system  43s
```

```bash
$ kubectl get redisfailover -n redis-system
NAME                                                  NAME            REDIS   SENTINELS   AGE
redisfailover.databases.spotahome.com/redisfailover   redisfailover   3       3           7m26s
```

Redis instances와 Sentinel instance 모두 배포가 완료 되었습니다.

Sentinel node에서 redis client를 사용하여 sentinel information을 보면 redis master는 172.16.84.97:6379 이고, redis replica(slave) 2대, sentinel 3대로 구성되어 있는 정보를 보실 수 있습니다.

```bash
$ kubectl exec -it rfs-redisfailover-6849478ff6-czvnx -n redis-system -- redis-cli -h rfs-redisfailover -p 26379 info sentinel
Defaulted container "sentinel" out of: sentinel, sentinel-config-copy (init)
# Sentinel
sentinel_masters:1
sentinel_tilt:0
sentinel_running_scripts:0
sentinel_scripts_queue_length:0
sentinel_simulate_failure_flags:0
master0:name=mymaster,status=ok,address=172.16.84.97:6379,slaves=2,sentinels=3
```

그리고 Redis master/replica node에서 replication 정보를 보면 각 node의 역할(role)과 replication 상태를 확인할 수 있습니다.

- Redis Master node
    
    ```bash
    $ kubectl exec -it rfr-redisfailover-0 -n redis-system -- redis-cli -a redispassword info replication
    Warning: Using a password with '-a' or '-u' option on the command line interface may not be safe.
    # Replication
    role:master
    connected_slaves:2
    slave0:ip=172.16.10.96,port=6379,state=online,offset=2709596,lag=1
    slave1:ip=172.16.78.91,port=6379,state=online,offset=2709596,lag=1
    master_failover_state:no-failover
    master_replid:6297deb739e8a53b478d562257826fe1cd23754c
    master_replid2:0000000000000000000000000000000000000000
    master_repl_offset:2709735
    second_repl_offset:-1
    repl_backlog_active:1
    repl_backlog_size:1048576
    repl_backlog_first_byte_offset:1661160
    repl_backlog_histlen:1048576
    ```
    

- Redis Replica nodes
    
    ```bash
    $ kubectl exec -it rfr-redisfailover-1 -n redis-system -- redis-cli -a pass info replication
    Warning: Using a password with '-a' or '-u' option on the command line interface may not be safe.
    # Replication
    role:slave
    master_host:172.16.84.97
    master_port:6379
    master_link_status:up
    master_last_io_seconds_ago:1
    master_sync_in_progress:0
    slave_read_repl_offset:2710446
    slave_repl_offset:2710446
    slave_priority:100
    slave_read_only:1
    replica_announced:1
    connected_slaves:0
    master_failover_state:no-failover
    master_replid:6297deb739e8a53b478d562257826fe1cd23754c
    master_replid2:0000000000000000000000000000000000000000
    master_repl_offset:2710446
    second_repl_offset:-1
    repl_backlog_active:1
    repl_backlog_size:1048576
    repl_backlog_first_byte_offset:1661871
    repl_backlog_histlen:1048576
    
    $ kubectl exec -it rfr-redisfailover-2 -n redis-system -- redis-cli -a pass info replication
    Warning: Using a password with '-a' or '-u' option on the command line interface may not be safe.
    # Replication
    role:slave
    master_host:172.16.84.97
    master_port:6379
    master_link_status:up
    master_last_io_seconds_ago:1
    master_sync_in_progress:0
    slave_read_repl_offset:2711421
    slave_repl_offset:2711421
    slave_priority:100
    slave_read_only:1
    replica_announced:1
    connected_slaves:0
    master_failover_state:no-failover
    master_replid:6297deb739e8a53b478d562257826fe1cd23754c
    master_replid2:0000000000000000000000000000000000000000
    master_repl_offset:2711421
    second_repl_offset:-1
    repl_backlog_active:1
    repl_backlog_size:1048576
    repl_backlog_first_byte_offset:1662846
    repl_backlog_histlen:1048576
    ```
    

Redis Sentinel로 구성된 Redis instances을 역할(role)은 다음과 같은 구성으로 되어 있음을 알 수 있습니다.

![Redis_Sentinel_architecture.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis_Sentinel_architecture.png)

- Redis Master
    - `rfr-redisfailover-0`, `172.16.84.97:6379`
- Redis Replica
    - `rfr-redisfailover-1`, `172.16.10.96:6379`
    - `rfr-redisfailover-2`, `172.16.78.91:6379`
- Redis Sentinel
    - `rfs-redisfailover-684948ff6-czvnx`, `172.16.84.114:26379`
    - `rfs-redisfailover-684948ff6-p7cp8`, `172.16.84.96:26379`
    - `rfs-redisfailover-684948ff6-p8d4v`, `172.16.10.95:26379`

✅ Redis instances의 IP address는 사용자의 환경에 따라 다르니 `kubectl get pod -n redis-system -o wide` 명령을 사용하여 각 pod의 IP를 확인하시기 바랍니다.

&nbsp;

## Step 3. Monitoring

### Step 3.1. Monitoring for Operator

redis-operator binary의 metric을 Prometheus Operator의 ServiceMonitor를 사용하여 Prometheus Target Congifuration 설정의 자동화를 지원합니다.

```bash
### Monitoring
###############
monitoring:
  # Enable Prometheus PodMonitor to monitor the operator.
  enabled: true
  serviceMonitor: true
  serviceAnnotations: {}
  prometheus:
    name: prometheus-operator
```

Redis Operator의  redis-operator binary의 metric 수집을 위해 다음과 같이 Helm을 사용하여 업그레이드 합니다.

```bash
$ helm upgrade redis-operator redis-operator/redis-operator -n redis-operator \
-f https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/charts/values-with-monitoring.yaml 

$ kubectl get svc,smon -n redis-operator
NAME                                TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)          AGE
service/redis-operator              ClusterIP      10.106.55.152   <none>          9710/TCP         24h
service/redis-operator-prometheus   ClusterIP      10.108.178.87   <none>          9710/TCP         2m

NAME                                                  AGE
servicemonitor.monitoring.coreos.com/redis-operator   2m
```

그리고 Prometheus에서 redis-operator의 Target을 확인하면 `‘404 Not Found’` error 메세지가 출력된다.

![Redis_Operator_metrics.png](Redis%20Operator%20for%20Redis%20Sentinel%20(by%20spotahome)%20(%2016cd17640d104809b678ff76c550b34d/Redis_Operator_metrics.png)

*그래서 github의  issues를 찾아보니 https://github.com/spotahome/redis-operator/issues/367에서 metrics server에 작동하지 않는 이슈를 확인할 수 있었고 v1.1.x 이후부터 metrics server에 대한 소스코드 변경 있으면서 동작을 안하고 있지만 한달이 넘게 big fix가 진행되지 않는 것 같다.*

*이 커밋부터 metrics server의 login에 문제가 발생하여 작동하지 않는다라는 이슈가 있다.* [[링크]](https://github.com/spotahome/redis-operator/commit/76adfbbf74da56142dc6a972d37e511cd814f738#diff-89a3d07476574a8d625d33041a2829a12d1e4a9e9cea975532bd0124c3128ad9L63-R64)

<br>

### Step 3.2. Prometheus Monitoring for Redis instances

Redis Operator는 redis-exporter와 sentinel-exporter를 사용하여 Prometheus 형식으로 redis intances 설정의 metric을 노출시킬 수 있습니다.

exporter는 pod에 sidecar pod 형태로 동작하며 manifest YAML 내용은 다음과 같습니다. RedisSettings과 SentinelSettings에서 사용할 수 있습니다.

```yaml
# redis-exporter
redis:
  exporter:
    enabled: true
    image: oliver006/redis_exporter:v1.43.0-alpine
    imagePullPolicy: Always
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 100m
        memory: 128Mi
    args:
      - --web.telemetry-path
      - /metrics
    env:
      - name: REDIS_EXPORTER_INCL_SYSTEM_METRICS
        value: "true"
      - name: REDIS_EXPORTER_PING_ON_CONNECT
        value: "true"
      - name: REDIS_EXPORTER_INCL_CONFIG_METRICS
        value: "true"
      - name: REDIS_EXPORTER_EXPORT_CLIENT_LIST
        value: "true"
      - name: REDIS_EXPORTER_LOG_FORMAT
        value: txt

# redis-sentinel-exporter
sentinel:
  exporter:
    enabled: true
    image: leominov/redis_sentinel_exporter:1.7.1
    imagePullPolicy: Always
    resources:
      limits:
        cpu: 100m
         memory: 128Mi
      requests:
        cpu: 100m
        memory: 128Mi
```

redis-exporter와 sentinel-exporter를 활성화하여 Redis Server와 Sentinel에 모두 sidecar container로 동작할 수 있게 배포 해보겠습니다.

```bash
$ kubectl apply -n redis-system -f https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/manifest/redisfailover-with-exporter.yaml
```

이제 kubectl 명령어를 사용하여 Redis Server와 Sentinel 각각의 pod에 redis-exporter container가  sidecar로 생성 되었는지 확인해보겠습니다.

`*READY*`부분을 보면 현재 구동중인 컨테이너 개수와 Pod안에 정의된 컨테이너 개수가 *`1/1`*에서 *`2/2`*로 증가된 것이 확인되며,

```bash
$ kubectl get pod -n redis-system -o wide
NAME                                 READY   STATUS    RESTARTS   AGE   IP              NODE            NOMINATED NODE   READINESS GATES
rfr-redisfailover-0                  2/2     Running   0          37m   172.16.84.110   k8s-w3-dragon   <none>           <none>
rfr-redisfailover-1                  2/2     Running   0          37m   172.16.84.122   k8s-w3-dragon   <none>           <none>
rfr-redisfailover-2                  2/2     Running   0          37m   172.16.10.117   k8s-w2-dragon   <none>           <none>
rfs-redisfailover-5c87499c5b-fvgnl   2/2     Running   0          37m   172.16.78.79    k8s-w1-dragon   <none>           <none>
rfs-redisfailover-5c87499c5b-hh9lb   2/2     Running   0          37m   172.16.10.85    k8s-w2-dragon   <none>           <none>
rfs-redisfailover-5c87499c5b-klcbk   2/2     Running   0          37m   172.16.84.105   k8s-w3-dragon   <none>           <none>
```

pod를  describe 해보면 다음과 같이 redis-exporter와 sentinel-exporter 컨테이너가 pod에 추가 되었습니다.

- Redis Server instance
    
    ```bash
    $ kubectl describe rfr-redisfailover-0 -n redis-system
    Name:         rfr-redisfailover-0
    Namespace:    redis-system
    Priority:     0
    Node:         k8s-w3-dragon/192.168.1.113
    Start Time:   Tue, 28 Jun 2022 17:24:22 +0900
    Labels:       app.kubernetes.io/component=redis
                  app.kubernetes.io/managed-by=redis-operator
                  app.kubernetes.io/name=redisfailover
                  app.kubernetes.io/part-of=redis-failover
                  controller-revision-hash=rfr-redisfailover-5c87499c5b
                  redisfailovers.databases.spotahome.com/name=redisfailover
                  statefulset.kubernetes.io/pod-name=rfr-redisfailover-0
    .
    .
    .
    Containers:
      redis-exporter:
        Container ID:  containerd://77dd417f40aa5b20d1054288c5cdd974956e1f0cc6cd2bbf4006ede436a53a03
        Image:         oliver006/redis_exporter:v1.43.0-alpine
        Image ID:      docker.io/oliver006/redis_exporter@sha256:04010eb83e8007aa2f234d1b0b61337ca75896206a475fc67562fe1f4124b681
        Port:          9121/TCP
        Host Port:     0/TCP
        Args:
          --web.telemetry-path
          /metrics
        State:          Running
          Started:      Tue, 28 Jun 2022 17:24:26 +0900
        Ready:          True
        Restart Count:  0
        Limits:
          cpu:     100m
          memory:  128Mi
        Requests:
          cpu:     100m
          memory:  128Mi
        Environment:
          REDIS_EXPORTER_INCL_SYSTEM_METRICS:  true
          REDIS_EXPORTER_PING_ON_CONNECT:      true
          REDIS_EXPORTER_INCL_CONFIG_METRICS:  true
          REDIS_EXPORTER_EXPORT_CLIENT_LIST:   true
          REDIS_EXPORTER_LOG_FORMAT:           txt
          REDIS_ALIAS:                         rfr-redisfailover-0 (v1:metadata.name)
          REDIS_PASSWORD:                      <set to the key 'password' in secret 'redis-auth'>  Optional: false
        Mounts:
          /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-rbkkd (ro)
    .
    .
    ```
    

- Redis Sentinel instance
    
    ```bash
    $ kubectl describe pod/rfs-redisfailover-5c87499c5b-fvgnl -n redis-system
    Name:         rfs-redisfailover-5c87499c5b-fvgnl
    Namespace:    redis-system
    Priority:     0
    Node:         k8s-w1-dragon/192.168.1.111
    Start Time:   Tue, 28 Jun 2022 23:18:32 +0900
    Labels:       app.kubernetes.io/component=sentinel
                  app.kubernetes.io/managed-by=redis-operator
                  app.kubernetes.io/name=redisfailover
                  app.kubernetes.io/part-of=redis-failover
                  pod-template-hash=5c87499c5b
                  redisfailovers.databases.spotahome.com/name=redisfailover
    .
    .
    .
    Containers:
    sentinel-exporter:
        Container ID:   containerd://238f2d5ec8ddedd970b8c1a3d476ce5ed6571bce922128fc4792e86cc3d562e0
        Image:          leominov/redis_sentinel_exporter:1.7.1
        Image ID:       docker.io/leominov/redis_sentinel_exporter@sha256:812e617d2201d0ee8ba51d60b9fe9590a46bed84abc95746f554e1ca04e5478a
        Port:           9355/TCP
        Host Port:      0/TCP
        State:          Running
          Started:      Tue, 28 Jun 2022 23:18:36 +0900
        Ready:          True
        Restart Count:  0
        Limits:
          cpu:     100m
          memory:  128Mi
        Requests:
          cpu:        100m
          memory:     128Mi
        Environment:  <none>
        Mounts:
          /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-p4n92 (ro)
    .
    .
    ```
    
<br>

### Step 3.3. ServiceMonitor(of Prometheus Operator)

redis-exporter 배포 및 구성을 완료 하였으니 endpoint를 모니터링하기 위해 Prometheus Target Configuration을 설정해야 합니다.

Prometheus Operator의 ServiceMonitor 기능을 사용하여 Target 구성 설정을 생성하고 Prometheus UI에서 확인해보겠습니다.

 

sentinel-exporter Service와 redis-exporter ServiceMonitor, sentinel-exporter ServiceMonitor를 생성 합니다.

```bash
$ kubectl apply -n redis-system -f https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/manifest/redisfailover-servicemonitor.yaml

$ kubectl get svc,smon -n redis-system -o wide
NAME                                 TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)     AGE   SELECTOR
service/rfr-redisfailover            ClusterIP   None           <none>        9121/TCP    1m    app.kubernetes.io/component=redis,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover
service/rfs-redisfailover            ClusterIP   10.105.88.12   <none>        26379/TCP   32m   app.kubernetes.io/component=sentinel,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover
service/rfs-redisfailover-exporter   ClusterIP   None           <none>        9355/TCP    1m    app.kubernetes.io/component=sentinel,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover
service/rfs-redisfailover-headless   ClusterIP   None           <none>        26379/TCP   32m   app.kubernetes.io/component=redis,app.kubernetes.io/name=redisfailover,app.kubernetes.io/part-of=redis-failover

NAME                                                          AGE
servicemonitor.monitoring.coreos.com/redis-exportor-smon      1m
servicemonitor.monitoring.coreos.com/sentinel-exportor-smon   1m
```

Prometheus UI(Dashboard)에서 ServiceMonitor에 의해 scrap 되고 있는 Prometheus Targets을 확인합니다.

![Redis_Operator_metrics-02.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis_Operator_metrics-02.png)

&nbsp;

## Step 4. Redis HA(High Availability) with HAProxy (작성중)

![Redis-Operator_architecture_spotahome_with_HAProxy.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis-Operator_architecture_spotahome_with_HAProxy.png)

&nbsp;

## Step 5. Redis Sentinel Failover Testing (작성중)
<br>

&nbsp;

## Discoverd bug list

- ***Prometheus에서 redis-operator의 Target을 확인하면 `‘404 Not Found’` error 메세지 출력***
    - https://github.com/spotahome/redis-operator/issues/367 에도 이미 해당 문제애 대한 이슈가 등록되었으나 한달이상 미결되지 않고 있음
- ***redis_sentinel_exporter의 refering 문제***
    - `redisfailover` CR에서 redis sentinel exporter를 사용하기 위해 활성화 하면 sentinel exporter가 sidecar container로 생성은 되지만 metrics에 사용되는 port가 TCP 9355로 소스코드 [***constants.go***](https://github.com/spotahome/redis-operator/blob/master/operator/redisfailover/service/constants.go) 에 하드코딩 되어있기 때문에 Prometheus Redis Metrics Exporter - [***redis-exporter](https://github.com/oliver006/redis_exporter)*** 사용에 제약사항이 발생
    - Redis Operator는 기본적으로 Redis Sentinel Exporter for Prometheus - [***redis_sentinel_exporter***](https://pkg.go.dev/github.com/leominov/redis_sentinel_exporter) 사용하게끔 개발(설계)됨
    - [***redis_sentinel_exporter***](https://pkg.go.dev/github.com/leominov/redis_sentinel_exporter)는 v1.7.1을 마지막으로 deprecation 되어 프로젝트는 더이상 maintained 되지 않음
    - [https://gitlab.com/leominov/redis_sentinel_exporter](https://gitlab.com/leominov/redis_sentinel_exporter)
- Helm chart 버전 문제
    - Redis Operator의 latest version이 v1.1.1 임에도 불구하고 마지막 Helm Chart v3.1.4는 v1.1.0-rc.1으로 패키징 되어 있으며 Helm value를 override하여 v1.1.1로 변경하여도 Redis Operator CRD가 v1.1.0-rc.1의 것으로 CRD를 v1.1.1의 것으로 추가 변경 해주어야 API가 추가됨
    - 또한, master branch의 [API Type](https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/types.go)을 보면 ContainerSecurityContext가 정의되어 있으나 v1.1.1의 CRD에 ContainerSecurityContext이 없어 사용할 수 없음

&nbsp;

## Conclusion

***Redis Operator v1.1.1***을 테스트 하면서 발견한 bug 들을 발견하였으며, Product 환경에서 사용하기에 어려울 정도의 이슈로 이것의 도입을 고려하고 있다면 다음의 것들이 해결된 후 도입을 권장합니다.

&nbsp;
<br>

## Official Website

- GitHub
    - [https://github.com/spotahome/redis-operator](https://github.com/spotahome/redis-operator)
        - 사용자 guide [[링크]](https://github.com/spotahome/redis-operator/blob/master/README.md)
        - 개발자 guide [[링크]](https://github.com/spotahome/redis-operator/tree/master/docs)
        - API Spec [[링크]](https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/types.go)
        - Examples
            - Helm chart
                - Redis Operator [[링크]](https://github.com/spotahome/redis-operator/tree/master/charts)
            - Manifest YAML
                - Redis Operator [[링크]](https://github.com/spotahome/redis-operator/tree/master/example/operator)
                - redisfailover [[링크]](https://github.com/spotahome/redis-operator/tree/master/example/redisfailoverhttps://github.com/spotahome/redis-operator/tree/master/example/redisfailover)

&nbsp;

## Reference

- Redis Sentinel을 사용한 자동 Failover 방법 (Failback 포함) [[링크]](https://mozi.tistory.com/378)
- Redis Operator for Kubernetes [[링크]](https://product.spotahome.com/redis-operator-for-kubernetes-released-9c6775e7da9b)
- Our failure story with Redis operator for K8s [[링크]](https://medium.com/flant-com/redis-kubernetes-operator-and-data-analysis-tools-afce55b02123)
- Redis Bootstrapping [[링크]](https://www.youtube.com/watch?v=3omXgniiVLg)
- 5분 안에 구축하는 Redis Sentinel [[링크]](https://co-de.tistory.com/15)
- Redis 설치 및 복제와 Sentinel를 사용한 고가용성(HA) 구성 [[링크]](https://hoing.io/archives/4295)
- Redis Sentinel을 이용한 auto failover [[링크]](https://tech.trumpia.com/management/Redis_sentinel%EB%A5%BC_%EC%9D%B4%EC%9A%A9%ED%95%9C_auto_failover/)

##

&nbsp;

**END**