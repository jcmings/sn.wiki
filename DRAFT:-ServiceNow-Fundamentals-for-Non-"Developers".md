If this is your first time on Github, I highly recommend using the sidebar on the right (if you're on a computer) as a hyperlinked table of contents.

In this post, the first of many in somewhat of a series, I'll introduce you to ServiceNow and provide an easy-to-understand, educational explanation of various topics. This article is tailored to a non-technical audience and will walk through the fundamentals of ServiceNow as a system. If you are a business analyst or new to ServiceNow in general, this series is for you. By the end of this post you'll be comfortable using a new system.

I highly recommend non-technical users also watch this super quick 3-minute video from ServiceNow titled `Welcome to ServiceNow`. If this stuff starts to peak your interest, I would point you to the `ServiceNow Fundamentals Training` next.

We'll cover:
1. What is ServiceNow
2. The Backend


# What is ServiceNow
Simply put, ServiceNow is a database that you can interact with from the "front-end" and the "back-end". It's a collection of records, and the rules behind those records, and the rules behind who can access and interact with those records. It may make more sense if you've ever "submitted a ticket" for something:
> * Have you ever booked a movie ticket online?
> * Have you ever booked a hair appointment online?
> * Have you ever ordered something from Amazon?

In many ways, ServiceNow could power each of the situations above, because ServiceNow can be the collection and response mechanism for requests. You fill out a "form" of sorts (picking your movie, picking your showtime, picking your seat), pay, and you can walk into the theater. You select a timeslot from a schedule, you show up, and you get a haircut. You pick an item from a catalog, and boom, 2 days later it's at your doorstep. 

 ## Getting used to some basic terminology

Lotta new vocab words to learn. Here's a bit of a glossary. Terms in the `code` styling because it looks cooler that way.

### `Front End` 
The user-friendly web page that the requestor will interact with. 

_Note: You may see me use the spelling 'front-end' interchangeably..._
### `Back End`
The (also user-friendly) fulfiller and "elevated privileges" perspective. The *back end* is where everything you interact with is configured. System administrators and developers will architect the solution form the **back end**. Fulfillers will also use some view of the **back end**; this is the main way they interact with the system. 

_Note: You may see me use the spelling 'back-end' interchangeably..._
### `Out of the Box (OOTB)`
A term to indicate that a component comes pre-built in ServiceNow, by ServiceNow. In other words, it does not need to be "custom built." The building blocks of a scalable solution (meaning, one that can hold more data and is automatically "protected" and "considered" in future ServiceNow version upgrade) are made from OOTB components. **Successful organizations will try to customize ServiceNow systems as little as possible** (you may hear this referred to as _configuration not customization_). When ServiceNow fixes bugs and releases new features, it continues to provide support for its old functionality. Thus, if we build something custom, we run a greater risk of it malfunctioning when newer ServiceNow versions come out. 

### `Table`
The storage location for data. For example, there is a **User `[sys_user]`** table, which stores usernames, first names, last names, and emails. 
### `Record`
A singular row in the table. In the **User `[sys_user]`** table, this would be Jackson Cummings. Or Abraham Lincoln. Each person has their own user record.
### What the hell does `[sys_user]` mean
The fact that I'm using the `code` tags for all of these vocab terms is definitely not going to help me when I'm explaining this "term." If you see a bold word followed by a bracketed word in this post, it simply means I am providing the **display name** and the  **technical name** of the table. So `[sys_user]` is the technical name for the table **User**. Hence, **User `[sys_user]`**. Another example would be **Incident `[incident]`** (the Incident **table**, which would store Incident **records**).

### Filter navigator
This is the menu you interact with to open tables and pages in the back-end. You can search in here. You can also configure Favorites to "bookmark" pages you access. 

### Another note on notation
If you see someone type text in the notation **All > User Administration > Departments**, they are providing you with a navigational path. T 


### `List view`


### `Form View` / `Record View`
### `Column`
### `Display Value`
### `Value`
### `Label`

 `Table` -
 `Form` - 
 `Front En


Front end, back end, list view, table view, value, label, column, record ("row"), business rule (often used to describe a business process),  


Later: modules and application menus, within the filter navigator; using .list and .do