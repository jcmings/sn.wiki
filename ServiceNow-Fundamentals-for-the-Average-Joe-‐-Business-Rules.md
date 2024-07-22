> Previous post in the series: [Dot-walking](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Dot%E2%80%90walking)

***

# What are Business Rules?

**Business rules**, in ServiceNow, are operations that take place in response to a database change. An example of this would be updating a record when another record is updated. The term **business rule** is one of those "business words" that have different definitions in different contexts. Often times, it's used in a situation unrelated to ServiceNow. So just keep that in mind when you hear it.

But anyway, we'll be using business rules to respond to database changes in today's lesson. I gave an example above of "updating a record when another record is updated." This is probably the most applicable scenario. Let's dive into an example:

# Example: Users in Groups

We've already covered the fact that ServiceNow is a database. Databases consist of tables. A lot of our tables have link to one another. The **User `[sys_user]`** table is no different. We've seen Related Lists at the bottom of a **User `[sys_user]`** record that show us what roles, groups, etc, the user belongs to:




***

> Next post in series: GlideRecords 101