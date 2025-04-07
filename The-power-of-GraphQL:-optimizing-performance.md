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

Here's what our solution will look like:
