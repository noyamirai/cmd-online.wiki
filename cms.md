# :zap: CMS: Maijla Ikiz

As seen in [Database structure (Mongoose)](https://github.com/noyamirai/cmd-online/wiki/database), CMD Online has quite a lot of collections that are all somehow connected to each other. The process of adding or removing an item is extremely tedious since we have to consider all the link tables. Making sure everything is correctly linked to each other is super important for CMD Online. Linking the wrong id could cause CMD Online to either break or show incorrect data!

That's why I thought it would be beneficial to create a small CMS with add and remove operations. A CMS, also known as Content Management System, helps users create, manage and modify content of a website or application without having to code it. 

Since we did not have all the time in the world, I figured I should give us the ability to add courses and classes into the database.

Depending on which 'topic' (course or class) gets selected via the CMS index page, the user is prompted with the options to either add or remove said topic. Based on their input, a course or class is then added and/or updated along with all other relevant and accompanying collections.

## Headless CMS

> A headless CMS is a back-end only content management system (CMS) built from the ground up as a content repository that makes content accessible via a RESTful API or GraphQL API for display on any device. - [Storyblok](https://www.storyblok.com/tp/headless-cms-explained)

The topic stated that we should implement a headless CMS, however I did not find this to be neccessary in our case since we already had all CRUD operations for a CMS. Thus is why I created my own CMS :smile: