I have always resisted UI Builder, but resist I can no more. In this post I'll explain what I've learned while building out an org chart component on a workspace in UI Builder. I'm going to be using the [Node Map component](https://www.servicenow.com/community/next-experience-articles/ui-builder-component-node-map/ta-p/2395910) as my starter.

I like to think of **Components** as the Workspace-version of Service Portal **Widgets**. But we'll start today with some definitions.

# Definitions

## Components

Just like I said before, these are the _widgets_ in the workspace view. They can be nested. You can configure them in the **Configure** panel, style them in the **Style** panel, and coordinate response handling and events in the **Events** panel.

Helpful tip and rip from the docs: you can clear the UI builder cache if you are running into issues:

![Clear UI builder cache](https://github.com/user-attachments/assets/fa37c8dc-b5f0-4aff-ad5d-36349e189da1)


### How you get data

You can enter data manually ("**Static**"), use a script ("**Script**"), or have data respond dynamically ("**Dynamic data binding**").

### Types of data binding (re: dynamic data binding)

* **Context**: comes from the URL -- like the table or sys_id
* **Data resource**: comes from the database, like a GlideRecord script would
* **Component**: establishes relationships between components, like if you have a List menu and a List and wanted the titles to match
* **Client state parameter**: these are basically page-level variables that you can connect to


## Styling

Per the docs, it's recommended to add styling to the wrapper/container of the component, rather than the component directly.

### Event handling

In the **Events** tab of the component, you can respond to actions. For example, clicking a button to open a popup would be setup here.


# The build of an org chart

Step one is to create a new tab (after creating a variant). To do this, I went into my variant and found the **Main tab** section and clicked **New Tab**

![New tab](https://github.com/user-attachments/assets/cc36892b-098a-4d54-b8a0-168680df816d)

To position it next to the **Details tab**, I clicked on **Main tab** on the far left of my screen and then dragged the tab underneath **Details**.

![Rearranging tabs](https://github.com/user-attachments/assets/f9ed6d65-9f93-4ab2-ba8b-8e495840820b)


