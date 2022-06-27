---

2022.06. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

## Introduction

Spothome에서 제작한 Redis Operator는 Kubernetes cluster에서 Redis Sentinel mode 설정을 만들고 감독하는 Open Source를 지원하는 Redis Community를 위한 Golang-based Redis Operator 입니다.

Cloud 및 Bare-metal 환경에서 모범 사례를 사용하여 Redis Cluster 설정을 생성할 수 있으며, [redis-exporter](https://github.com/oliver006/redis_exporter)를 사용하여 내장된 모니터링 기능을 제공합니다.

지원하는 Redis 설정 유형은 다음과 같습니다.

- **Redis Sentinel**
    
    ![Redis_Sentinel-02.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis_Sentinel-02.png)<br>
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

![Redis-Operator_architecture_spotahome.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis-Operator_architecture_spotahome.png)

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

&nbsp;

## Step 1. Installation Redis Operator

Redis Operator 설치는 YAML manifest와 Helm chart를 이용한 두 가지 설치 방법을 제공하고 있으며 편한 방법을 사용하여 Redis Operator를 설치하세요.

Redis Operator v1.1.1을 사용하여 배포되는 Redis의 기본 이미지 버전은 다음과 같습니다.

*redis operator controller의 최신 버전은 2022-06-27 기준으로 v1.1.1 입니다.*

[참조] [https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/defaults.go](https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/defaults.go)

- Redis v6.2.6 (default)
- redis-exporter v1.33.0 (default)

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
$ kubectl apply -n redis-system -f https://raw.githubusercontent.com/spotahome/redis-operator/master/example/redisfailover/basic.yaml
redisfailover.databases.spotahome.com/redisfailover created
```

&nbsp;

## Step 3. Monitoring

&nbsp;

## Step 4. Redis HA(High Availability) with HAProxy

![Redis-Operator_architecture_spotahome_with_HAProxy.png](https://raw.githubusercontent.com/jangjaelee/tutorials-redis-operator/main/img/Redis-Operator_architecture_spotahome_with_HAProxy.png)

&nbsp; 

## Step 5. Redis Sentinel Failover Testing

&nbsp;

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

---

## Reference

- Redis Sentinel을 사용한 자동 Failover 방법 (Failback 포함) [[링크]](https://mozi.tistory.com/378)
- Redis Operator for Kubernetes [[링크]](https://product.spotahome.com/redis-operator-for-kubernetes-released-9c6775e7da9b)
- Our failure story with Redis operator for K8s [[링크]](https://medium.com/flant-com/redis-kubernetes-operator-and-data-analysis-tools-afce55b02123)
- Redis Bootstrapping [[링크]](https://www.youtube.com/watch?v=3omXgniiVLg)
- Redis Sentinel Failover Testing [[링크]](https://jhdatabase.tistory.com/6)

##

&nbsp;

**END**