# API

## What API's did you find that could be implemented in your project?
I used the Instagram Basic Display API to get the posts from a specific user and put the images on my pages.
The API was pretty easy to implement as the documentation/starter guides were very easy to follow.
I had some small problems in the beginning where my 'curl' wasn't handled correctly but i found out that was because of the arrangement of the url itself. So after i found out i didn't have any problems anymore.

## Uses
The Instagram Basic Display API is commonly used for getting:
- `Instagram Authentication Tokens`
- `Users Profile`
- `Users Images, Videos and Albums`

It sadly cannot get `insights`, `comments`, `stories` and `reels` of a users post or profile.

## How does it work?
To get the API to work properly you first need the Authorisation Token from your Test Users instagram account.
With this token you can send queries to the Instagram database to get info from your user profile or posts.

The api gives some values like 'media_url', 'media_type', 'caption' and 'id'.
<br>
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/array.png" width="500px">
<br>
These are then put into the template i made and explained before.