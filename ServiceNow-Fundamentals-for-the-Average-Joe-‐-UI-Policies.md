> Previous post in the series: [Groups and Roles](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Groups-and-Roles/)

***

# UI Policies

UI Policies are controls we can set up to adjust fields (or even sections) on a form. We can use conditions to control whether or not a field is visible, editable, or mandatory. UI policies are technically client scripts -- meaning they fire on your browser locally (unlike server scripts, which fire when a change is committed to the database). 

## What's an example?

Let's take an OOTB example on the **Incident `[incident]`** table with the **State** field. When **State** is **On Hold**, the **On hold reason** field becomes visible and mandatory. See the screenshot below:

![image](https://github.com/user-attachments/assets/dec400da-006d-45e8-8eaf-bdc1eb89f7d2)

Another example that may be familiar to you -- on some websites, when you select **Other** from a drop-down, a free-text field appears where you can enter additional details. This, at least in ServiceNow lingo, can be considered a UI Policy.

## Breaking down the example

Let's deep-dive into the example provided above. If we head to the **UI Policy `[sys_ui_policy]`** table, we can filter to the **Incident `[incident]`** table and then find the record titled **When state is On Hold the On hold reason field is visible and mandatory**. I'll note that I'm in the **Advanced view** (which I selected from the related links).

### When to Apply tab

![image](https://github.com/user-attachments/assets/09678a1d-8311-43a8-ac80-d0208e9c0759)

Here, we can see a few settings:
* The **Condition** that this UI Policy is set up to fire for -- when the **State is On Hold**. Therefore, any time we look at an **Incident `[incident]`** record in that status, we should expect this UI Policy to fire.
* The **Global** checkbox is checked -- meaning this will fire for all views. If we uncheck that checkbox, we can specify a specific form view for the UI Policy to apply for. For instance, if we only wanted this UI Policy to fire in the "Self Service" view, we could uncheck **Global** and choose that view.
* The **On load** checkbox is checked -- so the UI Policy will fire when we load the page, as well as when the form changes. I typically leave this box checked, unless I have a very specific use case. You can read more about when to uncheck this box [here](https://www.servicenow.com/docs/bundle/zurich-platform-administration/page/administer/form-administration/task/t_CreateAUIPolicy.html).
* The **Reverse if false** checkbox is checked -- so if the **State *is not* On Hold**, we'll undo the effects (which we'll get to in just a sec)
* The **Inherit** box is unchecked -- because we don't necessarily need to extend this functionality to child tables 

### Script tab

In the OOTB UI Policy, we aren't running scripts. We're controlling everything with UI Policy Actions (next section of this wiki post). However, if we open the Script tab and check the **Run scripts** box, we see something that looks like this:

![image](https://github.com/user-attachments/assets/d7ecd738-11d0-4468-be55-1ce6c1ab9ab1)

Here, we can specify if we want to run the UI Policy in all UI types -- whether that's Desktop, Mobile/Portal, or both ("All"). We also can script our logic for what we want to happen when the UI Policy condition (State is On Hold** is met. Similarly, we'll script what the default should be in the **Execute if false** box.




***

> Next post in series: TBD! In the meantime, check out one of my more [advanced posts](https://github.com/jcmings/sn/wiki/My-favorite-SNUtils-slashcommands).