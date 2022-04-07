![image](https://user-images.githubusercontent.com/94458428/161578278-44b4857c-7bf6-4e81-8b85-82bd2cee7516.png)

I have chosen to do error handling as my topic. I think error handling is an important part of an app because it can prevent a lot of frustrations for the users of our app by clearly showing when something goes wrong.

## What is error handling?
A quote I really liked while doing my research for this topic was "Error handling refers to the anticipation, detection, and resolution of programming, application, and communications errors.". This quote explains exactly why error handling is so important for a website, app or application. 

## Error Handling in Node.js
There are a few different ways to implicate error handling in a project. Like error objects, handling exceptions with the try/catch statements, handling errors locally with the Then() statement. We used if/else statements for our error handling and we also used the push statement to push the message.

***

Down here you can see a couple of examples of the code we used for our error handling.
In this example we used the if statement to check if all the fields are filled in.

```javascript
 if (!name || !username || !email || !password || !password2 || !type) {
        errors.push({ msg: 'Please fill in all fields' });
 }
```

Here you can see that we used the if else statement again to check if the account already existed. By rendering all the data and checking if it already exists. If so, you will get a error message that says 'This email is already in use'.

```javascript
} else {
        User.findOne({ email: email })
            .then(async user => {
                if (user) {
                    errors.push({ msg: 'This email is already in use' });
                    res.render('./register', {
                        errors,
                        name,
                        username,
                        email,
                        password,
                        password2,
                        type,
                        bannerTitle: 'Inloggen',
                        bannerSubtitle: 'CMD Online'
                    });
 }
```


## Sources:
- [Definition error handling](https://www.techtarget.com/searchsoftwarequality/definition/error-handling)
- [404 image](https://www.the-guild.dev/blog/graphql-error-handling-with-fp)
- [Error handlin in Node.js](https://nodejs.dev/learn/error-handling-in-nodejs)