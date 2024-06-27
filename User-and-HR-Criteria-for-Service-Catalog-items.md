**Note: this post is a draft! When it's complete, you'll find a hyperlink in the homepage of my wiki.**

This post will detail how **User criteria** and **HR criteria** can be applied to items in the **Service Catalog**. 

## User criteria

If you want to restrict a catalog item to a **specific user**, **group**, **role**, **company**, **location**, or **department**, you're probably best off using **User criteria**. **User criteria** checks the logged-in user's `sys_user` record for whatever condition you specify on the criteria record. So for example, if you want to only want users in the _Sales_ department to see a catalog item, you can do so by creating a **User criteria** record (**Service Catalog > Catalog Definitions > User Criteria**) with that denoted:

![image](https://github.com/jcmings/sn/assets/173635519/25e50d4c-947e-42a4-b4c4-2b0d389e43ea)

If you were to apply this criteria to a catalog item, users in the _Finance_ department would not be able to see that catalog item.

Sometimes the fields on a **User criteria** record aren't specific enough for your use case. 
For example, what if you want to only show a catalog item to users with a a X on their HR Profile? When we take a look at the **User criteria** record, we can't accomplish this.