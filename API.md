# API

## What API's did you find that could be implemented in your project?
I used the Instagram Basic Display API to get the posts from a specific user and put the images on my pages.
The API was pretty easy to implement as the documentation/starter guides were very easy to follow.
I had some small problems in the beginning where my 'curl' wasn't handled correctly but i found out that was because of the arrangement of the url itself. So after i found out i didn't have any problems anymore.

## Uses of the Instagram Basic Display API
The Instagram Basic Display API is commonly used for getting:
- `Instagram Authentication Tokens`
- `Users Profile`
- `Users Images, Videos and Albums`

It sadly cannot get `insights`, `comments`, `stories` and `reels` of a users post or profile.

## How does it work?
To get the API to work properly you first need the Authorisation Token from your Test Users instagram account.
With this token you can send queries to the Instagram database to get info from your user profile or posts.
You can follow [these steps](https://developers.facebook.com/micro_site/url/?click_from_context_menu=true&country=NL&destination=https%3A%2F%2Fdevelopers.facebook.com%2Fdocs%2Finstagram-basic-display-api%2Fgetting-started%23step-4--authenticate-the-test-user&event_type=click&last_nav_impression_id=0Z94HEIprPEhYyN37&max_percent_page_viewed=65&max_viewport_height_px=892&max_viewport_width_px=1800&orig_http_referrer=https%3A%2F%2Fdevelopers.facebook.com%2Fdocs%2Finstagram-basic-display-api%2Fgetting-started&orig_request_uri=https%3A%2F%2Fdevelopers.facebook.com%2Fajax%2Fdocs%2Fnav%2F%3Fpath1%3Dinstagram-basic-display-api%26path2%3Dgetting-started&region=emea&scrolled=true&session_id=05RXZB6V8px5nrp5s&site=developers) to get the Auth Token. 
The API gives you an array of objects, based off your posts, together with their titles, captions, media urls etc.<br>
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/array.png" width="500px">
<br>
These values are then put in a looping template used on my website where I save those values in their designated element within the HTML.
So caption goes into the Caption element, media_url goes in the src of the img element etc.

These are then put into the template i made and explained before.