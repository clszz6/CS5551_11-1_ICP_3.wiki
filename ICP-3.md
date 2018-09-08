# ICP 3 

## The main page

![main](https://github.com/clszz6/CS5551_11-1_ICP_3/blob/master/screenshots/Screen%20Shot%202018-09-07%20at%2011.29.16%20PM.png)

Very simple design made with bootstrap and some personal css. The bootstrap comes in handy to quickly style a webpage. What was used mainly were containers and input style.

## Having a successful result

![success](https://github.com/clszz6/CS5551_11-1_ICP_3/blob/master/screenshots/Screen%20Shot%202018-09-07%20at%2011.29.30%20PM.png)

When you input a food item and the result was successful, then the calories and weight in grams is properly displayed down below for the user. 
Used an angular.js controller for data handling portion. The user will enter the data and hit submit, the controller will take the data and make an http call, parse the response for the correct data, and then the controller will display the info back to the webpage.

## Having an error

![error](https://github.com/clszz6/CS5551_11-1_ICP_3/blob/master/screenshots/Screen%20Shot%202018-09-07%20at%2011.29.39%20PM.png)

When you input an item that is not a food item, it will throw an error. 


## Issue

The big issue I had was not getting the text-to-speech portion. I was getting CORS issues and nothing I tried seemed to work. I tried a proxy, a cors bypass url extension, downloading the text-to-speech sdk package, and trying to use the command line to use curl(impossible with js). With all the effort tried, I was bested. 
