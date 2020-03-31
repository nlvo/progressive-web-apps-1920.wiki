# Optimize the performance
It is important to optimize you application so your users will get the best experience possible. To do so I tested my application and the result were not bad.

![image](https://user-images.githubusercontent.com/8554238/78041196-b2b59f00-7370-11ea-8794-75b4c0b91b53.png)

### Performance
![image](https://user-images.githubusercontent.com/8554238/78042383-31f7a280-7372-11ea-8a45-6ca3f2f9e9d6.png)
At first I didn't know the API had multiple versions of images, so I just used the `/name-img.jpg`. But it turns out it did and it was quite easy to implement by adding portrait `/name-img/portrait.jpg`. I also finally got around to minify my CSS and Javascript files, which also helped a lot.

### PWA optimized
1. Not redirect HTTP trafic to HTTPS (heroku)
1. Meta tag for theme-color
1. No valid apple-touch-icon
In the end I opted for Zeit Now instead of Heroku, which might sound a bit silly to do just for the HTTPS. But I did it anyway.

### SEO
1. Alt attribute
1. Meta description

### Accesibility
1. Alt attribute
1. Associated labels

## Before
![image](https://user-images.githubusercontent.com/8554238/78041196-b2b59f00-7370-11ea-8794-75b4c0b91b53.png)

## After
So after all these little changes this is the result.
### Zeit Now
![image](https://user-images.githubusercontent.com/8554238/78044594-35405d80-7375-11ea-8b55-b2e0624f6739.png)
https://lighthouse.zeit.sh/reports/marvel-3df2rzu9h.now.sh
En the only reason why I didn't hit a 100 on SEO, was because `x-robots-tag: noindex`. Which is caused by Zeit, if I'm correct.

### Locally
![image](https://user-images.githubusercontent.com/8554238/78041619-38394f00-7371-11ea-8638-580961af151b.png)
Zeit now has a lighthouse intergration (beta). 
And locally SEO is perfect but best practices are a bit lower 93, which is caused by `TypeError: Failed to execute 'fetch' on 'WorkerGlobalScope': 'only-if-cached' can be set only with 'same-origin' mode at https://marvel.nlvo.now.sh/service-worker.js:30:12` and I believe it is a [Chrome bug](https://stackoverflow.com/questions/51533221/workbox-service-worker).

## Conclusion
As my application was quite small and most of the performance checks in Google Devtools Audits where pretty high already. I thought why not try to get te maximum score, which I actually achieved (kinda as you can tell).