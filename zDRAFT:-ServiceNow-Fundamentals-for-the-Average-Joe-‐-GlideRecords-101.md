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

**Note:** The variable you use to access your GlideRecord (in the example above, `gr`) should be **descriptive**. When you are _only_ doing one action (for example, in a Business Rule, maybe you're only "opening a window" into one table), it's okay to use `gr`. But best practice would be to use a descriptive name, so future readers of your code can understand. For example, if you are opening a GlideRecord on the **User `[sys_user]`** table, you'll probably want to call your variable `user`: `var user = new GlideRecord('sys_user');`. This way, **you yourself** and other readers of your code don't get lost trying to follow the GlideRecord road.


## `addEncodedQuery` vs `addQuery`


# Opening the door

## Real-world use case and example 



***

> Next post in series: TBD