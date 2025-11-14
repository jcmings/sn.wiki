I have always resisted UI Builder, but resist I can no more. In this post I'll explain what I've learned while building out an org chart component on a workspace in UI Builder. I'm going to be using the [Node Map component](https://www.servicenow.com/community/next-experience-articles/ui-builder-component-node-map/ta-p/2395910) as my starter.

# Figuring out how Node Maps work

I started out today by figuring out how the **Node Map** component worked. This took hours. I eventually ended up with a **Node Map** component with zero preset. This allowed me to understand **Node items** and **Edge items**. **Node items** are the objects and **Edge items** are the connections between the objects (nodes).

To start out, I drew out my hierarchy on a piece of paper. This looked like a standard family tree. Each person, in sequential order, was marked with a number. This number is representative of the node number, which will come into play below. To save yourself some trouble in the future, maybe try picking names that don't all start with A.

In the below screenshot, my nodes are my people, and my edge items are, for all intents and purposes, the lines between. (Ignore the pink circle around Bud.)

![Static node mapping](https://github.com/user-attachments/assets/e6b77061-a926-4df9-b533-94139629ec8d)


## The code powering this

Each node has a unique ID, which in my case will be values like `n1` or `n2` (recall the numbers I assigned to people above). This is relevant for both the **node** and **edge** code, because that number will represent each node in the **node** code, and we'll also use it as a value against `sourceID` and `targetID` in the **edge** code -- basically to draw the line between nodes.

### Node code

```
[
  {
    "id": "n1",
    "viewData": {
      "primaryLabel": "Bud Richman",
      "secondaryLabel": "BudTitle",
      "status": "pink"
    }
  },
  {
    "id": "n2",
    "viewData": {
      "primaryLabel": "Abraham Lincoln",
      "secondaryLabel": "AbeTitle"
    }
  },
  {
    "id": "n3",
    "viewData": {
      "primaryLabel": "Alejandra Prenatt",
      "secondaryLabel": "AlejndaTitle"
    }
  },
  {
    "id": "n4",
    "viewData": {
      "primaryLabel": "Abel Tuter",
      "secondaryLabel": "AbelTitle"
    }
  },
  {
    "id": "n5",
    "viewData": {
      "primaryLabel": "Adela Cervantsz",
      "secondaryLabel": "AdelaTitle"
    }
  },
  {
    "id": "n6",
    "viewData": {
      "primaryLabel": "Alejandro Mascall",
      "secondaryLabel": "Alejandro"
    }
  }
]
```

### Edge code

Here, each edge has its own unique ID, `e1` and so on. There is also a `sourceId`, which corresponds to the parent node number, and a `targetId`, which also corresponds to the child node number. I've also added `label` to help myself visualize the connection.

```
[
  {
    "id": "e1",
    "sourceId": "n1",
    "targetId": "n2",
    "label": "Bud to Abel"
  },
  {
    "id": "e2",
    "sourceId": "n1",
    "targetId": "n3",
    "label": "Bud to Alejandra"
  },
  {
    "id": "e3",
    "sourceId": "n2",
    "targetId": "n4",
    "label": "Abe to Abel"
  },
  {
    "id": "e4",
    "sourceId": "n2",
    "targetId": "n5",
    "label": "Abe to Adela"
  },
  {
    "id": "e5",
    "sourceId": "n4",
    "targetId": "n6",
    "label": "Abel to Alejandro"
  }
]
```

## Figuring out styling

That chart isn't super pretty to start with. It isn't super intuitive to change how everything looks -- and especially less so to modify the **Node view macroponent** into something like a contact card. With that said, with a few configurations, we can make the diagram look much cleaner:

![Cleaner, prettier org chart](https://github.com/user-attachments/assets/b686680a-2682-4116-853b-fce5a3d3b901)

To make these tweaks, I did the following:
* Updated the position titles in the node code JSON so they made more sense
* Added an `image` property to the JSON tags of the node code, and linked images I uploaded into the **Images `[db_image]`** table
* Changed the **Status** and **Status message** JSON properties in the node code for Abe
* Changed the **Edges type** to **Joints arrow**
* Checked the box to **Hide edge arrows**
* Changed the **Label position** in the **Nodes style** options to **End**
* Similarly in the **Nodes style** options, I updated the **Width** and **Height** to the **Auto** options (respectively)

At this point, it looks pretty good. I've also added an additional button, that displays at the top of the page, titled **Update Org Chart**. When this button is pressed, a modal will appear, where the user can select a manager and employee and update the node map. Because the data is currently dynamic, this updates a **client state parameter** to add the user to both the **node** and **edge** map scripts (the code for which has already been moved into a **client state parameter**).

Check it out:

![Pop-up modal to add to org chart](https://github.com/user-attachments/assets/d31c2de3-78ae-406d-b6d6-204f09cef330)

This screenshot shows the success message, the user (myself) added, as well as the original button I clicked to open that modal.

![Page overview after updating org chart](https://github.com/user-attachments/assets/0f82d12d-d399-45a0-bc56-5fc7e49b5139)

## Iterating 

I've made a few changes since the last update (which doesn't mean anything to you, dear reader, but trust me, it's been a while). To start, I made an adjustment to my modal. I added the ability to _either_ create a new user, or use an existing one.

Now, when you click the button to **Update Org Chart**, you'll see other options in the modal. The values will conditionally hide or display.

![Updated pop-up](https://github.com/user-attachments/assets/9bc57193-2cad-4380-9a32-a2b3627d0f36)

I also added field validation (sorta -- see the section on **Future enhancements to make** for more details).

# Future enhancements

This is not perfect. It's very much static, meaning that it doesn't respond to changes in the Caller on the record, and a lot of what's happening must follow a very specific demo script. Here are a few things I'd work on if I had more time:

* First of all, making this dynamic -- based on the caller. I was able to get a step closer by setting a **client state parameter** with the value of the caller's sys_id, after the successful retrieval of the looked up user by the server. This is crucial, because when the server script runs, it misses the user in the caller box (for whatever reason). Now, we're able to store that user's `sys_id` and retrieve it later. I was able to get this functioning via the **Events** tab of the data lookup (see screenshot below). **What's missing here:

![Setting a client state parameter via an event](https://github.com/user-attachments/assets/a3680ff8-2268-474d-a2da-b250d3bb0774)

| Month    | Savings |
| -------- | ------- |
| January  | $250    |
| February | $80     |
| March    | $420    |

