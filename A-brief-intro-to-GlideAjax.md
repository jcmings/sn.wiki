# What is GlideAjax?

GlideAjax is a way we can access server-side data from the client controller in ServiceNow. In particular, GlideAjax is useful for catalog items and record producers, where you can usually only use client-side code. For example, imagine you selected a value from a dropdown in a record producer, and another field auto-populated based on your selection. Or another dropdown's options list changed. Or maybe you want to create a new user, and you assign a User ID, and then get a notice that that User ID is already taken. These are all use cases for GlideAjax.


# GlideAjax in action

So how can you set this all up? To effectively use GlideAjax, you'll need...
1. A script include
2. A call to the script include

## Demonstrating with an example

For our example, we'll be selecting an Incident from a dropdown on a catalog item. When we choose the incident, we want the Incident Short Description field to be auto populate.

In the end, it'll look something like this:

![image](https://github.com/user-attachments/assets/94445397-068a-4b40-a851-0f06704a91b6)
![image](https://github.com/user-attachments/assets/666c380f-ee7d-411e-bcf2-d7526ce59bf3)
