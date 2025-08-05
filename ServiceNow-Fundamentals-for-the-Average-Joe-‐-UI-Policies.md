> Previous post in the series: [Groups and Roles](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Groups-and-Roles/)

***

# UI Policies

UI Policies are controls we can set up to adjust fields (or even sections) on a form. We can use conditions to control whether or not a field is visible, editable, or mandatory. UI policies are technically client scripts -- meaning they fire on your browser locally (unlike server scripts, which fire when a change is committed to the database). 

## What's an example?

Let's take an OOTB example on the **Incident `[incident]`** table with the **State** field. When **State** is **On Hold**, the **On hold reason** field becomes visible and mandatory. See the screenshot below:

![image](https://github.com/user-attachments/assets/dec400da-006d-45e8-8eaf-bdc1eb89f7d2)

Another example that may be familiar to you -- on some websites, when you select **Other** from a drop-down, a free-text field appears where you can enter additional details. This, at least in ServiceNow lingo, can be considered a UI Policy.



***

> Next post in series: TBD! In the meantime, check out one of my more [advanced posts](https://github.com/jcmings/sn/wiki/My-favorite-SNUtils-slashcommands).