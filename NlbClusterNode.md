## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **NodeName** | Key | System.String | Specifies the name of the node that should be a member of the NLB cluster. |  |
| **NodeInterfaceName** | Required | System.String | Specifies the name of the network interface on the node specified in `NodeName` that is bound to the NLB cluster. |  |
| **InterfaceName** | Required | System.String | Specifies the name of the network interface on the existing cluster host (`HostName`) to which NLB is bound. |  |
| **HostName** | Write | System.String | Specifies the name of an existing cluster host. Defaults to the local node. Must be set when the resource runs on the node that joins the cluster. |  |
| **HostPriority** | Write | System.UInt32 | Specifies the host priority (unique host ID) of the node. Valid values are 1 through 32. |  |
| **InitialHostState** | Write | System.String | Specifies the initial host state of the node after a restart. | `Started`, `Stopped`, `Suspended` |
| **RetainSuspended** | Write | System.Boolean | Specifies if a suspended node stays suspended after a restart. |  |
| **Ensure** | Write | System.String | Specifies if the node should be a member of the NLB cluster. Defaults to `Present`. | `Present`, `Absent` |
| **State** | Read | System.String | Returns the current state of the node in the NLB cluster, e.g. `Converged`. |  |

## Description

This resource is used to add a node to (or remove a node from) an existing
Network Load Balancing (NLB) cluster.

The resource can be used in two ways:

- **On the joining node (recommended).** Set `NodeName` to the local node and
  `HostName` to an existing cluster host. When the Windows features `NLB` and
  `RSAT-NLB` are missing on the joining node, the resource installs them before
  the node is added to the cluster.
- **On an existing cluster host.** Leave `HostName` empty and set `NodeName` to
  the remote node. The Windows feature `NLB` must then already be installed on
  the remote node.

`HostPriority`, `InitialHostState` and `RetainSuspended` are applied with
`Set-NlbClusterNode`. They are only evaluated when they are specified. The
host priority must be unique in the cluster - a node with a conflicting
priority is not accepted by the cluster. To start, stop or suspend a node use
the resource [NlbClusterNodeState](NlbClusterNodeState).

Node names are compared by their host name part, so `web02` and
`web02.contoso.com` are treated as the same node.

## Requirements

- Target machine must be running Windows Server 2012 or later.
- The NLB cluster must already exist, e.g. created with the resource
  [NlbClusterDeployment](NlbClusterDeployment).
- The account the LCM runs as (by default the computer account) must be a
  local administrator on all cluster hosts that are managed remotely.

## Known issues

All issues are not listed here, see [all open issues](https://github.development.tega.intranetbw.de/ChristophMeyer/NlbDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+NlbClusterNode).

## Examples

### Example 1

This example shows how a node joins an existing NLB cluster. The configuration
is applied to the joining node (web02); HostName is an existing cluster host.
The Windows features NLB and RSAT-NLB are installed automatically on the joining
node when they are missing.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterNode JoinWebCluster {
            NodeName          = 'web02.contoso.com'
            NodeInterfaceName = 'NLB'
            HostName          = 'web01.contoso.com'
            InterfaceName     = 'NLB'
            Ensure            = 'Present'
        }
    }
}
```

### Example 2

This example shows how to add a remote node (web03) to the NLB cluster from an
existing cluster host. The Windows feature NLB must already be installed on
web03.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterNode AddWeb03 {
            NodeName          = 'web03.contoso.com'
            NodeInterfaceName = 'NLB'
            InterfaceName     = 'NLB'
            Ensure            = 'Present'
        }
    }
}
```

### Example 3

This example shows how to add a node with host priority 2 that stays suspended
after a restart when it was suspended before (for example during a maintenance
window).

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'NlbDsc'

    node localhost {

        NlbClusterNode Web02 {
            NodeName          = 'web02.contoso.com'
            NodeInterfaceName = 'NLB'
            HostName          = 'web01.contoso.com'
            InterfaceName     = 'NLB'
            HostPriority      = 2
            InitialHostState  = 'Started'
            RetainSuspended   = $true
        }
    }
}
```
