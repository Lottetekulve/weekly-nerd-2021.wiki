# Local storage and why i'm in love with it

## What is local storage?
Local Storage is used to store information in the user’s browser for the website that they are currently visiting. Everything stored in Local Storage, has to be in the form of a string. Hence, if you want to store an array or object into Local Storage, you would first need to convert it into a string. Local Storage is able to hold information and stays saved in the browser until the user clears the Local Storage or it's deleted by the website they are visiting. 

## Possible uses of local storage:
1. Saving a user’s username to local storage. This enables automatically filling in the username and therefore improving efficiency and saving time for the user. 
2. Saving a user’s preference like the use of the light or dark mode version of a website.
3. Saving a user’s location to show users personalised information based on their location.
4. Saving user’s choices they made on the website. An example is with buttons: the information is saved and can, later on, be read and used. 
Moreover, these are only a few examples of what local storage can be used for. However, you can basically save everything you want in local storage, from strings like usernames to user-actions like how many times someone clicked on a button.

## Functions of local storage
When you want to save information in local storage, a developer will always start with setting an item in local storage. Maybe you want to save the username. The key would be username and the value would be what the user chooses. For example, you can get the value from an input field.
```
localStorage.setItem(key, value)
```

Once you've set an item in local storage you can use it. Maybe you want to display the username in your app with a welcome message. You then use this function. Once you've got the item from local storage you can assign it to a variable en place the variable in de the welcome message.
```
localStorage.getItem(key)
```

Furthermore, you can also remove an item or clear the entire local storage with these functions. You will most likely use this when you're testing the app and you want to clear out the information that you created. Another possibility is when the user leaves the website and you don't want to save the information.
```
localStorage.removeItem(key)
localStorage.clear()
```

## Why I love local storage
Local storage is really easy to use and often comes in handy. It has only 4 functions, while having endless possibilities to save information. The thing I love most about it is that i doesn't delete when you leave de website. So when you come back to the website the saved information is still there. You can use the information to display a name of a user or someones score, and they won't lose it when they leave the website. 

## Why some people don't love local storage
Local storage only works when someone allows cookies or has their cookies on. This could be a mayor problem if your website only makes use of local storage and no other sort of saving system, like a database. For example, when a user plays a game on your website and gets 150 points, he will lose his 150 points and has to start all over again when the user closes the website without having cookies on. Even though this is only a game, the limitations can have more severe consequences in the case of more serious matters. To illustrate, think about this with a document. You've just filled out 100 questions with multiple lines of text and you close the page before saving. Everything will be gone and the user will probably not fill it out again, except if it's really important but then the user will be super frustrated and you won't get good reviews. 

## Conclusion
Local storage is easy, fun and useful. However, without cookies on you can forget all the local storage support. It's important to always have a backup, like a database.

### Sources:
https://www.smashingmagazine.com/2010/10/local-storage-and-how-to-use-it/
https://michalzalecki.com/why-using-localStorage-directly-is-a-bad-idea/
