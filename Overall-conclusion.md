# Learning goals
For the last few weeks we've learned quite a few things:
1. Render Clientside and Serverside
1. How to set up a Service Worker
1. How critical rendering path works and what it can do for one's application.

## Clientside and Serverside
Most of the application is rendered server side, the reason being that it will work without Javascript. And users will be able to interact with your application faster, whereas with clientside rendering the will have to wait for the HTML/CSS to load and after that the Javascript etc.

I found a great explanation/image on [medium](https://medium.com/walmartlabs/the-benefits-of-server-side-rendering-over-client-side-rendering-5d07ff2cefe8)
![clientside rendering waiting time](https://miro.medium.com/max/1400/1*jJkEQpgZ8waQ5P-W5lhxuQ.png)

In the last week I had a little bit time left so I tried my hand at client side rendering, well I think I did? If the user visits the [Comic Overview page](https://marvel.nlvo.now.sh/comics) they'll see the 10 most recent comic books. And if they would like to see more they can. And this is accomplished by fetching new data from the server, which then returns a rendered section with 10 new comic books.

## Service Worker
From what I understand is it an extra layer in order for users to use your application offline and have push notifications. So it will act more like a native app. Unfortunately this is how far I got, with service worker. I would've loved to add the offline option, which isn't that of a necessity because the data will only update once a week (the comic page, the rest barely change if it change at all).

## Critical rendering path
As the application is quite small and even when I set the network condition at slow, there weren't necessarily any big changes I had to do. Quite frankly most of them where on the planning already. The only thing I forgot about was accessibility, I guess I did to much of that already with Browser Technologies..
A few things I learned were what initial view is, because who hasn't stared at a blank page while sitting in the train. How all these things like performances, SEO, accessibility had to do with one and another. But most importantly which steps the browser takes in order to render _one_ page.

# Conclusion
Last but not least, I do believe that I've pushed my boundaries as far as I can tell. Especially with things like rendering serverside but also a bit clientside. And things like Service Worker and Critical rendering path is something I would've never even thought about but how cool is it to be able, to install your own web app and eventually use it offline. And it is also responsive!