# 15. Organizations, projects and spaces

Chapter 5 built Acme's workspace. This chapter reads it back as an administrator would: who may do what to each level, what the screens show you and what they keep from you, and which actions belong to the operator rather than to you.

> **Setup.** The workspace of Chapter 5: Studio signed in as `john.doe` in **acme · People**.

## The operator's page

All the steps of this chapter happen in the Studio window, except those of **As the provisioner**, which the book ran in a browser (Chapter 2).

1. In the sidebar, under **SYSTEM**, select **Provisioning**. The line under the title reads "Organizations of this deployment and the routes only an operator may call. Every call carries the server key and the `sys:` user id below." The **Provisioner user id** is `sys:studio`.

2. The table lists each organization with its **Status**, its **Administrator** and its **Database roles**. Acme Corporation is **active**, administered by John Doe, and both **create** and **drop** read **nobody**. At the end of the row sit three icons: a power icon, a key icon and a bin.

   ![Provisioning: the organizations of the deployment.](images/15-01-provisioning.png)

3. The line under the title says what the page is: "the routes only an operator may call. Every call carries the server key and the sys: user id below." The field **Provisioner user id** holds `sys:studio` for `john.doe`: the page sends that identity, with the server key, which Chapter 4 called a provisioner. **As the provisioner** signs in as one.

## Organizations

1. Select **Organizations**, under **WORKSPACE**. "1 organization" lists Acme Corporation, `acme`, **active**, with the administrator's name and email, its address, its ID, and the times it was created and last updated, with `sys:setup` as the one who updated it. Since v0.193.1 **New Org**, **Status**, **DDL roles** and the bin are usable by `john.doe`, who holds the server key, and the note above reads "Create, status, DDL roles and delete are sent with the server key as sys:studio." The page then lists every organization of the Core, yours first, and **Edit** works only on the one you are signed in to. The shot shows v0.189.0, where **New Org** was greyed.

2. Read the four role lists at the foot of the row. **Read the org**, **Update the org**, **Delete the org (recorded, not checked)** and **Create projects** are all `admin`; the label of delete adds "(recorded, not checked)". **Create a database** and **Drop a database** read **nobody**: they are set by a provisioner, and until one names a role, nobody holds them.

   ![Organizations: Acme and the roles that act on it.](images/15-02-organizations.png)

## Projects

1. Select **Projects**. The People project lists its abbreviation, its engine and database, `PostgreSQL · acme`, its description and its ID. The row offers **Edit**, **Add database**, **Edit connections**, **History**, **Schema roles** and delete. **Schema roles** is the control Chapters 6, 16 and 19 keep pointing to; **As the provisioner** uses it. The shot shows it greyed, as it was in v0.189.0.

2. Select the arrow at the row's start. The row opens on three role lists, **Read the project**, **Change the project** and **Delete the project**, all `admin`, and two more, **Read the schema** and **Change the schema**, which read **nobody** and are "set by a provisioner". Under them, **Embeddings** reads "off · dimension not set (fixed at 1536)", and **Connections (1)** lists the connection to `acme`: the host and port, the user, the pool of 20 open and 5 idle connections, and the timeouts. The password reads as a mask; **Reveal passwords** is the way to see it.

   ![The People project, opened: roles and its one connection.](images/15-03-project-expanded.png)

The two schema lists are the reason Live database, Scan and Schema Changes answer 403 on a new project: nobody holds them yet. They are not a fault; the project is new, and filling them takes the server key. The next section fills them.

## As the provisioner

A provisioner is a sign-in whose user ID starts with `sys:`. Sign out and sign in again as `sys:setup`, as Chapter 5 did, or open a second Studio in a browser, which is what the book did (Chapter 2). Studio changed here after the book's run: a `sys:` sign-in now gets one screen only, and the schema roles are granted from an ordinary sign-in, on **Projects**. The shots of this section show v0.189.0, where the provisioner also walked **Projects** and **Provisioning**.

1. The one screen is **Organizations**, with no sidebar: **New Org** at the top, and on each organization its ID, **Status**, **DDL roles** and **Delete**. There is no **Edit**: an ordinary user changes an organization's details.

   ![Organizations as the provisioner: everything but Edit.](images/15-09-organizations-as-provisioner.png)

