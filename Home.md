## Welcome to the heylisten wiki!

If you are adding new code please use terminalMessage() instead of console.log() for all stdOut that has to do with normal operation of heylisten (eg. "Listening on port: 8080", "Connected to database").

## API

chat message - message in the chat  
playlist - updated playlist, server to client only  
playlist requrest - client to server only, only used when a client first joins a room  
playlist add - add a video to playlist, cliet to server only  
song finished - song finished playing, remove pos 0 from playlist, client to server only  
client list - list clients connected to a room, server to client only  
server message - server massages, server to client only  
nickname - nickname to be assigned to the id, client to server only  
nick request - nickname request, server to client only  
vote skip - cast a vote to skip a song, client to server only  
time - spot in the song the client is in, / not implemented  

## Playlist Object:

plObj = {  
    'id': parsed.id,  //id of the song for YT and link for SC  
    'title': titleVar, //title, set to "Checking Title..." by default  
    'platform': parsed.platform, //platform, "youtube" or "soundcloud"  
    'duration': 0, //length of the song  
    'startAt': 0 //starting point, 0 by default;  
};  

## Testing:

Make sure all elements of the website are displayed properly
(which they aren't thanks to Rott being a lazy asshole)

Simple test playlist:
* https://www.youtube.com/watch?v=qAeybdD5UoQ
* https://www.youtube.com/watch?v=1stxUqNJINE
* https://soundcloud.com/else-official/else-zephyr
* https://soundcloud.com/sjowgren/seventeen
* https://vimeo.com/66467175
* https://vimeo.com/138271771
* https://www.youtube.com/watch?v=rHuUJqNsezg
* https://vimeo.com/138720507
* https://soundcloud.com/mdkofficial/mdk-press-start
* https://www.youtube.com/watch?v=oEc_7qjaSFg


Test synching for all the players
Make sure videos skip
Test Chat
Test Nicknames
Test Voting  

##TO DO
message on who added a song
add remove, up/down vote  buttons
get nickname before announcing connection
set a limit for room length

## Room OPs to do list
1. add a db
2. write an auth token generator
  * 10 random characters.  
3. attach an op auth token to a room
4. give the person who created the room an op auth token
5. give all users auth tokens
6. new user list that contains
  * username
  * password
 * auth token
  *  hostname?
7. add remove song button to playlist in room.html
8. add up/down vote buttons to the playlist
9. add op panel to the room.html that contains
  * checkbox for making the room private
  * ckeckboxes for enabling and disabling commands
10. add a list of allowed commadns to the room
11. private rooms

### Database structure
MongoDB  
Every room should have three documents. Obviously the playlists and users
collections will be accesed a lot more often than room properties. For that
reason in order to increase the efficiency I decided not to keep everything in
a single document.

playlists collection  
{  
    room: "/roomname",  
    playlist: [{plObj = {   
        'id': parsed.id,  //id of the song for YT and link for SC    
        'title': titleVar, //title, set to "Checking Title..." by default  
        'platform': parsed.platform, //platform, "youtube" or "soundcloud"  
        'duration': 0, //length of the song  
        'startAt': 0 //starting point, 0 by default;  
    };  
}],  
    serverPlaylist: [contains tokens of users who added songs]  
}

users collection  

{  
    room: "/roomname",  
    users: [no toknes],  
    serverUsers: [list of users with their auth tokens]   
}  

room collection  
{  
    name: "/roomname",  
    opToken: "optoken",  
    commands: ["","",""],  
}  
