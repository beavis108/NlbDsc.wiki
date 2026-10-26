## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **NodeName** | Key | System.String | Specifies the name of the cluster node. |  |
| **InterfaceName** | Required | System.String | Specifies the name of the network interface on the cluster host (`HostName`) to which NLB is bound. |  |
| **State** | Required | System.String | Specifies the desired host state of the node. | `Started`, `Stopped`, `Suspended` |
| **HostName** | Write | System.String | Specifies the name of a cluster host used to manage the node. Defaults to the local node. |  |
| **Drain** | Write | System.Boolean | Specifies if existing connections are drained before the node is stopped. Defaults to `$false`. |  |
| **DrainTimeout** | Write | System.UInt32 | Specifies the number of seconds to wait for the drain operation before the node is stopped. |  |
| **CurrentState** | Read | System.String | Returns the state reported by NLB, e.g. `Converged`, `Draining`, `Stopped` or `Suspended`. |  |

## Description

This resource is used to start, stop or suspend a single node of a Network
Load Balancing (NLB) cluster (`Start-NlbClusterNode`, `Stop-NlbClusterNode`,
`Suspend-NlbClusterNode`, `Resume-NlbClusterNode`).

| Desired state | Current state | Action |
| --- | --- | --- |
| `Started` | `Stopped` | `Start-NlbClusterNode` |
| `Started` | `Suspended` | `Resume-NlbClusterNode`, then `Start-NlbClusterNode` |
| `Stopped` | `Started` | `Stop-NlbClusterNode` (with `-Drain` when `Drain` is `$true`) |
| `Stopped` | `Suspended` | `Resume-NlbClusterNode` (a resumed node is stopped) |
| `Suspended` | `Started` or `Stopped` | `Suspend-NlbClusterNode` |

A node that is `Draining` is treated as `Stopped`, so a running drain operation
is not interrupted. NLB reports a running node as `Converged` or `Converging`;
both are treated as `Started`.

Use `InitialHostState` of the resource [NlbClusterNode](NlbClusterNode) to
define the state of the node after a restart.

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The node must already be a member of the cluster, e.g. added with the
  resource [NlbClusterNode](NlbClusterNode).

## Known issues

- Do not combine this resource with [NlbClusterState](NlbClusterState) for the
  same cluster. Both would manage the state of the same node.
- `DrainTimeout` is specified in **seconds** (as for `Stop-NlbClusterNode`),
  while `DrainTimeout` of NlbClusterState and NlbClusterPortRule is specified
  in minutes.

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterNodeState).

## Examples

### Example 1

This example shows how to make sure the local node takes part in load balancing.
A suspended node is resumed and started.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterNodeState Web01 {
            NodeName      = 'web01.contoso.com'
            InterfaceName = 'NLB'
            State         = 'Started'
        }
    }
}
```

### Example 2

This example shows how to take a node out of load balancing for maintenance.
Existing connections are drained for at most 300 seconds before the node is
stopped.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterNodeState Web02Maintenance {
            NodeName      = 'web02.contoso.com'
            InterfaceName = 'NLB'
            State         = 'Stopped'
            Drain         = $true
            DrainTimeout  = 300
        }
    }
}
```
