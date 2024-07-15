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

Let's write a few more lines of code, and then break down what they all do. For the purposes of this example, I want to find all users in the system with the name "Jackson Cummings" and output what departments they occupy:

```
[1] var user = new GlideRecord('sys_user');
[2] user.addQuery('first_name', 'Jackson');
[3] user.addEncodedQuery('last_name=Cummings');
[4] user.query();
[5] while (user.next()) {
[6] gs.info(user.department);
[7] }
```

1. So as mentioned, we initialized our variable `user` and specified that any time we user `user.` we are pointing towards that `sys_user` GlideRecord.
2. Next, we've used `addQuery('first_name', 'Jackson')` to apply our first filter. This is going to add an "equal to" (or "is") filter; we only want users with the first_name of Jackson.
3. We've added another query. This one is an **encoded query**. It's doing the same thing as our query in line #2, but just in a different way, and for last_name this time.
4. This is a super important line of code that actually makes the query work. You need to tell the system to actually apply the filter. This line does that.
5. We're now going to iterate through all of the **User `[sys_user]`** records that are returned after our filter was applied. If we were only looking for **one** record, we'd use `if (user.next()) {` instead of `while`. But in this example, I want to find all Jackson Cummings', and not just the first one that the system returns.
6. We log to the system the `department` field of the **User `[sys_user]`** record. We know that the Department of the user is stored in the field with the value `department`, just as we know their First Name is stored in `first_name` and Last in `last_name`. So we're directly accessing that field to list all of the departments associated with any Jackson Cummings.
7. Closing out our `while` loop here.

## A note on `addEncodedQuery` vs `addQuery` (lines 2 and 3 of the code)

Both `addEncodedQuery` and `addQuery` achieve the same thing: they add a "filter" onto our search. My preference is to use `addEncodedQuery` for a few reasons:
* It's more visually intuitive to me... I can see the types of comparison's I'm doing (like `=`, `>`, etc) in front of me. While I _could_ add these to the `addQuery`, I don't remember all the operators off the top of my head
* Encoded queries can store multiple filters at once; alternatively, you would have to do multiple `addQuery`s for each filter you wanted to append
* You can build the query right on your table view, and then right-click the breadcrumbs to copy it:

![image](https://github.com/user-attachments/assets/a7a9fdb0-a514-4110-8dba-28589ce804a8)

So if we wanted to make our code above more efficient, using an encoded query, we could just update it to this:

```
[1] var user = new GlideRecord('sys_user');
[2] user.addEncodedQuery('first_name=Jackson^last_name=Cummings');
[3] user.query();
[4] while (user.next()) {
[5] gs.info(user.department);
[6] }
```

Now, line 2 says first_name is Jackson AND (`^`) last_name is Cummings. All in one line.

## A note on `while` vs `if` (line 5 of the code)

Sometimes, you only need to return one record in your GlideRecord. If this is the case, you can use `if`. But sometimes, you want to loop through _all_ of the records that are returned and take action on them. In this case, you would use `while`. 

An example of only returning one record would be if you know _exactly_ what record you're trying to look up. For example, if I knew  I wanted to find the Jackson Cummings in the Sales department, I could add a query (either encoded or normal) with Jackson's **User `[sys_user]` sys_id and just use an `if` statement. Or -- I could add another query to add in the Sales department (and still use the `if` statement).

But in the example above, I don't know how many Jackson Cummings' there are, and I don't know which departments they occupy. So I'm just listing out all of their departments before I move on. 

If this is confusing, it will all make more sense when we get into the **Opening the door** section below.

## Before we move on

There are a ton of different and more complex functions that are supported with GlideRecords. [Check out the ServiceNow docs](https://docs.servicenow.com/bundle/washingtondc-api-reference/page/app-store/dev_portal/API_reference/GlideRecord/concept/c_GlideRecordAPI.html) for a longer list.

# Opening the door

## Real-world use case and example 


# Using variables in your queries

You can use variables to make your code super dynamic. This is useful when you're using a business rule and want to plug in a relevant input. 

***

> Next post in series: TBD