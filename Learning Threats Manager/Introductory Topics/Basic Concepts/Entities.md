Entities
========

[Threat Models](https://threatsmanager.com/training/intro/basic/threat-model/) are represented in Threats Manager Studio (TMS) through diagrams derived from [Data Flow Diagrams (DFDs)](https://docs.microsoft.com/en-us/learn/modules/tm-create-a-threat-model-using-foundational-data-flow-diagram-elements/).

Threats Manager Studio’s diagrams use stencils to represent the Entities, which describe the various parts internal or external to the analyzed Solution. The main types of entities, are:

![](./images/3d4e9f8618491e1922f1e44000a1e1be32f4007f.png)

**External Interactors**  
Represent external objects, like Users or third-party Services, that interact in any way with the Solution.

> **Tips & Tricks**  
> Being external to the Solution, the External Interactors are the least trusted components of them all. This is true not only for Users and third-party Services, but also for Services provided by your Organization.

![](./images/240e36e0e5a8b2dc6d972dfa59fe4025a7c25c30.png)

**Processes**  
Represent parts of the Solution. They may include functionalities to store data, but the focus is on task execution, not on data.

> **Tips & Tricks**  
> Processes represent the main component of the solution. Virtually all Threat Models must have at least one of them.

![](./images/56af19ca42db6680d1a765e778ed75b4f805bf66.png)

**Data Stores**  
Represent parts of the Solution dedicated to storing data.  
They have no logic for processing data or to do any other task.

> **Tips & Tricks**  
> Data Stores cannot have any logic. As such, they cannot originate requests to other components. A consequence of this rule is that flows starting from a Data Store and going to another Data Store must be considered a mistake.

TMS allows to choose different icons for the Entities: for this reason, the icons shown above must be considered as indicative.

In TMS, Entities can be created in the following ways:

*   In diagrams, you can click the **New External Interactor**, **New Process** or **New Data Store** button from the **Diagram** ribbon.
*   In diagrams, you can drag & drop the icon of the selected Entity from the **Basic Objects** stencil to the **Drawing Pane**.

![](./images/26ebf01908b6e9bb8e434f25687495371d7dbf51.png)

How to create an Entity from the Diagram tool.

*   In the **Drawing Pane**, you can use the context menu, by clicking on an empty space with the right button of the mouse. You can then select actions like **Create an External Interactor**, **Create a Process**, **Create a Data Store**, or **Create a Trust Boundary**.
*   In the **Home** ribbon, open the **[External Interactor List](https://threatsmanager.com/training/intro/lists/external-interactor-list/)**, the **[Process List](https://threatsmanager.com/training/intro/lists/process-list/)**, or the **[Data Store List](https://threatsmanager.com/training/intro/lists/data-store-list/)** and then click respectively the **Add External Interactor**, **Add Process** and **Add Data Store** button.

![](./images/09e2c2c8f130de657c4ea72c836a885e0960096f.png?w=1024&h=192)

The Home ribbon.