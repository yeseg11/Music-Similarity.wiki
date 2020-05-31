# Music Similarity

## install :
  * 1. Click on the [link](https://postjceac-my.sharepoint.com/:u:/g/personal/sagima_post_jce_ac_il/EbWvxQxLV55Hkl_hFCs7dO8B96D-tJI_HEhC0ja4ngZQTQ?e=iPKQpQ) and download the dump file, unzip it, add it to Final folder.
  * 2. Open terminal and write "mongorestore dump".
  * 2.1 If we have node_modules - delete it.
  * 3. run npm i --force to install the node_modules- write "npm install".
  * 4. In a new terminal run "node app.js ".
  * 5. Open the broswer and go to address: "localhost:3000".
  * 6. Use the app.
    
### commits:
   *  1. to update the youtube videoId,views and tags ,run the file "scraptYoutube".
   * 2. to update the mongodb collection from MusicBrinz run : "DEBUG=app:* year=1800 toYear=2018 node mbScrapt.js".
   * 3. musicBranin to mongo records: node mb2mongo.js.