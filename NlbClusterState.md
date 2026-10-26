## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InterfaceName** | Key | System.String | Specifies the name of the network interface on the cluster host (`HostName`) to which NLB is bound. |  |
| **State** | Required | System.String | Specifies the desired host state of all nodes of the cluster. | `Started`, `Stopped`, `Suspended` |
| **HostName** | Write | System.String | Specifies the name of a cluster host used to manage the cluster. Defaults to the local node. |  |
| **Drain** | Write | System.Boolean | Specifies if existing connections are drained before the cluster is stopped. Defaults to `$false`. |  |
| **DrainTimeout** | Write | System.UInt32 | Specifies the number of minutes to wait for the drain operation before the cluster is stopped. |  |
| **NodeStates** | Read | System.String[] | Returns the state of every node as `<node>=<state>`. |  |

## Description

This resource is used to start, stop or suspend **all** nodes of a Network
Load Balancing (NLB) cluster at once (`Start-NlbCluster`, `Stop-NlbCluster`,
`Suspend-NlbCluster`, `Resume-NlbCluster`).

The resource is in the desired state when every node of the cluster has the
desired host state. Suspended nodes are resumed (`Resume-NlbCluster`) before
the cluster is started or stopped. A node that is `Draining` is treated as
`Stopped`.

This is typically used for maintenance windows, for example to suspend the
cluster while it is reconfigured.

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The NLB cluster must already exist.

## Known issues

- Do not combine this resource with [NlbClusterNodeState](NlbClusterNodeState)
  for the same cluster. Both would manage the state of the same nodes.
- `DrainTimeout` is specified in **minutes** (as for `Stop-NlbCluster`).

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterState).

## Examples

### Example 1

This example shows how to suspend all nodes of the NLB cluster, for example
during a maintenance window.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterState Maintenance {
            InterfaceName = 'NLB'
            State         = 'Suspended'
        }
    }
}
```

### Example 2

This example shows how to make sure all nodes of the NLB cluster are started.
Suspended nodes are resumed first.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterState Running {
            InterfaceName = 'NLB'
            State         = 'Started'
        }
    }
}
```
