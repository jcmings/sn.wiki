Alright. Let's talk GraphQL (in the context of ServiceNow). I am not an expert on GraphQL, but I have seen it save _**minutes**_ in load times. Let me explain how it can be helpful:

# The benefit of GraphQL

GraphQL allows you to make server-side calls **on demand**. Think about this for a second. We'll apply it to two real world scenarios that I have faced in two separate ServiceNow implementations. I'll describe each in a section, and then talk about how GraphQL did, and can, optimize performance.

## In a career-pathing application

One of the implementations I supported was for a career pathing application. You navigate to a service portal page, where you can see a list of 900+ skills that you can tag to your profile. After you tag the skills to your profile, some behind-the-scenes magic performs some calculations, and recommends a few different "job functions" that may be relevant to you. For example, if I tagged that I was good at **508 Compliance** and **User Experience**, I might be recommended a "job function" of being a **508 Compliance Tester**.

Seems simple enough. But let's break this down. When you load that service portal page, a GlideRecord query is made to load 900+ skills. Immediately, because that GlideRecord query is in a 


At the start, we weren't using GraphQL, which meant that every time you load the page, a (GlideRecord) query was made to the server to return 900+ records. 



Imagine you are looking at a service portal page. There are multiple widgets on this service portal page. One widget is a data table, showing you all of the **Incident `[incident]`** records assigned to you