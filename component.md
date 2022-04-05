# Progressive enhancement :rainbow:

For the front-end part of the project, we were tasked with adding progressive enhancement into our feature. 

> Building progressively means that I’ve avoided the need for a bunch of fixes and polyfills for older browsers. If something isn’t supported then the app provides a simpler method. - [Andy Bell](https://archive.hankchizljaw.com/wrote/the-power-of-progressive-enhancement/)

Nowadays there are a lot of things we need to keep in mind when developing websites and web applications. One of those things is questioning (and testing) whether something you have build also works in a different browser. Unfortunately, not everyone uses the same browser as you, meaning your site might look totally different on an older browser!

Instead of punishing users for having a different or older version of a browser, we should make sure everyone has the same experience (or at least a minimum viable experience). For example, if the user's browser does not support Javascript, or if they for some reason have it unabled in their settings, the website should not break for them. Instead, the website should provide the "default" experience. It will be the same process experience, except they might have to perform one extra step to get there.

That's why progressive enhancement is such an important part of front-end development. The internet is available to everyone, so your website should be to.

---

For CMD Online, Maijla created the matching feature of the application. Based on skills of students, and input from the user, the application compares students' skills with each other and makes sure there are no students inside a team with the same skills.

To create teams, the user or in this case a teacher, has to navigate to one of their classes through a given course. To give off an "app" feel, Maijla designed the form to be like a pop-up that slides up from the bottom of the screen. At first she tried to build this pop-up effect with HTML checkboxes and pure CSS, but was quickly met with difficulties such as not being able to uncheck checkboxes in CSS. Maijla had no other way but to use Javascript.

This is where progressive enhancement comes into play. Because not every user's browser supports Javascript, Maijla did not want to punish them for it and keep it simple by telling them they need javascript to create teams. This argument is false anyway, the matching feature does not rely on client-side Javascript, everything happens in server-side. So, instead of not letting them create teams, she made a seperate page dedicated to the form itself and proceeded to turn all the buttons (those that would trigger the form from coming up) into anchor tags with hrefs that will direct the user to the form page. This would be the "default" experience!

Maijla then proceeded to add a javascript to the pages with form trigger buttons, because if a user's browser DOES support javascript, the script will be loaded in! Once the script gets loaded in, it grabs the form trigger anchor tag and changes the href. So now, when a user's browser supports Javascript, they will have a "smoother" experience since the form will pop-up on the same page.

![Team creator forms](./assets/team_creator-forms.jpg)

Maijla also added a small component into the form trigger script that checks whether or not a user has done a swipe down motion with their finger on the form element. When swiping down, the form will be dismissed.