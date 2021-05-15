[I have an interview with sellbackyourbooks.com on May 12 at 12 pm.  Here’s the job description.](https://twitter.com/ManOficio/status/1390787254965112834?s=20)
I only have a few days before the interview so I need to whip up something really quick.  I believe I can create an API and a Web front end in the same repo.  I've done a HelloWorld of this with [Apigility](https://apigility.org/).  It was just that.  The site had no functionality beyond the installation so this time I'm going to develop a book selling app.

The job description calls for use of eBay Web services so I'm going to see how I can incorporate them into my design.  I'm not finding sources on the internet to help me do this.  I'm going to skip with eBay Web services research and go straight to building a the app.  

I installed [Laminas API Tools](https://api-tools.getlaminas.org/).  It's the new port of Apigility.  The installation was not as straightforward as I though it would be.  It looks like the project is falling part.  It wouldn't be choice of Web API.  I would choose Spring Boot these days but since this is a PHP job I'm applying to I need to look elsewhere.

[Build a Simple REST API in PHP](https://developer.okta.com/blog/2019/03/08/simple-rest-api-php)

[How To Create A Simple REST API in PHP? Step By Step Guide!](https://codeofaninja.com/2017/02/create-simple-rest-api-in-php.html)

A Goodle search for 'php api' returns these articles.  They look great.  I plan to follow them for this project.  I'm going to start with the second one because it's an API about products.  That's more generic than the first which is about a person object API.  They are both important but the second will be more useful.  The second also has other tutorials related to eCommerce in PHP so I'll probably follow those next.

The second article is hard to follow.  There's not even a repo.  Going to the first now.  It's the same story.  Heading to YouTube. 

[PHP REST API From Scratch](https://youtube.com/playlist?list=PLillGF-RfqbZ3_Xr8do7Q2R752xYrDRAo)  This looks OK.  At least there's a repo.

I might use this to set up a database and get up and running.  Then I might check out some other tuts.  I might even go back to the ones above.  I might also try to make a version using Laravel Lumen.  

I'm up and running with the YouTube tutorial but I'm getting bored.  Now that I have a working environment set up I'm going back to the second article.  

I'm getting Error 1292 on column 'created' when I run the category table insertion script.  

Error Code: 1292. Incorrect datetime value: '0000-00-00 00:00:00' for column 'created' at row 4

I see some solutions online that say to update the config file.  It didn't work.  I just changed '0000-00-00 00:00:00' to '2000-01-01 00:00:00'.  That worked.  

I'm going to read the Laravel Lumen documentation and try to set something up.  This will likely be the code I submit to this repository.  Then I'll develop it in to a product system according to the article above.  

[Building Ecommerce Website With PHP Lumen Laravel And Nuxtjs](https://webmobtuts.com/backend-development/building-ecommerce-website-with-php-lumen-laravel-and-nuxtjs/)

This article is a fast forward of what I'm trying to do.  The only difference is that instead of selling the items you are buying them.  A few tweaks could turn this into a money store where you look for the items you want to sell, put them in your cart and checkout.  Once you send in the items you receive the money.    

At this point I'm going to create two more repositories.  One for the back end and one for the front end.  I will link to them here.    

[Let’s Develop an E-Commerce Application From Scratch Using Java and Spring](https://medium.com/javarevisited/lets-develop-an-ecommerce-application-from-scratch-using-java-and-spring-6dfac6ce5a9f)

By the way.  This looks like a good resource for the same thing in Java.  

I got the Lumen Web shop to work on my machine.  Now I would like to take it a step further and put it on AWS so I could show it to the team.  This article explains how to work with Apache and Nuxt.

[How I deployed my Nuxt app on a rasberry pi](https://dev.to/thomas_ph35/how-i-deployed-my-nuxt-app-on-a-rasberry-pi-3apl)



 