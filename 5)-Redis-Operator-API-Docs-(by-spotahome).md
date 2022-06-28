---

2022.06. 이장재    📧 cine0831@gmail.com     📂 [https://github.com/jangjaelee](https://github.com/jangjaelee)    📒 [http://www.awx.kr](http://www.awx.kr)

---

&nbsp;

# API Documentation

이 문서는 개발자/운영자가 Redis Operator (by spotahome)의 도입을 위한 API Types에 대해 소개합니다.

> 이 문서는 Redis Operator API Spec 소스코드를 근거로 작성 되었습니다.
>
>[https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/types.go](https://github.com/spotahome/redis-operator/blob/master/api/redisfailover/v1/types.go)
> 

&nbsp;

# Table of Contents
- [**AuthSettings (Auth)**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#authsettings-auth)
- [**BootstrapSettings (BootstrapNode)**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#bootstrapsettings-bootstrapnode)
- [**EmbddedObjectMetadata**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#embddedobjectmetadata)
- [**EmbeddedPersistentVolumeClaim**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#embeddedpersistentvolumeclaim)
- [**RedisCommandRename**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#rediscommandrename)
- [**RedisExporter**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#redisexporter)
- [**RedisFailover**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#redisfailover)
- [**RedisFailoverList**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#redisfailoverlist)
- [**RedisFailoverSpec**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#redisfailoverspec)
- [**RedisSettings**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#redissettings)
- [**RedisStorage**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#redisstorage)
- [**SentinelConfigCopy**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#sentinelconfigcopy)
- [**SentinelExporter**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#sentinelexporter)
- [**SentinelSettings**](https://github.com/jangjaelee/tutorials-redis-operator/wiki/5\)-Redis-Operator-API-Docs-\(by-spotahome\)#sentinelsettings)

<br>

## AuthSettings (Auth)

AuthSettings contains settings about auth for redis instance.

***appears in : `RedisFailoverSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| SecretPath | Name of the existing secret in Kubernetes. | string | true |

<br>

## BootstrapSettings (BootstrapNode)

To migrate off of a pre-existing Redis instance.

***appears in : `RedisFailoverSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| host | The IP of the target Redis address or the ClusterIP of a pre-existing Kubernetes Service targeting Redis pods. | string | true |
| port | The Port that the target Redis address is listening to. Defaults to 6379. | string | false |
| allowSentinels | Allow the Operator to also create the specified Sentinel resources and point them to the target Node/Port. By default, the Sentinel resources will not be created when bootstrapping. | bool | false |

<br>

## EmbddedObjectMetadata

EmbeddedObjectMetadata contains a subset of the fields included in [k8s.io/apimachinery/pkg/apis/meta/v1.ObjectMeta](http://k8s.io/apimachinery/pkg/apis/meta/v1.ObjectMeta)

Only fields which are relevant to embedded resources are included.

***appears in : `EmbeddedPersistentVolumeClaim`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| name | Name must be unique within a namespace. Is required when creating resources, although some resources may allow a client to request the generation of an appropriate name automatically. Name is primarily intended for creation idempotence and configuration definition. Cannot be updated. More info: http://kubernetes.io/docs/user-guide/identifiers#names | string | false |
| labels | Map of string keys and values that can be used to organize and categorize (scope and select) objects. May match selectors of replication controllers and services.
More info: http://kubernetes.io/docs/user-guide/labels | map[string]string | false |
| annotations | Annotations is an unstructured key value map stored with a resource that may be set by external tools to store and retrieve arbitrary metadata. They are not queryable and should be preserved when modifying objects.
More info: http://kubernetes.io/docs/user-guide/annotations | map[string]string | false |

<br>

## EmbeddedPersistentVolumeClaim

EmbeddedPersistentVolumeClaim is an embedded version of [k8s.io/api/core/v1.PersistentVolumeClaim](http://k8s.io/api/core/v1.PersistentVolumeClaim).

It contains TypeMeta and a reduced ObjectMeta.

***appears in : `RedisStorage`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| metadata | EmbeddedMetadata contains metadata relevant to an EmbeddedResource. | EmbeddedObjectMetadata | true |
| spec | Spec defines the desired characteristics of a volume requested by a pod author.
More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#persistentvolumeclaim | corev1.PersistentVolumeClaimSpec | false |
| status | Status represents the current information/status of a persistent volume claim. (Read-only)
More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#persistentvolumeclaims | corev1.PersistentVolumeClaimStatus | false |

<br>

## RedisCommandRename

RedisCommandRename defines the specification of a "rename-command" configuration option.

example: [https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-renames.yaml](https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-renames.yaml)

***appears in : `RedisSettings`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| from | Before changing Redis Command. | string | false |
| to | After changing Redis Command. | string | false |

<br>

## RedisExporter

RedisExporter defines the specification for the redis exporter.

***appears in : `RedisSettings`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| enabled | Enable this if you are using https://github.com/oliver006/redis_exporter | bool | false |
| image | Image is the redis-exporter container image. | string | true |
| imagePullPolicy | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images | corev1.PullPolicy | true |
| containerSecurityContext | SecurityContext holds security configuration that will be applied to a container. Some fields are present in both SecurityContext and PodSecurityContext. When both are set, the values in SecurityContext take precedence. | *corev1.SecurityContext | false |
| args | This is required for the variable to be expanded in the args field. | []string | false |
| env | EnvVar represents an environment variable present in a Container. | []corev1.EnvVar | false |
| resources | Compute Resources required by this container. | *corev1.ResourceRequirements | false |

<br>

## RedisFailover

RedisFailover represents a Redis failover.

***appears in : `RedisFailoverList`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| metadata |  | metav1.ObjectMeta | false |
| spec | Specification of the desired behavior of the RedisFailover. More info: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#spec-and-status | RedisFailoverSpec | true |

<br>

## RedisFailoverList

RedisFailoverList represents a Redis failover list.

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| metadata | Standard list metadata More info: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#metadata | metav1.ListMeta | false |
| items | List of RedisFailover. | []RedisFailover | true |

<br>

## RedisFailoverSpec

RedisFailoverSpec represents a Redis failover spec.

***appears in : `RedisFailover`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| redis | RedisSettings defines the specification of the redis cluster. | RedisSettings | true |
| sentinel | SentinelSettings defines the specification of the sentinel cluster. | SentinelSettings | true |
| auth | AuthSettings contains settings about auth. | AuthSettings | false |
| labelWhitelist | To control what labels the operator propagates to resource is creates you can modify the labelWhitelist option. | []string | false |
| bootstrapNode | BootstrapSettings contains settings about a potential bootstrap node. | *BootstrapSettings | false |

<br>

## RedisSettings

RedisSettings defines the specification of the redis cluster.

***appears in : `RedisFailoverSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| image | Image is the redis container image. | string | true |
| imagePullPolicy | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images | corev1.PullPolicy | true |
| imagePullSecrets | An optional list of references to secrets in the same namespace to use for pulling redis images from registries see http://kubernetes.io/docs/user-guide/images#specifying-imagepullsecrets-on-a-pod | []corev1.LocalObjectReference | false |
| replicas | Total number of non-terminated pods targeted by this Redis statefulset (their labels match the selector). | int32 | false |
| resources | Compute Resources required by this container. | corev1.ResourceRequirements | false |
| customConfig | It is possible to configure both Redis and Sentinel. This is done with the customConfig option inside their spec. It is a list of configurations and their values. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-config.yaml | []string | false |
| customCommandRenames | RedisCommandRename defines the specification of a "rename-command" configuration option. | []RedisCommandRename | false |
| command | By default, redis and sentinel will be called with the basic command, giving the configuration file. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-command.yaml | []string | false |
| shutdownConfigMap | This behavior is configurable, creating a configmap and indicating to use it. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-shutdown.yaml | string | false |
| storage | RedisStorage defines the structure used to store the Redis Data. A PVC spec to be used by the Redis StatefulSets. | RedisStorage | false |
| exporter | RedisExporter defines the specification for the redis exporter. | RedisExporter | false |
| affinity | Affinity is a group of affinity scheduling rules. | *corev1.Affinity | false |
| securityContext | SecurityContext holds pod-level security attributes and common container settings. This defaults to the default PodSecurityContext. | *corev1.PodSecurityContext | false |
| containerSecurityContext | SecurityContext holds security configuration that will be applied to a container. Some fields are present in both SecurityContext and PodSecurityContext. When both are set, the values in SecurityContext take precedence. | *corev1.SecurityContext | false |
| tolerations | The pod this Toleration is attached to tolerates any taint that matches the triple <key,value,effect> using the matching operator <operator>. | []corev1.Toleration | false |
| nodeSelector | Define which Nodes the Pods are scheduled on. | map[string]string | false |
| podAnnotations | By default, no pod annotations will be applied to Redis nor Sentinel pods. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-annotations.yaml | map[string]string | false |
| serviceAnnotations | By default, no service annotations will be applied to the Redis nor Sentinel services. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-annotations.yaml | map[string]string | false |
| hostNetwork | Host networking requested for this pod. Use the host's network namespace. If this option is set, the ports that will be used must be specified. Default to false. | bool | false |
| dnsPolicy | DNSPolicy defines how a pod's DNS will be configured. | corev1.DNSPolicy | false |
| priorityClassName | Priority class assigned to the Pods. | string |  |
| serviceAccountName | In order to use a custom Kubernetes Service Account for Redis and/or Sentinel pods. Note: the operator doesn’t create referenced Service Account resource. | string | false |
| terminationGracePeriod | Enable customization for terminationGracePeriod. Optional duration in seconds the pod needs to terminate gracefully. May be decreased in delete request. Value must be non-negative integer. | int64 | false |

<br>

## RedisStorage

RedisStorage defines the structure used to store the Redis Data. An Empty or A PVC spec to be used by the Redis StatefulSets.

***appears in : `RedisSettings`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| keepAfterDeletion |  | bool | false |
| emptyDir | An emptyDir volume is first created when a Pod is assigned to a node, and exists as long as that Pod is running on that node. | *corev1.EmptyDirVolumeSource | false |
| persistentVolumeClaim | A PVC spec to be used by the Redis StatefulSets. | *EmbeddedPersistentVolumeClaim | false |

<br>

## SentinelConfigCopy

SentinelConfigCopy defines the specification for the sentinel exporter.

example : [https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/container-security-context.yaml](https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/container-security-context.yaml)

***appears in : `SentinelSettings`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| containerSecurityContext | SecurityContext holds security configuration that will be applied to a container. Some fields are present in both SecurityContext and PodSecurityContext. When both are set, the values in SecurityContext take precedence. | *corev1.SecurityContext | false |

<br>

## SentinelExporter

SentinelExporter defines the specification for the sentinel exporter.

***appears in : `SentinelSettings`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| enabled | Enable this if you are using https://github.com/oliver006/redis_exporter | bool | false |
| image | Image is the redis-exporter container image. | string | true |
| imagePullPolicy | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images | corev1.PullPolicy | true |
| containerSecurityContext | SecurityContext holds security configuration that will be applied to a container. Some fields are present in both SecurityContext and PodSecurityContext. When both are set, the values in SecurityContext take precedence. | *corev1.SecurityContext | false |
| args | This is required for the variable to be expanded in the args field. | []string | false |
| env | EnvVar represents an environment variable present in a Container. | []corev1.EnvVar | false |
| resources | Compute Resources required by this container. | *corev1.ResourceRequirements | false |

<br>

## SentinelSettings

SentinelSettings defines the specification of the sentinel cluster.

***appears in : `RedisFailoverSpec`***

| Field | Description | Scheme | Required |
| --- | --- | --- | --- |
| image | Image is the redis container image. | string | true |
| imagePullPolicy | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images | corev1.PullPolicy | true |
| imagePullSecrets | An optional list of references to secrets in the same namespace to use for pulling redis images from registries see http://kubernetes.io/docs/user-guide/images#specifying-imagepullsecrets-on-a-pod | []corev1.LocalObjectReference | false |
| replicas | Total number of non-terminated pods targeted by this Redis statefulset (their labels match the selector). | int32 | false |
| resources | Compute Resources required by this container. | corev1.ResourceRequirements | false |
| customConfig | It is possible to configure both Redis and Sentinel. This is done with the customConfig option inside their spec. It is a list of configurations and their values. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-config.yaml | []string | false |
| command | By default, redis and sentinel will be called with the basic command, giving the configuration file. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-command.yaml | []string | false |
| affinity | Affinity is a group of affinity scheduling rules. | *corev1.Affinity | false |
| securityContext | SecurityContext holds pod-level security attributes and common container settings. This defaults to the default PodSecurityContext. | *corev1.PodSecurityContext | false |
| containerSecurityContext | SecurityContext holds security configuration that will be applied to a container. Some fields are present in both SecurityContext and PodSecurityContext. When both are set, the values in SecurityContext take precedence. | *corev1.SecurityContext | false |
| tolerations | The pod this Toleration is attached to tolerates any taint that matches the triple <key,value,effect> using the matching operator <operator>. | []corev1.Toleration | false |
| nodeSelector | Define which Nodes the Pods are scheduled on. | map[string]string | false |
| podAnnotations | By default, no pod annotations will be applied to Redis nor Sentinel pods. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-annotations.yaml | map[string]string | false |
| serviceAnnotations | By default, no service annotations will be applied to the Redis nor Sentinel services. More info: https://github.com/spotahome/redis-operator/blob/master/example/redisfailover/custom-annotations.yaml | map[string]string | false |
| exporter | RedisExporter defines the specification for the redis exporter. | SentinelExporter | false |
| configCopy | SentinelConfigCopy defines the specification for the sentinel exporter. | SentinelConfigCopy | false |
| hostNetwork | Host networking requested for this pod. Use the host's network namespace. If this option is set, the ports that will be used must be specified. Default to false. | bool | false |
| dnsPolicy | DNSPolicy defines how a pod's DNS will be configured. | corev1.DNSPolicy | false |
| priorityClassName | Priority class assigned to the Pods. | string |  |
| serviceAccountName | In order to use a custom Kubernetes Service Account for Redis and/or Sentinel pods. Note: the operator doesn’t create referenced Service Account resource. | string | false |

&nbsp;

# Official Website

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

##

&nbsp;

**END**