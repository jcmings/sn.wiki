If this is your first time on Github, I highly recommend using the sidebar on the right (if you're on a computer) as a hyperlinked table of contents.

In this series, I'll introduce you to ServiceNow and provide an easy-to-understand, educational explanation of various topics. These articles are tailored towards a non-technical audience and will walk through the fundamentals of ServiceNow as a system. If you are a business analyst or new to ServiceNow in general, this series is for you. By the end of this series, you'll be comfortable using a new system.

I highly recommend non-technical users also take this quick, on-demand training from ServiceNow titled [Welcome to ServiceNow](https://nowlearning.servicenow.com/lxp/en/now-platform/welcome-to-servicenow?id=learning_course_prev&course_id=2f61d383475cf95890542034846d4307). If this stuff starts to peak your interest, I would point you to the slightly longer on-demand [ServiceNow Administration Fundamentals](https://nowlearning.servicenow.com/lxp/en/now-platform/servicenow-administration-fundamentals-on-demand?id=learning_course_prev&course_id=91e2630b47503d5890542034846d43ac) course next.

This is the first of many posts. This post will introduce you to ServiceNow and get you used to some basic terminology.

Onward!


# What is ServiceNow
Simply put, ServiceNow is a database that you can interact with from the "front-end" and the "back-end". It's a collection of records, and the rules behind those records, and the rules behind who can access and interact with those records. It may make more sense if you've ever "submitted a ticket" for something:
> * Have you ever booked a movie ticket online?
> * Have you ever booked a hair appointment online?
> * Have you ever ordered something from Amazon?

In many ways, ServiceNow could power each of the situations above, because ServiceNow can be the collection and response mechanism for requests. You fill out a "form" of sorts (picking your movie, picking your showtime, picking your seat), pay, and you can walk into the theater. You select a timeslot from a schedule, you show up, and you get a haircut. You pick an item from a catalog, and boom, 2 days later it's at your doorstep. 

 # Getting used to some basic terminology

Lotta new vocab words to learn. Here's a bit of a glossary. Terms are notated in the `code` styling because it looks cooler that way.

### `Front End` 
The user-friendly web page that the requestor will interact with. 

_Note: You may see me use the spelling 'front-end' interchangeably..._
### `Back End`
The (also user-friendly) fulfiller and "elevated privileges" perspective. The *back end* is where everything you interact with is configured. System administrators and developers will architect the solution from the **back end**. Fulfillers will also use some view of the **back end**; this is the main way they interact with the system. 

_Note: You may see me use the spelling 'back-end' interchangeably..._
### `Out of the Box (OOTB)`
A term to indicate that a component comes pre-built in ServiceNow, by ServiceNow. In other words, it does not need to be "custom built." The building blocks of a scalable solution (meaning, one that can hold more data and is automatically "protected" and "considered" in future ServiceNow version updates) are made from OOTB components. **Successful organizations will try to customize ServiceNow systems as little as possible** (you may hear this referred to as _configuration not customization_). When ServiceNow fixes bugs and releases new features, it continues to provide support for its old functionality. Thus, if we build something custom, we run a greater risk of it malfunctioning when newer ServiceNow versions come out. 

### `Table`
The storage location for data. For example, there is a **User `[sys_user]`** table, which stores usernames, first names, last names, emails, passwords, etc. 
### `Record`
A singular row in the table. In the **User `[sys_user]`** table, this would be a person. Like Jackson Cummings. Or Abraham Lincoln. Each person has their own user record.
### What the hell does `[sys_user]` mean
The fact that I'm using the `code` tags for all of these vocab terms is definitely not going to help me when I'm explaining this "term." If you see a bold word followed by a bracketed word in this post, it simply means I am providing the **display name** and the  **technical name** of the table. So `[sys_user]` is the technical name for the table **User**. Hence, **User `[sys_user]`**. Another example would be **Incident `[incident]`** (the Incident **table**, which holds Incident **records**).

### `Filter navigator`
This is the menu you interact with to open tables and pages in the back-end. You can search for keywords in here. You can also configure Favorites to "bookmark" pages you access. There is a History pane which contains the last couple pages you accessed.

![image](https://github.com/jcmings/sn/assets/173635519/7ebc8419-c9a9-4486-8fbb-208298be0924)

### Related: Common notation
If you see someone type text in the notation **All > User Administration > Departments**, they are providing you with a navigational path. That statement indicates that you should browse through the **All folder**, then the **User Administration folder**, and then click on **Departments** in your **Filter navigator**.

![image](https://github.com/jcmings/sn/assets/173635519/3da94030-5d89-4555-a3f5-0d39b6026fef)

### `Form View` / `Record View`
In the back-end, the page displaying a specific record in a table. For example, if we could look at Jackson Cummings' individual record on the **User `[sys_user]`** table. What we're looking at is called the `form view` or `record view`.

![image](https://github.com/jcmings/sn/assets/173635519/6b0f8fcf-372d-4f3e-89e5-4050e4f94b19)


### `List view` / `Table view`
In the back-end, the page displaying all of the records in a table. For example, instead of looking at just Jackson Cummings' record individually, we could see it alongside Abraham Lincoln's, Joe Shmo's, and Tony Soprano's.

![image](https://github.com/jcmings/sn/assets/173635519/2b1bcc19-a01c-4943-8d89-1332374ba39d)

### `Filters` / `Filtering`
I don't know how to describe this word without using it, so I'll give an example. You have 10 users on the **User `[sys_user]`** table. You only want to see users with the first name Jackson. So you apply a filter onto your list to remove other users from your view. Voila. Filter.

![image](https://github.com/jcmings/sn/assets/173635519/fb0c68cf-393d-41e3-87fe-90f4c853a1cf)


### `Column` / `Field`
Refers to a specific data point on your record. From the table view, because of how tables are columns and rows, this is called a **column**. From the form view, this may be called a **field**. **First name** is a column on the **User `[sys_user]`** table. As is **Email**. When you're looking at the form view, you may see this called the "Email field," for example.



***

> Next post: 

***


LATER:


Working in tables, personalizing list, grouping, show matching, filter out.

### `Display Value` / `Label`
What you see in front of your eyes in a column. This is usually the "pretty" display of a value in a database. For example, in the **User `[sys_user]`** table, the column **First name** is displays to you as **First name**. 

### `Value` / `Technical Name`
The technical name for a column entry. For example, _Jackson_

### `sys_id`


Front end, back end, list view, table view, value, label, column, record ("row"), business rule (often used to describe a business process),  


Later: modules and application menus, within the filter navigator; using .list and .do,
From-list-view filtering (show matching, filter out)
Personalizing your own lists
Making favorites and editing favorites list