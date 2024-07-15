> Previous post in the series: [Business Rules](xx)

***

# What are GlideRecords?

GlideRecords are a window into another record. GlideRecords are how we can use the same filters we'd apply to a table view, but in code form. We can use GlideRecords to do more than just peek through the window to a record -- we can use them to open the door.

GlideRecords are a _slightly_ more technical topic than the rest of this course, but I think they are important to understand. They are often used in **Business Rules**, which we just covered in the previous post of this series. At some point, you may need to "read" through a business rule's script -- by the end of this post, you should be comfortable enough with reading and understanding what GlideRecord code does. Eventually, you may even find yourself writing simple GlideRecord queries.


# Opening the window

In this section we'll talk about how GlideRecords can be used to find records. In the next section, **Opening the door**, we'll talk about how we can take actions on those records.

## Initializing a GlideRecord, with examples

GlideRecords are initialized in code. This can be in a **business rule**, **fix script**, **script include**, **widget**, or something else. GlideRecords run on the **server** (rather than in the user's browser, which would be on the **client**), which means they have direct access to the **database** and can perform operations on the database. This is perfect, since we really only use GlideRecords to look up and modify records in the **database**.

To initialize a GlideRecord, we start with a simple line of code:

```
var gr = new GlideRecord('table_id_here');
```

This line tells ServiceNow that we want to open a window into the table `table_id_here`. We are using `var gr` to allow us to use `gr` to access this window in subsequent lines of code. This will all make more sense as you read more.

I want to quickly call out that I'm using `gr` as my variable name. You may see code or docs online that do the same. I typically only use `gr` when I'm doing a super simple GlideRecord query, since `gr` isn't a descriptive variable name. If my query were more complex, or if I were querying into multiple tables, I would use a more descriptive variable name, (e.g. `user` in `var user = new GlideRecord('sys_user')`. **It is best practice to use descriptive names**. For the remainder of the post and explanation, I'll follow best practice and actually use those descriptive names.

Let's write a few more lines of code, and then break down what they all do:

```
[1] var user = new GlideRecord('sys_user');
[2] user.addQuery('first_name', 'Jackson');
[3] user.addEncodedQuery('last_name=Cummings');
[4] user.query();
[5] while (user.next()) {
[6] gs.info(user.name);
[7] }
```

1. So as mentioned, we initialized our variable `user` and specified that any time we user `user.` we are pointing towards that `sys_user` GlideRecord.
2. Next, we've used `addQuery('first_name', 'Jackson')` to apply our first filter. This is going to add an "equal to" (or "is") filter; we only want users with the first_name of Jackson.
3. We've added another query. This one is an **encoded query**. It's doing the same thing as our query in line #2, but just in a different way, and for last_name this time.
4. This is a super important line of code that actually makes the query work. You need to tell the system to actually apply the filter. This line does that.
5. We're now going to iterate through all of the **User `[sys_user]`** records that are returned after our filter was applied. If we were only looking for **one** record, we'd use `if (user.next()) {` instead of `while`. But in this example, I want to find all Jackson Cummings', and not just the first one that the system returns.
6. We log to the system the `name` field of the **User `[sys_user]`** record. We know that the Full Name of the user is stored in the field with the value `name`, just as we know their First Name is stored in `first_name` and Last in `last_name`. So we're directly accessing that field to list all of the records on the **User `[sys_user]`** table that our query returned.
7. Closing out our `while` loop here.

## A note on `addEncodedQuery` vs `addQuery` (lines 2 and 3 of the code)

## A note on `while` vs `if` (line 5 of the code)


## Before we move on

There are a ton of different and more complex functions that are supported with GlideRecords. [Check out the ServiceNow docs](https://docs.servicenow.com/bundle/washingtondc-api-reference/page/app-store/dev_portal/API_reference/GlideRecord/concept/c_GlideRecordAPI.html) for a longer list.

# Opening the door

## Real-world use case and example 



***

> Next post in series: TBD