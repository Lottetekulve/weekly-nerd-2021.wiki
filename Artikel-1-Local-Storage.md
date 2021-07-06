# Local storage and why i'm in love with it

## What is local storage?
Local Storage is used to store information in the user’s browser for the current website that they are visiting. Everything that is stored in Local Storage has to be in the form of a string, so if you wanted to store an array or object into Local Storage you would first need to convert it into a string. Local Storage is also able to hold more information than cookies and would stay saved in the browser until the user clears their Local Storage or it's deleted by the website they are visiting.

## Possible uses of local storage:
1. Saving a user’s username to local storage so the next time they visit the website they don’t have to enter their username.
2. Saving a user’s preference if they would like to use the light or dark mode version of a website.
3. Saving a user’s location to show them different information based on their location.
4. Saving user’s choices they made on the website, for example with buttons, to be able to read those choices later on and use them.
These are a few options of what you can use local storage for, but you can basically save everything you want in local storage, from usernames to how many times someone clicked on a button.

## Functions of local storage
You will always start with setting an item in local storage. Maybe you want to save the username. The key would be username and the value would be what the user chooses. You can get the value for example from an input field.
```
localStorage.setItem(key, value)
```

Once you've set an item in local storage you can use it. Maybe you want to display the username in your app with a welcome message. You then use this function. Once you've got the item from local storage you can asign it to a variable en place the variable in de the welcome message.
```
localStorage.getItem(key)
```

You can also remove and item or clear the entire local storage with these functies. You will most likely use this when you're testing the app and you want to clear out the information that you created or when the user leaves the website and you don't want to save the information.
```
localStorage.removeItem(key)
localStorage.clear()
```

## Why I love local storage
Local storage is really easy to use, but often comes in handy. It has only 4 functions but endless possibilities to save information. The thing i love most about it is that i doesn't delete when you leave de website. So when you come back to the website the saved information is still there. You can use the information to display a name of a user or someones score, and they won't lose it when they leave the website.

## Why some people don't love local storage
Local storage only works when someone allows cookies or has their cookies on. This could be a mayor problem if you're website only counted on local storage and no other sort of saving system, like a data base. For example when a user plays a game on your website and get 150 points but then closes the website without having cookies on, he will lose his 150 points and has to start all over again. But of course this is only a game, but think about this with a document. You've just filled out 100 questions with multiple lines of text and you close the page before saving. Everything will be gone and the user will probably not fill it out again, accept if it's really important but then the user will be super frustrated and you won't get good reviews. 

## Conclusion
Local storage is easy, fun and useful, but without cookies on you can forget all the local storage support. It's important to always have a backup, like a database.

### Sources:
https://www.smashingmagazine.com/2010/10/local-storage-and-how-to-use-it/
https://michalzalecki.com/why-using-localStorage-directly-is-a-bad-idea/
