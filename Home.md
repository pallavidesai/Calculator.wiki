# Calculator 

[Click here to go the app](https://friendly-calculator.herokuapp.com/)

## About the Calculator 

* It is web app which logs calculations as they happen and shares those calculations with everyone connected to the website
* Results will remain between sessions
* Only the the last 10 calculations are shown descending from most recent to oldest

## Limitations 

* I have deployed my app in Heroku(Free Trial)
* In the Heroku free apps the dynos seem to keep idling, so loading will be pretty slow for the first time
* Also, due to this idling, my old chat history will be lost
* But once you start using, chats stay between the sessions 
* I can fix this problem by installing the free New Relic add-on. It has an availability monitor feature that will ping your site twice per minute, thus preventing the dyno from idling.
* But it is not free, I will have to pay for it. 

## Areas of improvements 

* App is currently deployed in Heroku, which is single instance. It is not scalable and highly available. I would run at-least 2 instance for high availability
* I would save chat history in database, it is all in my memory now.
* I would enhance look and feel of the calculator UI 
* To make app more maintainable, modularized and for better performance, I would go for front end frameworks like Angular
* I would do registration, authentication and authorization of user  
* Currently calculator supports basic arithmetic calculations, I would implement scientific calculator 
 
## Technologies used

* Node.js
* HTML
* CSS
* JavaScript
* jQuery
* Deployed on Heroku

## Manual to use the web application 

1. Web app asks you to enter your name. User enters name and hits enter
![](https://github.com/pallavidesai/Calculator/blob/master/documents/FirstPage.PNG)
2. Web app welcomes user to the app and displays calculator. 
3. Last 10 recent calculations are displayed, if any available 
![](https://github.com/pallavidesai/Calculator/blob/master/documents/BearSecondUser.PNG)
4. Results will remain between sessions
![](https://github.com/pallavidesai/Calculator/blob/master/documents/TomThirdUser.PNG)
5. Simply close the window to exit

## References 

1. [https://www.geeksforgeeks.org/html-calculator/](https://www.geeksforgeeks.org/html-calculator/)
2. [https://devcenter.heroku.com/articles/deploying-nodejs](https://devcenter.heroku.com/articles/deploying-nodejs)
3. [https://www.pubnub.com/blog/nodejs-websocket-programming-examples/](https://www.pubnub.com/blog/nodejs-websocket-programming-examples/)



