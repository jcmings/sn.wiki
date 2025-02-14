> Previous post in the series: [Update Sets](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Update-Sets)

***

# Groups and Roles

Groups and roles are how we manage access to things in ServiceNow. You should always add users to a group rather than granting a user an individual role. This makes user administration simple. From the same lens, you should always add roles to a group rather than granting roles to a user. This makes role administration simple.

## Groups

Groups are basically a collection of users that share the same purpose. A few examples could include **HR Specialists**, or **Payroll**, or **Sales**. Each group has its specific function, and is ideally limited in access to only perform what it needs to. One group handles HR tickets, one group deals with payroll, and one group deals with selling. 

In ServiceNow, groups are often _assigned_ to tasks/cases. For instance, a **HR Case `[sn_hr_core_case]** record for a **Leave Request** may very well be assigned to the **HR Specialist** group to work on. The specialist is in charge of reviewing the case and making a decision. 

Another example of a group that comes OOTB in ServiceNow is **Catalog Request Approvers > $1000**. If someone makes a request from the Service Catalog that has a total cost exceeding $1000, this group gets assigned to the request. By assigning these specific requests to a specific group, organizations can ensure they maintain checks and balances.

![image](https://github.com/user-attachments/assets/f1aedca8-7c41-4f3a-a796-b6f622010b3d)

### Groups within groups

Groups can have **Parent** groups and therefore they can also have **children** groups. For example, imagine you are a company that services the entire United States. You have a **Sales** division and have a **Sales** group. But maybe you sell both **software** and **hardware**, and so you have a need to further categorize salespeople into **Hardware Sales** and **Software Sales** groups. This is an excellent use case for the **parent-child** relationship; you can _nest_ the **Hardware Sales** and **Software Sales** groups underneath the **Sales** group.

To put this example into something more real, let's take a look at the screenshot below:  

![image](https://github.com/user-attachments/assets/3a08ba38-26b9-4bc2-b25b-78a439e590ac)

We have our **Sales** group, which has a group manager (Honest Abe). At the bottom of the screenshot we can see a related list titled **Groups** and we can see the condition for those records is that the **Parent = Sales**. This is how we can see what groups are **children** of the **Sales** group. 

If we check out one of the **child** groups, we can see the **Parent** group listed in the respective field:

![image](https://github.com/user-attachments/assets/8de3cf64-73de-4bc1-b734-de62aed31988)


In the screenshots above, we can also see related list tabs for **Roles** and **Group Members**. As we mentioned at the top of this post, groups are what we should be assigning roles to. If we assign a role to a group, anyone that is a **group member** inherits that role.

Importantly, the **child groups also inherit the roles from the parent groups**. 

So if the **Sales** group has a role, the **Hardware Sales** and **Software Sales** groups will also get that role. In the screenshot below, we're looking at the **Roles** related list on the **Software Sales** group record, and we can tell that role is inherited based on the **true** value in the **Inherits** field. (Note: this is a random role I added for the sake of this example; also this was added _after_ taking the earlier screenshots, which explains why you're not seeing Roles (1) in the earlier screenshot of Roles related lists.)

![image](https://github.com/user-attachments/assets/8eaf5009-a257-4aa7-81d9-2a72b0790f0d)'

But **group members** are not inherited. So if you're part of the **Sales** group, you aren't also in the **Software Sales** group. And if you're the **Manager** of a group, you're not necessarily "in" the group either. The **Manager** field simply means you have access to modify the group record and some of its related records (e.g. group members).



### Some relevant Group tables



## Roles

A role is what gives you C,R,U,D (create, read, update, delete) access to a table. So a role is technically an access control. We won't dive too deep on the subject of access controls in this post, but just know that roles are what allow you to make edits, insert records, and delete records. 

So, in a purely fictional example, a **Table [table]** could have a `reader` role, a `writer` role, a `deleter` role, and a `creator` role. If a user has the `reader` role (which, as we know by now, should be granted via group membership!) and no other roles, they are able to view records, but not update them, delete them, or create them. You can swap out the other verbs for the most part.

***************no^



Some **flows** in **Flow Designer** run as **System User**, while others run as **Logged-in user**. 


***

> Next post in series: TBD! In the meantime, check out one of my more [advanced posts](https://github.com/jcmings/sn/wiki/My-favorite-SNUtils-slashcommands).