2. Select **DDL roles**. "Database roles of Acme Corporation": "Both start as nobody. Dropping a database also needs two confirmation tokens minted apart." The two lists, **Create a database** and **Drop a database**, take roles one at a time, "add a role, then Enter". Here both are empty.

   ![The DDL roles of the organization: both lists empty.](images/15-11-ddl-roles-dialog.png)

   Chapter 16 creates a database, which needs the first list. Type `admin` into **Create a database**, press `Enter`, and select **Save roles**: the chip "admin ×" appears, **Drop a database** stays "nobody", and "Database roles saved" follows. **Organizations**, read as `john.doe`, then shows on the card "Create a database (set by a provisioner): admin".

   ![admin in the Create a database list, ready to save.](images/15-13-ddl-create-admin.png)

   ![The roles saved: the organization's card names admin for creating.](images/15-14-create-role-saved.png)

   Chapter 16's **Drop it** drops a database, which needs the second list too. Type `admin` into **Drop a database** as well, press `Enter`, and select **Save roles**: both lists hold the chip "admin ×", and the card names `admin` under both **Create a database** and **Drop a database**. The first shot below fills both lists before saving, so the card behind the dialog still reads "nobody".

   ![admin in both lists, ready to save.](images/15-15-ddl-both-admin.png)

   ![Both roles saved: the card names admin for creating and for dropping.](images/15-16-ddl-both-saved.png)

   The book put both lists back to "nobody" when Chapter 16 was done, so the other shots of this chapter read "nobody".

3. Grant the schema roles from an ordinary sign-in. Sign out, sign in as `john.doe`, open **Projects** and select **Schema roles** on **People**. The dialog **Schema roles of People** says, among other things, "Saved with the server key as sys:studio."

4. Type `admin` into **Change the schema** and into **Read the schema**, pressing `Enter` after each, and select **Save roles**: "Schema roles saved".

   **Provisioning** makes the same grant by project ID: the key icon on Acme's row, **Schema (project)**, the ID in **Project id**, the roles, and **Apply**.

   ![v0.189.0: Provisioning as sys:setup.](images/15-10-provisioning-as-provisioner.png)

The next four shots show the same dialog in v0.189.0, opened by a `sys:` sign-in, which no longer reaches **Projects**.

![v0.189.0: Projects as the provisioner, with History and Schema roles live.](images/15-05-projects-as-provisioner.png)

![v0.189.0: the Schema roles dialog, both lists empty.](images/15-06-schema-roles-dialog.png)

![v0.189.0: admin in both lists, ready to save.](images/15-07-schema-roles-filled.png)

![v0.189.0: Schema roles saved.](images/15-08-schema-roles-saved.png)

The grant is for the role `admin` on the project: every user with that role, `john.doe` among them, may now read the shape of Acme's database and change it. Chapters 6, 16 and 19 return to their pages as `john.doe` and find them open.

## Spaces and features

1. Select **Spaces**. The three spaces of Chapter 5 are listed with their descriptions, IDs and owner. A note heads the list: "v2 has no way to delete a space: it goes only when its project or organization is deleted. The owner is whoever created it and cannot be changed. History is kept for the owner only."

   ![Spaces: dev, staging and prod, each with its owner.](images/15-04-spaces.png)

2. The same rule holds for features, on **Features** (Chapter 19): once created they stay with the project.

The rule changes how Acme plans its spaces. A space cannot be removed or handed to another owner, so `dev`, `staging` and `prod` are chosen with care; **Edit** can still change a space's name, contact email and description.

![Edit on a space: the name, the contact email and the description.](images/15-12-space-edit.png)

## Exercises

1. On **Organizations**, read the four role lists and the two database lists. Check which of them read **nobody**, and which control the provisioner's screen leaves out.
2. On **Projects**, open **People** and select **Reveal passwords**. Note what the page does, and select the control again to hide it.
3. On **Spaces**, open **History** on `prod` and read who touched it, and when.
