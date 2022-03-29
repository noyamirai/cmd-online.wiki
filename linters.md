# Linters :hammer:

Linters are automated tools that help you debug your code and prevent issues. They scan the source code for common programmatic and stylistic errors, upon which they will send you a report back on how to fix them. 

Using a linter will improve your code quality and makes sure your code is readable and easy to maintain. So, for my project I looked at the following (and considered to be popular) Javascript linters and wrote down their pros and cons:

Linter name :construction_worker:   | Pros :white_check_mark:                                                                                    | Cons :no_entry_sign:
------------------------------------|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------
[ESLint](https://eslint.org/)       | Free, highly customizable, ES6 support, VS Integration, focuses on quality not style, write your own rules | Maybe too much customization options, errors fixed automatically
[JSLint](https://www.jslint.com/)   | Free, sensible default rules                                                                               | Does not allow much configuration, Supports ES6 but needs to be configurated, unorganized documentation
[JSHint](https://jshint.com/)       | Free, more configuration options than JSLint, comes with sensible default rules, nice documentation        | Supports ES6 but needs to be configurated, add comments in code to ignore rules
[JSCS](https://jscs-dev.github.io/) | Free, ES6 support                                                                                          | NO LONGER DEVELOPED!

I personally have not used a linter before, because I am pretty strict and disiplined when it comes to coding but I do see how using a linter will improve my overall coding quality. I recently switched from ES5 to ES6, meaning I sometimes still make a few mistakes such as using regular quotations instead of backticks. 

Since I am not familiar with any linters, I also am not sure what I am looking for when it comes to the available Javascript linters. As seen in the table above, I was not able to find any "good" pros for JSCS and JSLint, they mostly had cons that I considered to be essential. 

ESLint and JSHint seem the most interesting to me. ESLint is highly customizable, and I like how it lets you write your own rules, but I fear it might be too customizable for my liking? However, since I have a certain style for coding, I think a linter that allows customization will fit me the best. A big downside for me when it comes to JSHint is how you have to add comments inside your own source code to override default rules. This would unneccesarily clutter my code.

So, weighing all these pros and cons and comparing them with each other, I will be using ESLint and try to configurate it to my liking.
