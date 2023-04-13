# Progressive Enhancement
## What is progressive Enhancement?

Progressive enhancement is a method used in web development and other programming fields where u make a product step by step without those steps depending on eachother. <br> As the visual example below shows: <br>
<img width="500" alt="Screenshot 2023-04-14 at 00 41 20" src="https://user-images.githubusercontent.com/34220602/231898481-98ec65ec-cb8c-4f99-9a15-86cf602d1660.png"> <br>

So you start creating a website, make the basic experience work without any special additions and then check for any defects.
When you have this working you start adding new things like special animations through extra CSS or Javascript. Eventually you will have two experiences. One where all the extra additions are working and make your, in this case, website look nice and clean. And the other is what we call the "Default" experience. This experience is focussed on the main features of your website and does it work without any special, and sometimes 3rd party, additions.

In other words, progressive enhancement is the programming of a product starting with a vanilla experience and iterating on that vanilla experience by adding extra features, styling etc. <br> <br>
Youtube and Twitter both have different ways of progressive enhancement:
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/youtube.png" width="100%">
Youtube basically doesn't work at all when you disable the Javascript.
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/twitter.png" width="100%">
As you can see the twitter one has a callback when the javascript is disabled and asks you to enable it.

## Progressive Enhancement in my app
Because I stayed vanilla with my Photo Matching App and didn't use any framework or 3rd party stylesheets the whole app still works when you disable javascript and embedded stylesheets.
As shown below: <br>

https://user-images.githubusercontent.com/34220602/231900901-5e5f9161-ba2d-40a1-afa3-e91a418da275.mov

<br>

Also, because i kept it really vanilla the app works on every browser, even the ones where most of the time more coding is needed for things like animations. (Safari for example)
