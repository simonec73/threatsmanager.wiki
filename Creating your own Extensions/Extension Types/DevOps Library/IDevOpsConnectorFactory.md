| Name               | DevOps Connector Factory                                     |
| ------------------ | ------------------------------------------------------------ |
| Purpose            | Interface implemented by factories used to create IDevOpsConnector objects. |
| Source             | [IDevOpsConnectorFactory.cs](https://github.com/simonec73/threatsmanager/blob/master/Sources/Extensions/ThreatsManager.DevOps/IDevOpsConnectorFactory.cs) |
| Related Interfaces | Creates [IDevOpsConnector](https://github.com/simonec73/threatsmanager/blob/master/Sources/Extensions/ThreatsManager.DevOps/IDevOpsConnector.cs) |
| Related Extensions |                                                              |

# Description

The DevOps Connector Factory is a module having the responsibility of creating a DevOps Connector.

DevOps Connectors have the responsibility of:

- Manage the connection toward a DevOps Tracking system like Azure DevOps Boards and Jira.
- Identifying where to link the new work items created by the DevOps Connector.
- Define a Tag to identify the work items created by the DevOps Connector.
- Retrieve the Iterations defined within the DevOps Tracking system.
- Associate Work Item States with the standard Mitigation states for Threats Manager Platform.
- Associate Work Item Fields with the available information related to Mitigations.  
- Manage Work Items, including their creation, retrieval of the status, update of the status and more.

# Reference Implementations

Reference implementation for IDevOpsConnectorFactory is available in [AzureDevOpsFactory.cs](https://github.com/simonec73/threatsmanager/blob/master/Sources/Extensions/ThreatsManager.DevOps/Engines/AzureDevOpsFactory.cs) from project ThreatsManager.DevOps. 

```c#
[Extension("0EB212AB-EBA8-483D-A76C-E2D31CEFFCE1", "Azure DevOps Connector", 10, ExecutionMode.Simplified)]
public class AzureDevOpsFactory : IDevOpsConnectorFactory
{
  public IDevOpsConnector Create()
  {
    return new AzureDevOps();
  }

  public override string ToString()
  {
    return this.GetExtensionLabel();
  }
}
```

Reference implementation for IDevOpsConnector is available in [AzureDevOps.cs](https://github.com/simonec73/threatsmanager/blob/master/Sources/Extensions/ThreatsManager.DevOps/Engines/AzureDevOps.cs) from project ThreatsManager.DevOps.

# Examples

There are no examples of custom extensions of this type.