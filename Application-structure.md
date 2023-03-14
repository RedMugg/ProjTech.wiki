# Application Structure

## How does the client / server flow work in your application?
This code renders the list of photo's that has been imported through the Instagram API
<br>
``
async function onhome(req, res){
        res.render('list', {data: instaPhotos})
    }
``
<br>
<br>
This is the code that imports the photo's
<br>
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/instaCode.png" width="100%">
<br>
<br>
And this is where the data gets dropped (The template)
<br>
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/templateCode.png" width="100%">

The rendered result:
<br>
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/darboard.png" width="300px">

Then for the like feature I used this code to render the liked page:
<br>
`
    async function onLikesDetail(req, res){
        const findResult = await col.find({}).toArray();
        console.log(findResult);
        res.render('likesDetail', {data: findResult})
    }
`
<br>
<br>
It needs a client side input:
<br>
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/clickFunction.png" width="100%">
<br>

This click function is connected to this server side function, pushing the url of the picture to the database:
<br>
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/pushUrl.png" width="100%">

## What data gets send from the client to the server?
The data that gets send to the server is the url of the clicked image.

## What do you do with the data on the server? (clean / filter etc.)
I get al the data from the server and put it on one page (the Liked photo's page).

## How did you structure your routes (did you mvc)?
I made the routes and called on a function per route
<br>
Route
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/route.png" width="100%">
<br>
Function
<img src="https://github.com/RedMugg/ProjTech/blob/main/assets/images/functionRoute.png" width="100%">
<br>
