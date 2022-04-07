![Passport logo](https://www.startpage.com/av/proxy-image?piurl=https%3A%2F%2Fcamo.githubusercontent.com%2F6835eb33bb0e58ae663c7b9baeddf2a76cc6cf98862769eddbe22ee45c00a17b%2F687474703a2f2f63646e2e61757468302e636f6d2f696d672f70617373706f72742d62616e6e65722d6769746875622e706e67&sp=1649250990T7f7a7ce6b608aff985b330f7c0c7dc57a9850f382e30e5b97d0046b2ca10d7c9)

***

# What is authentication?
User authentication just like password hashing is a key feature within our web app. Without these features a login an registration is useless, without hashing passwords would be saved in plain text which is a **HUGE** no no and without authentication users can access areas of the web app without logging in (pages such as teacher and admin profiles).

# Passport
Passport is authentication middleware for Node. There are over 500 ways to authenticate using Passport called strategies. Strategy we will be using is called `passport-local` as we will using the users username and password to authenticate them.

## Usage
We start by installing this node module by running `$ npm install passport-local` in our terminal and requiring it in our code: `const passport = require('passport');`. Next we write the middleware for Passport.js: 
```javascript
app.use(passport.initialize());
app.use(passport.session());
```
### Local strategy
Now we can start writing the code for user authentication, here is an example of how your code can look like. We start by specifying which authentication strategy we are using. Next we check the username the user filled in in the input field to see if it matches any username within the database, if the username isn't found a message will display saying that that username has not been registered. When a user **is** found it will check if the input password matches the password within the database, when the passwords match the user logs in and a session is established it does this by serializing the user ID, if the user reloads the page or change pages the **ID** is used to find the user and maintain the session. 

```javascript
const localStrategy = require('passport-local').Strategy;

passport.use(
        new localStrategy({
            usernameField: 'username'
        }, (username, password, done) => {
            // Match user
            User.findOne({
                username: username
            }).then(async user => {
                if (!user) {
                    console.log('username not found');
                    return done(null, false, {
                        message: 'That username is not registered'
                    });
                }

                const match = await argon2.verify(user.password, password);
                if (match) {
                    return done(null, user);
                } else {
                    console.log('password incorrect');
                    return done(null, false, {
                        message: 'Password is incorrect'
                    });
                }
            });
        })
    );

    passport.serializeUser((user, done) => {
        done(null, user.id);
    });

    passport.deserializeUser((id, done) => {
        User.findById(id, (err, user) => {
            done(err, user);
        });
    });
router.post('/login', (req, res, next) => {
    let errors = [];
    passport.authenticate('local', {
        successRedirect: '/',
        failureRedirect: '/users/login',
    })(req, res, next);
    errors.push({ msg: 'email not found' });
});
```
### Protecting routes
We'll need to protect the routes, in order to ensure visitors to our web app don't have access to pages only logged in users have access to. we do this by checking if the person viewing the web app is authenticated:
```javascript
ensureAuthenticated: function(req, res, next) {
        if (req.isAuthenticated()) {
            return next();
        }
        res.redirect('/users/login');
    }
```
And adding `ensureAuthenticated` to our `router.get`. Now if the user tries to access this route without logging in it will redirect to the login page.
```javascript
router.get(`/courses`, ensureAuthenticated, (req, res) => {

} 
```
# Sources
* [Documentation for Passport.js](https://www.passportjs.org/concepts/authentication/)
* [Protected routes](https://morioh.com/p/88d350eef785)

