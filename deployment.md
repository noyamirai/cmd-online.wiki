# Deployment :globe_with_meridians:

Most of the time when we're developing, we do this in our own local environment. However when your project is finished and ready to be shown to the world, we need to make sure others can actually view it. That's why we deploy our project onto a hosting service.

There are various options available, but since our web application was created with Node.js we need hosting service that supports this language. A hosting service such as Github Pages only supports static HTML, not really ideal for our web application.

School recommended the following options for deployment:
- [Digital Ocean](https://www.digitalocean.com/): cloud-based service (Infrastructure as a Service)
- [Heroku](https://dashboard.heroku.com/home): software and hardware tool (Platform as a Service)

Most of my teachers, the articles I have read about Heroku and Digital Ocean, all mention how Heroku is easier to use and **free** for side projects! It also manages the infrastructure side of the job (managing servers and databases), so we developers have an easier time with deployment and can focus on our applications.

---

Since I simply did not have the time to figure out how either of these services work due to deadlines coming up, I went for the Heroku option. It only took me a few minutes and my application was up and running! All I had to do was create a new file into my root folder for Heroku to understand how my application would work (`Procfile`). After that I had to basically copy my `.env` into Heroku's own config file in order to gain access to my database.   