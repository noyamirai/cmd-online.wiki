# Templating :newspaper:

Since we will be creating a matching application with Node.js, it is important to make sure this application is dynamic. As of now we have only learned how to create static websites or applications, however, no one wants static websites or applications! That's why we will be using a templating engine with Node.js. Templating helps us create reusable/dynamic layouts and partials. In these layouts and partials we can then display data from our database.

For the project team creator I had to do a little bit of research on all the different templating engines out there. I started by going through [this](https://expressjs.com/en/resources/template-engines.html) templating engine overview, provided by the Express Node package. I did not really find this list to be very informational, so I continued my search.

On [OpenBase](https://openbase.com/categories/js/best-nodejs-html-templating-engine-libraries) I was able to find a nice overview of their "Top 10 Best Node.js HTML Template Engine Libraries". Besides showing the so-called top 10 best templating engines, it also displayed relevant information I could use to make a decision such as weekly downloads (how popular is it?), last commit (is the engine being maintained?) and a user rating based on documentation, ease of use and performance. The top two templating engines this overview displayed were ejs and handlebars. These two templating engines have also been the engines our teachers sort of recommend you to use on information slides.

Templating Engine | Pros | Cons |
|-|-|-|
Handlebars | Clean syntax, easy to use, clear distinction between what is the templating engine and what isn't, big community, nice documentation | Cannot perform simple calculations, no autocomplete extension in VSC |
ejs | Javascript logic, reminds me of PHP, performance is faster than Handlebars, big community, active developers | not as readable as Handlebars, might appear as messy |

At first I wanted to go for ejs, simply because it is a popular templating engine that is being well maintained by it's developers, but also because the syntax kind of reminded me of php, so I figured I would not have any trouble learning how to use the engine. However, after seeing some usage examples in their documentation/in class (demonstrated by our teacher) and comparing it with handlebars, I quickly changed my mind. Handlebars' syntax is shorter and way easier to read, especially when having to write loops. Therefore I will be using handlebars for my matching application.

---

## Usage update

After having used Handlebars for quite some time, I have come to the conclusion that this templating engine might not be for me. I found it kind of tedious to use, especially since I was not able to find a proper autocomplete extension and formatter. Second, since I was not able to perform any calculations such as a for loop for example, I had some trouble with nested forEach loops. I feel like I might not have had experienced these issues with ejs. So, for my next project I will most likely be trying out ejs instead.

