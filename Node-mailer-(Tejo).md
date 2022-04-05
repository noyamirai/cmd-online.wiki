# Node mailer.
![image](https://i1.wp.com/community.nodemailer.com/wp-content/uploads/2015/10/n2-2.png?fit=422%2C360&ssl=1)

## What is Nodemailer
Node-mailer is a node module that can send e-mails to the user.
Node-mailer is the most commonly used node module when it comes to sending e-mails.
Node-mailer can be used for multiple things like: Email conformation, password changing and register confirmation. 
Node-Mailer also falls under the Mit lisence.

## Usage
Before you start writing code in your js you first need to install and require nodemailer.
For this you need to do `Npm install nodemailer` then you need to require it by typing 
`const nodemailer = require('nodemailer');` in your .js file you want to use it.<br>
Node-Mailer has 3 staps: Transport setup, mailoptions and sendmail.

### Transport setup
In het transport setup fase you set up the mail acount from wich the mail will be sent.
There are multiple services you can sent the mail from Gmail, SMTP, sendmail, SES and stream.
SMTP and gmail are the most used ones.
Gmail is the most easiest to use it also comes with a catch.
Your aplication is most likely a less secured aplication acording to google and gmail does not acept mails from less secure aplications.
[Luckily there is a slidebar in wich you can choose to enable mails from less secure apps](https://myaccount.google.com/lesssecureapps?pli=1&rapt=AEjHL4Orm9r7oSVMJXSg1_mC3jJ5EGWkbY9nuyT4Xsgt1_SJqDMWaQFDZzenAxi65hzeHE4HVL_hANXUDFQ4lLMHtzGE5j4Egg).
Besides the service you also need to do the auth.
Wich exist of your emailadress and password you want to use.
Don't forget to put those in your .env file.
Under is a example way to do the transport setup in node.js.
```
                            let transporter = nodemailer.createTransport({
                                service: 'gmail',
                                auth: {
                                    user: mailuser, 
                                    pass: mailpass, 
                                },
                                tls: {
                                    rejectUnautorized: false
                                },
                            });
```
## Mailoptions
In this one your gonna fill in what is gonna come in the mail you want to sent to the user.
Like the titel and content.
Also you need to define to who the mail is gonna be send to.
```
                            let mailoptions = {
                                from: 'Cmd-Online',
                                to: email,
                                subject: 'Cmd-Online',
                                text: 'Regegisteert',
                                html: '<b> Uw registratie bij de cmd-online aplicatie is gelukt <b>',

                            };
```







## Sources
* [Site from node-mailer](https://i1.wp.com/community.nodemailer.com/wp-content/uploads/2015/10/n2-2.png?fit=422%2C360&ssl=1)