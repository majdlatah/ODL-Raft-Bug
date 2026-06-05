# ODL-Raft-Bug (CVE-2026-36501)

We tested this bug against OpenDayLight 12.0.5.

### Attack Description:

Three `Externalizable` classes in ODL's Raft implementation (`AE`, `SS`,
`ServerConfigurationPayload`) call `in.readInt()` and pass the result directly to
`ImmutableList.builderWithExpectedSize(size)` without any bounds check. A remote attacker who joins
the ODL Pekko cluster can send a crafted AppendEntries (AE) message with
`entryCount = Integer.MAX_VALUE`, causing a ~16 GB allocation attempt, triggering
`OutOfMemoryError` and JVM shutdown. This bug affects the availability of the ODL controller (denial of service). We found this bug by analyzing the source code of the ODL controller using an AI coding agent (Claude). 

### Attack Requirements:

1) The attacker needs to have access to port 2550
2) The attacker joins ODL's Pekko cluster as a new member 
3) The Attacker sends a crafted AE with **Integer.MAX_VALUE** at the entryCount position


### JVM Shutdown:

```
java.lang.OutOfMemoryError: Requested array size exceeds VM limit
Uncaught error from thread [opendaylight-cluster-data-pekko.remote.default-remote-dispatcher-14]:
  shutting down JVM since 'pekko.jvm-exit-on-fatal-error' is enabled
```

### Recommended Fix:

Add a bounds check before `builderWithExpectedSize()` in all three affected classes.
