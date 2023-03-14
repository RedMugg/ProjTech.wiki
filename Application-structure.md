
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
