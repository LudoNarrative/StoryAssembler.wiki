# Summary
Content files are where you put all the fragments that can be assembled together to present to the player. This is where the writing lives, and this is where you set up the majority of the choice dynamics for your piece.

If you're trying this for the first time, your best bet is to open up the example.json file in js/StoryAssembler/data/scene-content and see how it works, and even just duplicate it and change the values (but be careful you step through each fragment and update it for your scene, especially the effects).

Because we use [HanSON](https://github.com/timjansen/hanson) to parse it, you can use `//` to comment the file (as in example.json). Especially with content files, it's a good idea to put a plain-English description of what a fragment or group of fragments are doing, so you can track down where to change things more easily later. You can visually segment things by just putting a comment line in (`//-----------------------------`)

# Data Structure
This file is just a big array of JS objects. Therefore, you should start and end it with square brackets, and each fragment should start and end with curly braces.
Example:  
```
[  
  {  
    //first fragment code  
  },  
  {  
    //second fragment code  
  }  
]
```  
