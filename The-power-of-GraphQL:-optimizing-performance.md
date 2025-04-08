Alright. Let's talk GraphQL (in the context of ServiceNow). I am not an expert on GraphQL, but I have seen it save _**minutes**_ in load times. Let me explain how it can be helpful:

# The benefit of GraphQL

GraphQL allows you to make server-side calls **on demand**. Think about this for a second. We'll apply it to two real world scenarios that I have faced in two separate ServiceNow implementations. I'll describe each in a section, and then talk about how GraphQL did, and can, optimize performance.

## In a career-pathing application

One of the implementations I supported was for a career pathing application. You navigate to a service portal page, where you can see a list of 900+ skills that you can tag to your profile. After you tag the skills to your profile, some behind-the-scenes magic performs some calculations, and recommends a few different "job functions" that may be relevant to you. For example, if I tagged that I was good at **508 Compliance** and **User Experience**, I might be recommended a "job function" of being a **508 Compliance Tester**. Or, if I said that I was good at **JavaScript** and **HTML**, I might be recommended a **Developer** job function.

Seems simple enough. But let's break this down. When you load that service portal page, a GlideRecord query is made to load 900+ skills. Immediately, because that GlideRecord query is in the server-script of a widget on the page. That's a pretty big call to the server, to get and return 900 records. Now imagine there are 20,000 users who are all loading this page at the same time -- you can probably imagine the performance implications.

So to get around this potential performance issue, we started using GraphQL. Now, when you load the page, maybe you click on a button that says "show me the skills," and the skills get loaded. This puts the user in control of when that query to the database is made. You are basically calling an API to get the information on-demand, instead of having that information load no matter what. To take this example further -- after I've tagged the skills that are relevant to me -- I click on a button that says "show me my relevant job functions." We are able to execute the behind-the-scenes magic on-demand here and get our results when we need them, instead of when we don't.

## In a records page

Another implementation is hoping to show the user a big list of records that they can work on. The data is displayed in a data table with three tabs:  
1. **Assigned to me**
2. **Assigned to my team** 
3. **Unassigned**

Presently, when the page is loaded, a GlideRecord query grabs all of the cases and divides the results up into the tabs based on the assignee. Simple enough. However, once this starts to scale, it's likely going to run into performance issues. Imagine if there are 1000 unassigned cases -- this means we have to load and return 1000+ records every time.

So what's a way to get around this big call to the server every time the page loads? Make the server-side call happen **on-demand**. Using an onClick event, we can send the server-side call to the database, and return those 1000 unassigned cases only when they are needed.

So let's see this in action...

# Setting up GraphQL

Fortunately, GraphQL is already set up in your instance on the **GraphQL APIs `[sys_graphql_schema]`** table. All you have to do is create a few records and we'll be good as gold. So let's use a fictional example, where we want to click a button and see a list of cases, and actually implement GraphQL.

All of the code that powers the below will be included in a separate wiki post. You can find the link at the bottom of the document.

## What this will look like 

Here's what our future solution will look like, on page load:

![image](https://github.com/user-attachments/assets/a7b5cf1b-c301-44a7-9476-ae4dee3fe674)

And once we click the button, we'll see a list of **Incidents `[incident]`**:

![image](https://github.com/user-attachments/assets/619bea65-f728-45e8-b61d-b61d4ce9cf92)

## Setting this up: first, the GraphQL API

First things first, I'm setting up my resolver on the **GraphQL API `[sys_graphql_schema]`** table. 

![image](https://github.com/user-attachments/assets/04c78b61-7116-45d1-ae3a-73db748f3a42)

I've chosen a name -- **Incident Return GraphQL** -- for this. The **Schema namespace** and **Application namespace** will auto-populate. We'll need to know the *Schema namespace** and **Application namespace** later.

The **Schema** itself -- we'll touch on in a sec. Before we do that, let's talk through the bottom-half of the page:

![image](https://github.com/user-attachments/assets/77fa1b45-993a-43f4-99fa-c3078f5efb4f)

I am not requiring ACL authorization for this. You could, and you may want to.

### Setting up the schema

There are two types of requests we can make using GraphQL: a **query** and a **mutation**. Remember, this is an API, so we're able to retrieve and modify information if we want to. Simply put, a **query** will GET information, and a **mutation** can do everything else (update, insert, delete). We aren't going to demo and **mutations** in this post, but they follow a pretty similar structure to everything else.

I've left comments along each of these lines with some more info. Read through it, and I'll meet you below the screenshot.

![image](https://github.com/user-attachments/assets/09be4cf0-f41a-465b-ac06-a66c5d7e1163)

The syntax of the schema basically is **field : output** (this makes more sense as you look towards the bottom of the screenshot). The **field** should always match the **system name**, AKA **column name**, for a field in the database. So, for the field **Assigned to**, this would be **assigned_to**. 

The **output** can have varying types. In the example above, you can see we created a type called **DisplayableString**. This is so we can access both a **value** and **display_value**. Both of these are of type **String**. It isn't necessary to use **DisplayableString** like I did, but that's what I was taught to do, and I like it.

On line 8, we are basically saying that we have a **query** set up called **getAllRecords**. That **query** will return a **list** of **Incidents**. The type **Incident** gets defined on line 21. So when we query **getAllRecords**, we'll essentially receive back an array of objects with sys_id's, numbers, assignees, and short descriptions.
