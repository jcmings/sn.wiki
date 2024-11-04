> Previous post in the series: [GlideRecords 101](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-GlideRecords-101/)

***


# To be continued... in the event that you are reading this post as I am actively working on it. :)

# What is an Update Set?

(Almost) any time you make a change to ServiceNow, your changes are tracked. For example, if you create a [business rule](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Business-Rules), a record of that change will be tracked. Similarly, if you update a business rule, or you update a table, or you create a new field on catalog item, a record of that change will be tracked. These changes are tracked in what can essentially be thought of as a folder -- an **update set**.


A quick note: update sets, and all changes in the platform, for that matter, are related to **application scopes**. **Application scopes** are basically containers that prevent unrelated changes from leaking in. 

of different applications. For example, there is the **Global** scope, **Employee Center** scope, **Human Resources: Core** scope (if you have HRSD), and so on. These boundaries are drawn to ensure that 

Each component of ServiceNow may be built in different application scopes to ensure separation of code and avoid you creating a doomsday scenario for the entire instance. So for example, you may be implementing HR Service Delivery for your client; you would likely have the **Human Resources: Core** application scope. If you're working on Employee Center, you may be working within the **Employee Center** scope. There are a ton of scopes to pick from, and you can find more information the proper ones to use from your development team.

## Why use update sets?

Update sets are important because they allow you to isolate your specific changes and migrate _just those changes_ to different environments/instances.

Imagine you are a developer are you are tasked with updating a form layout in your development environment/instance. You need to shift the **Assignment group** field so it sits directly under the **Number** field. Easy enough. But what if that change needs to happen in your _test_ environment? Or _production_? To avoid having to make the same change in multiple different environments, you instead make that change once, in the _development_ environment, in an update set, and then upload your update set to each subsequent environment. 

## How can I create an update set?

Head on over to **System Update Sets > Local Update Sets**. If you click to create a *New* update set, you'll see a screen that looks like this:

![image](https://github.com/user-attachments/assets/da829983-bb19-4dee-8f74-fa741382eaf4)

### What these fields mean

If you're overwhelmed by all of these new fields, I'm here to help. Here's what you need to know:

* **Name** -- this is pretty self explanatory, but it's important to be descriptive about what your particular update set is doing. Generally, you would include the **Story Number** for what you're working on. Make sure to ask your platform admin for the standard naming convention to ensure that you and other developers aren't just all winging it.
* **State** -- leave this as **In progress**; that's how you signal that you're actively working on it. We'll touch on this more in a later section of this post.
* **Parent** -- this optional field is super useful if you want to _batch_ updates together. More info provided in a later section of this post.
* **Release date** -- I've personally never used this, but consult your platform admin if your team uses it.
* **Description** -- here, you can provide additional information about what the update set is intending to do.
* **Application** -- this is a **CRITICAL** field to pay attention to. You want to make sure that your update set is in the proper application scope so that your updates are actually captured. Good news is you will often run into errors before this becomes an issue. (More details later in the post.)

When you **Submit and Make Current**, you are ensuring that the next record you update will be captured in _this_ update set (if applicable). 

## Switching between update sets

Depending on what level of access you have or what version of ServiceNow you're on, this may look a little bit different. But generally, you can change update sets via the top-right side of your navigation bar in ServiceNow. You may have to click the Globe icon (as indicated in the second screenshot):

![image](https://github.com/user-attachments/assets/784c9101-4631-4167-b32b-1be554dce769)

![image](https://github.com/user-attachments/assets/38a29836-fd66-449a-b2ea-38c1e3cb894a)

Update sets live within an **application scope**. So if you aren't finding your update set, make sure you've picked the proper **application scope**.


## How do I actually use an update set?

Good news is: update sets are automatic. For the most part. _Most_ changes you make, configuration-wise, will be captured an update set. So if you create a business rule, or update a form layout, that will be automatically captured and tracked as part of an update set. 

If you were to update a record (e.g. update the assignment group of an **Incident `[incident]`**), that generally would _not_ be tracked as an update set. This is because that data element probably doesn't need to be moved "up the stack." For instance, you probably don't need to move your assignment group update for INC000123 into your production environment, since INC000123 in your development environment is probably a test record. 

## How do I know if my changes are going to be captured? How can I ensure they are captured?

There are about 300 OOTB tables that get captured in update sets. According to [KB0535262](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0535262), this is any table that has an attribute of `update_synch=true`. (You can find out if a table has this attribute by going to the **Dictionary `[sys_dictionary]`** table and filtering on the **Attributes** column. More info is provided in the KB article; it is best practice to avoid adding this attribute to custom tables.)

If you want to force an update that isn't captured per the attribute mentioned above, you can always Force it to the update set. Huh? Don't worry, I've already posted [an article about that functionality](https://github.com/jcmings/sn/wiki/Clutch-functionality:-Force-to-Update-Set).

## How do I move update sets "up the stack?"

If this is your first time doing this, I recommend reaching out to your platform admin or senior developer for assistance. Different teams have difference procedures for moving update sets, but I'll cover the basics below below.

### Completing your update set

### Retrieving your update set

### Committing your update set

***

> Next post in series: TBD! In the meantime, check out one of my more [advanced posts](https://github.com/jcmings/sn/wiki/My-favorite-SNUtils-slashcommands).