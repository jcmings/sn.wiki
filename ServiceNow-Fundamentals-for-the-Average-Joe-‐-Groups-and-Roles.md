> Previous post in the series: [Update Sets](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Update-Sets)

***
# This page is under construction :)





# Groups and Roles

Groups and roles are how we manage access to things in ServiceNow. You should always add users to a group rather than granting a user an individual role. This makes user administration simple. From the same lens, you should always add roles to a group rather than granting roles to a user. This makes role administration simple.

## Groups


## Roles

A role is what gives you C,R,U,D (create, read, update, delete) access to a table. So a role is technically an access control. We won't dive too deep on the subject of access controls in this post, but just know that roles are what allow you to make edits, insert records, and delete records. 

So, in a purely fictional example, a **Table [table]** could have a `reader` role, a `writer` role, a `deleter` role, and a `creator` role. If a user has the `reader` role (which, as we know by now, should be granted via group membership!) and no other roles, they are able to view records, but not update them, delete them, or create them. You can swap out the other verbs for the most part.

***************no^



Some **flows** in **Flow Designer** run as **System User**, while others run as **Logged-in user**. 


***

> Next post in series: TBD! In the meantime, check out one of my more [advanced posts](https://github.com/jcmings/sn/wiki/My-favorite-SNUtils-slashcommands).