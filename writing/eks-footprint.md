# Twelve pods to two

A transactional API ran on two pods in EKS. When they started to run out of memory and restart, the team scaled to twelve pods of 3 GB to hold production, and split the traffic into two deployments, one for bots and one for users. That bought time to look for the cause.

Java profiling showed the memory problem and Datadog pointed to the endpoint. It was a manager screen. Every refresh loaded an entire MongoDB collection into memory and filtered it there. When the collection came back, the pod tried to deserialize all of it and died.

The filter ran after the database had already returned everything:

```java
List<Item> all = repository.findAll();
return all.stream()
    .filter(item -> item.matches(filter))
    .toList();
```

The fix was to put the same filter in the query:

```java
return repository.find(filter);
```

The out-of-memory errors stopped and the API went back to two pods.

| | Before | After |
| :--- | :--- | :--- |
| Pods | 12 | 2 |
| Memory reserved per pod | 3 GB | 3 GB |
| Total memory reserved | 36 GB | 6 GB |
| Total memory in use | n/a | 2.6 GB |

One pod would already carry the load. The second is there for redundancy.

Portuguese version: [Doze pods para dois](https://blog.mauriciobelusso.dev/doze-pods-para-dois/)
