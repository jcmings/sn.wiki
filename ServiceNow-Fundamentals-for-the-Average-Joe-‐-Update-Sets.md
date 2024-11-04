> Previous post in the series: [GlideRecords 101](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-GlideRecords-101/)

***


# To be continued... in the event that you are reading this post as I am actively working on it. :)

# What is an Update Set?


(Almost) any time you make a change to ServiceNow, your changes are tracked. For example, if you create a [business rule](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Business-Rules), a record of that change will be tracked. Similarly, if you update a business rule, or you update a table, or you create a new field on catalog item, a record of that change will be tracked. These changes are tracked in what can essentially be thought of as a folder -- an **update set**.

## Why use update sets?

Update sets are important because they allow you to isolate your specific changes and migrate _just those changes_ to different environments/instances.

Imagine you are a developer are you are tasked with updating a form layout in your development environment/instance. You need to shift the **Assignment group** field so it sits directly under the **Number** field. Easy enough. But what if that change needs to happen in your _test_ environment? Or _production_? To avoid having to make the same change in multiple different environments, you instead make that change once, in the _development_ environment, in an update set, and then upload your update set to each subsequent environment. 

## How can I create an update set?

Head on over to **System Update Sets > Local Update Sets**.

## How do I actually use an update set?

Good news is: update sets are automatic. 


# What is an Application Scope?

***

> Next post in series: TBD! In the meantime, check out one of my more [advanced posts](https://github.com/jcmings/sn/wiki/My-favorite-SNUtils-slashcommands).