# Gameplay Metadata

## About Gameplay Metadata

Players can edit the title and description of a video to post.
Moreover, developers can add various gameplay data to it, 
which is called "Gameplay Metadata" here.

Players can quickly know summary of gameplay from the gameplay metadata listed in the video player page.
And also, players can search the videos by using gameplay metadata, like "tags".
For example, if you add a weapon's name to the  gameplay metadata of videos, players can search videos by a weapon's name and get the list of videos in which that specified weapon is used.

You can set the gameplay metadata to videos to post, but can't re-edit them.

### Differences With Score Category

You can also set score category of a video to post.

- Score Category
  - A video can have a single cateogry.
  - Players can sort videos by scores.
  - To use a new score category, you need to register it at [dashboard](https://developer.lobi.co/myapps).

- Gameplay Metadata
  - A video can have multiple gameplay metadata.
  - Players can't sort the order of videos by values.
  - You can use new tags without registrations.

### Format

Gameplay metadata is like "tag", but is structured as a list of key-value pairs.
In program codes, it represents as a JSON object like below.

```json
{
  "stage": "Dark Forest",
  "party": [
    "LobiCat",
    "Rudolf",
    "Naomi"
  ]
}
```

The keys and values have restrictions below:
 - A key string can consist of no more than 40 alphanumeric (or [-_.]) characters.
 - A value can consist of no more than 100 characters ( exclude space character ), or a list of those strings.

Invalid keys or values are ignored.

## Implementing

### Adding Gameplay Metadata

Gameplay metadata is set by the parameter of the method to post a video.

```cpp

LobiAndroidRec::presentLobiPostWithTitle(
    // Title
    "My Best Play",

    // Description
    "This is my first video!",
    
    // Score (pass 0 if not used)
    0,
    
    // Score Category (pass "" if not used)
    "",

    // Gameplay Metadata
    "{\"party\":[\"LobiCat\",\"Rudolf\",\"Naomi\"],\"stage\":\"Dark Forest\"}"
);
```

### Displaying specific gameplays

You can directly open the list of specific videos by gameplay metadata, by using the parameters of `presentLobiPlay` like below.

```cpp
// Ex. Opening the list of videos like:
//  - have both of "LobiCat" and "Rudolf" in the party members 
//  - adventures in "Dark Forest" stage
   
LobiAndroidRec::presentLobiPlay(
    // UserExID (set "" if not used)
    "",

    // Score Category (set "" if not used)
    "",

    // Search only voice overlayed videos
    false,

    // Gameplay metadata
    "{\"party\":[\"LobiCat\",\"Rudolf\"],\"stage\":\"Dark Forest\"}"
);

```

If you specify multiple items of gameplay metadata for searching, the result matches all of those conditions. 

## In Video Player Pages

Video player pages display the list of the values of gameplay metadata, like the list of tags. 
(ex. "LobiCat", "Rudolf", "Naomi", "Dark Forest")

Tap the one of those to see the list of videos which have the same one as gameplay metadata.
(ex. A player can tap "LobiCat" and get the list of videos which have "LobiCat" as an item of "party".)

