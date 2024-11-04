> Previous post in the series: [GlideRecords 101](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-GlideRecords-101/)

***


# To be continued... in the event that you are reading this post as I am actively working on it. :)

# What is an Update Set?


(Almost) any time you make a change to ServiceNow, your changes are tracked. For example, if you create a [business rule](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Business-Rules), a record of that change will be tracked. Similarly, if you update a business rule, or you update a table, or you create a new field on catalog item, a record of that change will be tracked. These changes are tracked in what can essentially be thought of as a folder -- an **update set**.

## Why use update sets?

Update sets are important because they allow you to isolate your specific changes and migrate _just those changes_ to different environments/instances.

Imagine you are a developer are you are tasked with updating a form layout in your development environment/instance. You need to shift the **Assignment group** field so it sits directly under the **Number** field. Easy enough. But what if that change needs to happen in your _test_ environment? Or _production_? To avoid having to make the same change in multiple different environments, you instead make that change once, in the _development_ environment, in an update set, and then upload your update set to each subsequent environment. 

## How can I create an update set?

Head on over to **System Update Sets > Local Update Sets**. If you click to create a *New* update set, you'll see a screen that looks like this:

![image](https://github.com/user-attachments/assets/da829983-bb19-4dee-8f74-fa741382eaf4)

On this page, you can add a name (generally, you'd include the **Story Number** for the changes you're making -- so you have a direct 

## How do I actually use an update set?

Good news is: update sets are automatic. For the most part. _Most_ changes you make, configuration-wise, will be captured an update set. So if you create a business rule, or update a form layout, that will be automatically captured and tracked as part of an update set. 

If you were to update a record (e.g. update the assignment group of an **Incident `[incident]`**), that generally would _not_ be tracked as an update set. This is because that data element probably doesn't need to be moved "up the stack." For instance, you probably don't need to move your assignment group update for INC000123 into your production environment, since INC000123 in your development environment is probably a test record. 

### How do I know if my changes are going to be captured? How can I ensure they are captured?

There are about 300 OOTB tables that get captured in update sets. According to [KB0535262](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0535262), this is any table that has an attribute of `update_synch=true`. (You can find out if a table has this attribute by going to the **Dictionary `[sys_dictionary]`** table and filtering on the **Attributes** column. More info is provided in the KB article; it is best practice to avoid adding this attribute to custom tables.)

If you want to force an update that isn't captured per the attribute mentioned above, you can always Force it to the update set. And I've already posted [an article about that functionality](https://github.com/jcmings/sn/wiki/Clutch-functionality:-Force-to-Update-Set).


# What is an Application Scope?

***

> Next post in series: TBD! In the meantime, check out one of my more [advanced posts](https://github.com/jcmings/sn/wiki/My-favorite-SNUtils-slashcommands).