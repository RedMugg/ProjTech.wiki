
This code renders the list of photo's that has been imported through the Instagram API
<br>
```
async function onhome(req, res){
        res.render('list', {data: instaPhotos})
    }
```
<br>
This is the code that imports the photo's
<br>
```
// Setup instagram API
async function insta(){
    let resp;
    try {
        let instaAccessToken = InstaToken;
        resp = await axios.get('https://graph.instagram.com/me/media?fields=media_type,media_url,caption&access_token=' + (instaAccessToken));
        resp = resp.data;
        instaPhotos = resp.data;
        console.log(resp);
    } catch (e) {
        console.log(e);
    }

    return(instaPhotos);
}
insta();
```

Joe