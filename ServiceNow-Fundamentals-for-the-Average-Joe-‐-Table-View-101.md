> Previous post in the series: [Glossary](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Glossary)


***

# Everything you need to know about table view

In this post, we'll discuss how we can make our lives easier when we're looking at **Tables** in ServiceNow. By the end of today's lesson, you'll be a wiz when it comes to working from the table view.

# Basic terminology

Hopefully, you've already checked out my Glossary post (if you haven't, click the link at the very top of this post). It will make understanding some of these concepts a little easier. But I'm going to throw some new terms at you today -- [straight from ServiceNow's docs](https://docs.servicenow.com/bundle/washingtondc-platform-user-interface/page/use/using-lists/concept/c_UseLists.html). Check out their graphics which break down what each of the parts of the table view are called. **Try not to get overwhelmed--I'll point you towards what you really need to know in the next section.**

![image](https://github.com/jcmings/sn/assets/173635519/b6a14ec8-d535-4ec2-890a-e2ade2a35de1)

![image](https://github.com/jcmings/sn/assets/173635519/c8112707-b83f-46ad-beb2-ad9e11df8708)


# Breaking it down

Now that we have some of the terminology defined, let's check out the table view in my PDI for the **User `[sys_user]`** table and show you what actually matters to you as a newbie.

![image](https://github.com/jcmings/sn/assets/173635519/be565d89-6d6e-4738-a344-26e9e73e28c0)

This looks like... a normal table view. It pretty much hasn't been touched. But it's not what we need in our real-life scenario. So how do we get what we need?

One way to get what we need is to...

## Use the hamburger menu

Top-left of the Title bar is what's commonly referred to as the Hamburger button (pictured below). If you click this, you'll see a menu with a few options. 

![image](https://github.com/jcmings/sn/assets/173635519/6dbaea99-dd45-4619-ae1f-9ea89ad7a4c2)

You can do quite a few actions from here:
1. You can change the **View** that you're looking at
2. You can load a saved **Filter** (more on that a little bit later)
3. You can **Group By** a certain field
4. You can **Show** a different number of records in your table (default is 20, but you can go up to 100!)
5. You can **Refresh List**
6. You can **Create a Favorite** (more on that later)

For **Views** -- sometimes the system admins create a view to show certain columns. But if you don't have what you near, fear not, because you can always...

## Personalize the list

Maybe the way the table is laid out doesn't make the most sense to you. Or maybe you're not seeing the columns you truly want to. You can customize the columns you see and the order of your columns right from this page. To do this, look for the Settings/Cog icon on the far-right side of your Title bar:

![image](https://github.com/jcmings/sn/assets/173635519/6e3f4cef-10ed-4c91-bfb8-77e50828f018)

When you click on that, a pop-up will appear that allows you to re-arrange the columns you see on the screen. 

**Pro tip:** make sure the two highlighted checkboxes are checked.

![image](https://github.com/jcmings/sn/assets/173635519/bd53ae7a-4294-4260-bcfa-4b399c8c3b5f)


## Filter on the list

There's a few different ways to filter on your list view. You can...

### Use the filter in the Title bar

![image](https://github.com/jcmings/sn/assets/173635519/059e6051-59a7-4ff7-87e3-4a7713677521)

Click on the little filter icon and you'll be able to search on any column in the table. You can change the middle dropdown to change how strict your search is (you could do a _contains_ search, an _is_ search, a _starts with_ search, etc.) By default, it'll be _Starts with_. You can also use the **AND** and **OR** operations to string together more complex queries.

Also, you can also **Save** your filter if you want to quickly access it later. This will then display in the hamburger menu we saw earlier.

Make sure you click the **Run** button to see your changes apply to the table below. 

**Note:** I will be describing additional filter methods below. But you can _always_ see what filters you have applied by clicking the icon described above. The methods below will get added as **AND** conditions to your filter.

### Use the search bar

![image](https://github.com/jcmings/sn/assets/173635519/1ff312c2-2820-4312-aaf9-63b0f0b576a7)

You can also type directly into the search bar below a column name. (If you don't see it, click the magnifying glass next to the column headings.) Forget that search bar in the title bar exists. It's pretty much useless. 

By default, this will search your condition as _starts with_. So in my scenario, it's searching for first names that _start with_ Jackson. You can toss different **wildcard** characters into the search bar to change how it interprets your search. For example, if you use an asterisk (`*`), you turn your search into a _contains_ search:

![image](https://github.com/jcmings/sn/assets/173635519/d25669bb-4620-4ac5-83c4-1216fc29698b)



### Right-clicking on a field

If you right-click on a field, you'll have the option to **Show matching** or **Filter out**. This is a super simple way to remove results that you don't want.

![image](https://github.com/jcmings/sn/assets/173635519/daf6a850-0f92-4ee9-bc07-a5ca908db3d7)


### Breadcrumbs

Below your filter icon, but above your column headers, you may notice a list of text that indicates what filters you have. If you want to get rid of an individual filer without opening your filter list, you can click on the `>` icon to remove the next condition.

![image](https://github.com/jcmings/sn/assets/173635519/d2c9b39a-9bc2-4c3d-9279-3ef608a37de9)

If you click on the text before or after the `>` symbol, you'll remove all filters after that point. So, in the screenshot above, if I clicked on **All**, my list would have zero filters applied. If I clicked on **Name contains son**, it would simply remove my Department filter.


### Sorting

You can do this from the filter menu, but sometimes you need to quickly filter and don't want to bother with a lot of clicks. All it takes is one: directly on the column name. Click on a column name once to sort it Ascending, and again to sort it Descending.

![image](https://github.com/jcmings/sn/assets/173635519/ff428aa6-7340-47db-b5d1-42bdb4f6ef58)

You can also right click on the column name (or click the vertical three dots that appear if you hover over a column name) to sort and take other actions.

### Group by

You can also right-click a column name to quickly **group by** that column. This is helpful if you want to see similarities in data. For example, I've grouped by Department in the screenshot below, and the system has organized all of the different departments into clean folders that I can expand/collapse.

![image](https://github.com/jcmings/sn/assets/173635519/2293ec19-13c2-4617-9d23-801528f2b6ac)

**Pro tip:** You can also sort your groups by clicking on the icon highlighted in blue:

![image](https://github.com/jcmings/sn/assets/173635519/f1e737f5-fcb3-4433-8a02-0061210f45b1)

# Editing from a list

If you followed my pro-tip in the personalize list section, you'll be able to edit certain fields from the list view. This makes updating records super easy -- you don't have to go into each record individually if you need to make a quick change. 

**Note:** Some fields are not editable from the list. This may be due to them having read-only properties or extra security controls.

![image](https://github.com/jcmings/sn/assets/173635519/46f9989c-8774-4296-878a-c6441aabe9c5)

**Pro tip:** You can shift and drag your (clicked) mouse down multiple fields to list-edit multiple records at the same time.

## Sometimes, you just need more info

Sometimes, you can't do it all from the list view. And that's okay! If you click on the farthest-left field value (**abel.tuter**'s username, in the screenshot below), you can open that record. Also, if you hover over the row, you'll also see a little `(i)` icon appear, which allows you to preview some information in the record:

![image](https://github.com/jcmings/sn/assets/173635519/0190867a-2de9-4447-999e-aef1e4dca260)


# Additional resources

ServiceNow has a [great YouTube video](https://www.youtube.com/watch?v=nTM6qGOYXpo) that covers most (if not all) of what I described above.

***

> Next post in series: [Forms 101](https://github.com/jcmings/sn/wiki/ServiceNow-Fundamentals-for-the-Average-Joe-%E2%80%90-Forms-101)