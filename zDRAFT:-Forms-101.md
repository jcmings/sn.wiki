> Previous post in the series: [Introduction](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Introduction)

***

# Forms 101

Forms are pretty self-explanatory. You can control what fields different users see using different **views**. In this post, we'll go through the basics of forms.

## The hamburger menu

There's a lot that can happen from the **hamburger menu**. This menu will be your most powerful tool when working with forms. Let's walk through each of these options, one-by-one. Note that depending on what table's form you are viewing, you may see some other options. But these are the basics:

![image](https://github.com/jcmings/sn/assets/173635519/c3b82e84-c5bb-4726-a284-d59fe548dbeb)

### Save

This will update your record and keep you on the form.

### Insert

This will insert a new record with the same values that you presently have on the form. It will then route you back to the table view. Note that if you try and **Insert** a record that is a duplicate of the table's **unique** value, you will receive an error. An example of this would be if you try and insert two **User `[sys_user]`** records with the same **User ID**; the **User ID** is the unique field (primary key) that cannot have two records associated with it.

The **Insert** functionality is very powerful as you can make changes to any field and **Insert** them into a new record without updating the original record. For example, if you wanted to create two **Incident`[incident]`** records with much of the same content (e.g. maybe you want to duplicate an Email-related incident and retain all of the same information, but just change the subject person), you could load the first record, update the subject person, and then **Insert**. This would not overwrite the original case's subject person.

### Insert and Stay

Much like the **Insert** option, this duplicates a record and brings you to that new record's page. So in the example above, with the **Incident `[incident]`** record, we'd be taken to the _second_ record (with our new subject person). Once again, this **will not overwrite the original record.**

### Configure

The **Configure** sub-menu allows you to customize a lot. You can modify how the form looks (this will be detailed later on in this post), which related lists display (will also cover this a bit lower in this post), or look up any configurations on the table.

![image](https://github.com/jcmings/sn/assets/173635519/5fd050d6-8bbd-4f31-a837-8dd536292d30)

### Export

If you need to export the record to a PDF or XML (which can be used to quickly "copy and paste" records into other instances), you can do so from the **Export** sub-menu.

### View

From the **View** sub-menu, you can change which view of the form you are seeing -- i.e. which fields you see. Some views are configured for specific use cases, like **Self Service**, **Agent**, or **Human Resources**. Different users may be pre-loaded onto a form in different views, depending on the access that they have or the fields they should see. Often times, not all of the fields on a record will be relevant to the user viewing the record; this is where views come in handy.

### Copy URL

Copies the current URL to your clipboard. If you wanted to share the record you're viewing, this is one way to do that (or you can just click into your URL bar and copy it from there).

### Copy sys_id

The true unique value for your specific record is called the **sys_id**. Every single record in ServiceNow has its own **sys_id**, which is a randomly-generated 32 character string. This is different from the "primary key" unique value described in the **Incident** section above (which is used as a more user-friendly way to differentiate between records). 

### Show XML

You probably won't use this functionality much, if at all. I have almost never clicked this button. But it basically opens a pop-up with the "code" behind your record. For the purpose of this beginner's course, you can ignore this button for now.

### History

Some records allow you to view the **History** of a record in a Calendar or List format. In many instances, this functionality is disabled or at least limited for the fulfiller. A similar history is displayed in the **Activity Stream**, something we'll cover a little bit later on in this post.

### Reload form

Right-click Showing fields - and then stUtils you can double click
Changing the views
Insert and stay, insert, update, save
Eventually--how are those buttons there: UI Actions (more adv)
Configuring, form configure, form layout vs form design
Section separators
Actiivty stream
Designer vs Layout

***

> Next post in the series: TBD
