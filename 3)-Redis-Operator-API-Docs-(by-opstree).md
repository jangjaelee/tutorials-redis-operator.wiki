---

2022.06. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

# API Documentation

이 문서는 개발자/운영자가 Redis Operator (by opstree)의 도입을 위한 API Types에 대해 소개합니다.

> 이 문서는 Redis Operator API Spec 소스코드를 근거로 작성 되었습니다.
>
>[https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/redis_types.go](https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/redis_types.go)<br>
>[https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/rediscluster_types.go](https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/rediscluster_types.go)<br>
>[https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/common_types.go](https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/common_types.go)<br>
> 

&nbsp;

# Table of Contents
- [**ExistingPasswordSecert**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#existingpasswordsecert)
- [**KubernetesConfig**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#KubernetesConfig)
- [**Redis**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#Redis)
- [**RedisCluster**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisCluster)
- [**RedisClusterList**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisClusterList)
- [**RedisClusterSpec**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisClusterSpec)
- [**RedisConfig**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisConfig)
- [**RedisExporter**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisExporter)
- [**RedisFollower**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisFollower)
- [**RedisLeader**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisLeader)
- [**RedisList**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisPodDisruptionBudget)
- [**RedisPodDisruptionBudget**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisPodDisruptionBudget)
- [**RedisSpec**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#RedisSpec)
- [**Sidecar**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#Sidecar)
- [**Storage**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#Storage)
- [**TLSConfig**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/3\)-Redis-Operator-API-Docs-\(by-opstree\)#TLSConfig)

<br>

## ExistingPasswordSecert

ExistingPasswordSecret is the struct to access the existing secret. [https://redis.io/commands/auth/](https://redis.io/commands/auth/)

***appears in : `KubernetesConfig`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| name | Name of the existing secret in Kubernetes. | string | true |
| key | Name of the existing secret key in Kubernetes. | string | true |

<br>

## KubernetesConfig

***appears in : `RedisSpec` `RedisClusterSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| image | Image is the redis container image. | string | true |
| imagePullPolicy | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images | corev1.PullPolicy | true |
| resources | Compute Resources required by this container. | *corev1.ResourceRequirements | false |
| redisSecret | ExistingPasswordSecret is the struct to access the existing secret. https://redis.io/commands/auth/ | *ExistingPasswordSecret | false |
| imagePullSecrets | An optional list of references to secrets in the same namespace to use for pulling redis images from registries see http://kubernetes.io/docs/user-guide/images#specifying-imagepullsecrets-on-a-pod | *[]corev1.LocalObjectReference | false |

<br>

## Redis

Redis is the Schema for the redis API and defines a Redis StatefulSet.

***appears in : `RedisList`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| metadata |  | metav1.ObjectMeta | false |
| spec | Specification of the desired behavior of the Redis. More info: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#spec-and-status | RedisSpec | true |

<br>

## RedisCluster

RedisCluster is the Schema for the redisclusters API and defines a RedisCluster StatefulSet.

***appears in : `RedisClusterList`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| metadata |  | metav1.ObjectMeta | false |
| spec | Specification of the desired behavior of the RedisCluster. More info: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#spec-and-status | RedisClusterSpec | true |

<br>

## RedisClusterList

RedisClusterList contains a list of RedisCluster.

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| metadata | Standard list metadata More info: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#metadata | metav1.ListMeta | false |
| items | List of RedisClusterses | []*RedisCluster | true |

<br>

## RedisClusterSpec

RedisClusterSpec defines the desired state of RedisCluster.

***appears in : `RedisCluster`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| clusterSize | Size of the redis cluster leader and follower nodes. | *int32 | true |
| kubernetesConfig | KubernetesConfig will be the JSON struct for Basic RedisCluster Config. | KubernetesConfig | true |
| redisLeader | RedisLeader interface will have the redis leader configuration. | RedisLeader | true |
| redisFollower | RedisFollower interface will have the redis follower configuration. | RedisFollower | true |
| redisExporter | RedisExporter interface will have the information for redis exporter related stuff. | *RedisExporter | false |
| storage | A PVC spec to be used by the RedisCluster StatefulSets. | KubernetesConfig | true |
| nodeSelector | Define which Nodes the Pods are scheduled on. | map[string]string | false |
| securityContext | SecurityContext holds pod-level security attributes and common container settings. This defaults to the default PodSecurityContext. | *corev1.PodSecurityContext | false |
| priorityClassName | Priority class assigned to the Pods. | string | false |
| tolerations | The pod this Toleration is attached to tolerates any taint that matches the triple <key,value,effect> using the matching operator <operator>. | *[]corev1.Toleration | false |
| resources | Compute Resources required by this container. | *corev1.ResourceRequirements | false |
| TLS | TLS Configuration for redis instances. | *TLSConfig | false |
| sidecars | Sidecar for each Redis pods. | *[]Sidecar | false |

<br>

## RedisConfig

RedisConfig defines the external configuration of Redis.

***appears in : `RedisSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| additionalRedisConfig | RedisConfig defines the external configuration of Redis. | *string | false |

<br>

## RedisExporter

RedisExporter interface will have the information for redis exporter related stuff.

***appears in : `RedisSpec` `RedisClusterSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| enabled | Enable this if you are using https://github.com/oliver006/redis_exporter | bool | false |
| image | Image is the redis-exporter container image. | string | true |
| resources | Compute Resources required by this container. | *corev1.ResourceRequirements | false |
| imagePullPolicy | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images | corev1.PullPolicy | true |
| env | EnvVar represents an environment variable present in a Container. | *[]corev1.EnvVar | false |

<br>

## RedisFollower

***appears in : `RedisClusterSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| replicas | Total number of non-terminated pods targeted by this Redis Cluster (leader/follower) statefulset (their labels match the selector). | *int32 | true |
| redisConfig | RedisConfig defines the external configuration of Redis. | *RedisConfig | false |
| affinity | Affinity is a group of affinity scheduling rules. | *corev1.Affinity | false |
| pdb | RedisPodDisruptionBudget configure a PodDisruptionBudget on the resource (leader/follower). | *RedisPodDisruptionBudget | false |
| readinessProbe | Periodic probe of container service readiness. Container will be removed from service endpoints if the probe fails. | *corev1.Probe | false |
| livenessProbe | Periodic probe of container liveness. Container will be restarted if the probe fails. | *corev1.Probe | false |

<br>

## RedisLeader

***appears in : `RedisClusterSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| replicas | Total number of non-terminated pods targeted by this Redis Cluster (leader/follower) statefulset (their labels match the selector). | *int32 | true |
| redisConfig | RedisConfig defines the external configuration of Redis. | *RedisConfig | false |
| affinity | Affinity is a group of affinity scheduling rules. | *corev1.Affinity | false |
| pdb | RedisPodDisruptionBudget configure a PodDisruptionBudget on the resource (leader/follower). | *RedisPodDisruptionBudget | false |
| readinessProbe | Periodic probe of container service readiness. Container will be removed from service endpoints if the probe fails. | *corev1.Probe | false |
| livenessProbe | Periodic probe of container liveness. Container will be restarted if the probe fails. | *corev1.Probe | false |

<br>

## RedisList

RedisList contains a list of Redis.

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| metadata | Standard list metadata More info: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#metadata | metav1.ListMeta | false |
| items | List of Redises | []*Redis | true |

<br>

## RedisPodDisruptionBudget

Pods do not disappear until someone (a person or a controller) destroys them, or there is an unavoidable hardware or system software error.

***appears in : `RedisLeader` `ReaderFollower`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| enabled | Enable this if you are using https://kubernetes.io/docs/concepts/workloads/pods/disruptions/ | bool | false |
| minAvailable | An eviction is allowed if at least "minAvailable" pods selected by "selector" will still be available after the eviction, i.e. even in the absence of the evicted pod. | *int32 | false |
| maxUnavailable | An eviction is allowed if at most "maxUnavailable" pods selected by "selector" are unavailable after the eviction, i.e. even in absence of the evicted pod. | *int32 | false |

<br>

## RedisSpec

RedisSpec defines the desired state of Redis.

***appears in : `Redis`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| kubernetesConfig | KubernetesConfig will be the JSON struct for Basic Redis Config. | KubernetesConfig | true |
| redisExporter | RedisExporter interface will have the information for redis exporter related stuff. | *RedisExporter | false |
| redisConfig | RedisConfig defines the external configuration of Redis. | *RedisConfig | false |
| storage | A PVC spec to be used by the Redis StatefulSets. | *Storage | true |
| nodeSelector | Define which Nodes the Pods are scheduled on. | map[string]string | false |
| securityContext | SecurityContext holds pod-level security attributes and common container settings. This defaults to the default PodSecurityContext. | *corev1.PodSecurityContext | false |
| priorityClassName | Priority class assigned to the Pods. | string | false |
| affinity | Affinity is a group of affinity scheduling rules. | *corev1.Affinity | false |
| tolerations | The pod this Toleration is attached to tolerates any taint that matches the triple <key,value,effect> using the matching operator <operator>. | *[]corev1.Toleration | false |
| TLS | TLS Configuration for redis instances. | *TLSConfig | false |
| readinessProbe | Periodic probe of container service readiness. Container will be removed from service endpoints if the probe fails. | *corev1.Probe | false |
| livenessProbe | Periodic probe of container liveness. Container will be restarted if the probe fails. | *corev1.Probe | false |
| sidecars | Sidecar for each Redis pods. | *[]Sidecar | false |

<br>

## Sidecar

Sidecar for each Redis pods.

***appears in : `RedisSpec` `RedisClusterSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| name | Name of the container specified as a DNS_LABEL. Each container in a pod must have a unique name (DNS_LABEL). Cannot be updated. | bool | false |
| image | Image is the redis-exporter container image. | string | true |
| resources | Compute Resources required by this container. | *corev1.ResourceRequirements | false |
| imagePullPolicy | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images | corev1.PullPolicy | true |
| env | EnvVar represents an environment variable present in a Container. | *[]corev1.EnvVar | false |

<br>

## Storage

Storage is the inteface to add pvc and pv support in redis.

***appears in : `RedisSpec` `RedisClusterSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| volumeClaimTemplate | A PVC spec to be used by the Redis and RedisCluster StatefulSets. | corev1.PersistentVolumeClaim | true |

<br>

## TLSConfig

TLS Configuration for redis instances. [https://redis.io/docs/manual/security/encryption/](https://redis.io/docs/manual/security/encryption/)

***appears in : `RedisSpec` `RedisClusterSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| ca | CA Bundle data that is the file that contains root and intermediate certificates. | string | true |
| cert | X.509 certificate data. | string | true |
| key | Private Key data. | string | true |
| secret | Reference to secret which contains the certificates. | corev1.SecretVolumeSource | true |

&nbsp;

# Official Website

- Website
    - [https://ot-container-kit.github.io/redis-operator/](https://ot-container-kit.github.io/redis-operator/)
    - Legacy Webshite [[링크]](https://docs.opstreelabs.in/redis-operator/)
    - example
        - [https://github.com/OT-CONTAINER-KIT/redis-operator/tree/master/example](https://github.com/OT-CONTAINER-KIT/redis-operator/tree/master/example)
- GitHub
    - [https://github.com/OT-CONTAINER-KIT/redis-operator](https://github.com/OT-CONTAINER-KIT/redis-operator)
    - API Spec
        - redis_types.go [[링크]](https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/redis_types.go)
        - rediscluster_types.go [[링크]](https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/rediscluster_types.go)
        - common_types.go [[링크]](https://github.com/OT-CONTAINER-KIT/redis-operator/blob/master/api/v1beta1/common_types.go)
- Artifact Hub
    - [https://artifacthub.io/packages/olm/community-operators/redis-operator](https://artifacthub.io/packages/olm/community-operators/redis-operator)
- Helm chart repository
    - Redis Operator [[링크]](https://github.com/OT-CONTAINER-KIT/helm-charts/tree/main/charts/redis-operator)
    - Redis Standalone [[링크]](https://github.com/OT-CONTAINER-KIT/helm-charts/tree/main/charts/redis)
    - Redis Cluster [[링크]](https://github.com/OT-CONTAINER-KIT/helm-charts/tree/main/charts/redis-cluster)

&nbsp;

##

**END**