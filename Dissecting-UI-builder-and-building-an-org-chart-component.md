I have always resisted UI Builder, but resist I can no more. In this post I'll explain what I've learned while building out an org chart component on a workspace in UI Builder. I'm going to be using the [Node Map component](https://www.servicenow.com/community/next-experience-articles/ui-builder-component-node-map/ta-p/2395910) as my starter.

I like to think of **Components** as the Workspace-version of Service Portal **Widgets**. But we'll start today with some definitions.

# Definitions

## Components

Just like I said before, these are the _widgets_ in the workspace view. They can be nested. You can configure them in the **Configure** panel, style them in the **Style** panel, and coordinate response handling and events in the **Events** panel.

Helpful tip and rip from the docs: you can clear the UI builder cache if you are running into issues:

![Clear UI builder cache]("https://github.com/user-attachments/assets/b20a5d4c-e6fb-4dfd-bb9c-296b8eed0eb0")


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




