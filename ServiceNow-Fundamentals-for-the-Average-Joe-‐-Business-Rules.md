> Previous post in the series: [Dot-walking](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Dot%E2%80%90walking)

***

# What are Business Rules?

**Business rules**, in ServiceNow, are operations that take place in response to a database change. An example of this would be updating a record when another record is updated. The term **business rule** is one of those "business words" that have different definitions in different contexts. Often times, it's used in a situation unrelated to ServiceNow. So just keep that in mind when you hear it.

But anyway, we'll be using business rules to respond to database changes in today's lesson. We'll talk through how to create a business rule and provide a real-world example.

# How to configure Business Rules

To set up a business rule, go to **System Definition > Business Rules**. When we're creating a new business rule, we need to know **when we want the rule to fire** and **what we want the rule to do**. Seems simple enough, right?

Let's use a real-world example to make this easier. Here's the client's requirement:

> Cases for VIP users should be Critical priority

Ok... so from this statement, I can start to piece together what I want my business rule to look like. Any time we have a case (in this instance, an **Incident `[incident]`**) that is opened for a VIP user, we need to ensure it's marked as Critical priority. 

So let's dive into setting up our business rule:

![image](https://github.com/user-attachments/assets/ed5a51af-17fc-43a1-8bfe-26f7b94fa8a8)

We're going to give this a descriptive title so we know what it does. And we'll choose **Incident `[incident]`** as our table, since we want to set the priority of these cases. (Please note that I am using _incident_ and _case_ interchangeably.) We've also checked the **Advanced** box, so we can see some extra options below.

![image](https://github.com/user-attachments/assets/133a9275-4908-4876-8653-b2e85ee14428)

First, let me call your attention to the right-side of the screen, where we have **Insert** and **Update** checked. By checking both of these boxes, we're telling the system that any time an **Incident `[incident]`** record gets inserted into the database OR updated, we should trigger this business rule.

At the bottom of the **When to run** section is the **Filter condition**. 

We're essentially adding another condition to the **Insert** and **Update** condition mentioned above in this section. 

***

> Next post in series: GlideRecords 101