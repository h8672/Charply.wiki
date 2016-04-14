#Documentation

##Installing

Can be installed on Windows 7 or newer.
Requires keyboard and mouse.

##Information about program

###Program properties

- Great client form

##Screen captures

![class tree](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/Classit.JPG)
![first screen](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/Mainwindow.JPG)
![client](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/client.JPG)
![mainscreen](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/mainscreen.JPG)
![Options](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/options.JPG)
![about](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/about.JPG)
![loadgame](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/loadgame.JPG)
![new game](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/newgame.JPG)
![loading screen and team player settings](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/newgame%20and%20loadingscreen.JPG)
![gamewindow](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/gamewindow.JPG)
![zoomed gamewindow](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/zoomedgaewindow.JPG)
![game menu](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/gamewindow%20and%20gamemenu.JPG)
![game save](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/gamesave.JPG)
![gameload](https://github.com/h8672/Charply/blob/master/Mockup/screencaptures/gameload.JPG)


##Used outside technologies

Used a function from msdn forums where I find a name inside parent, which is probadly quite heavy. It worked really well still. [Here forum link.](https://social.msdn.microsoft.com/Forums/vstudio/en-US/377ea356-3c20-4429-9536-da4ce930e48f/how-to-access-a-grids-child-element-by-name-programatically?forum=wpf)

##Known glitches and bugs

- Border area in bottom and right side somehow go over side and wrappanel show objects based on how many items there was in. the larger view(zoom) the more they show near bottom left and top right edges.

##Used time for each author

###Made alone so about:

- Github start raports 5 hours
- Mockup 3 hours
- Solution windows 20 hours
- Solution Classes 20 hours
- Solution Game window 16 hours
- UML classes, 5 hours
  - not really well but helped a bit picture what I wanted.

Over all 69 hours

##Analyze

###What did I learn?

- C# a bit harder to learn than C or C++, It got a lot ready functions that are awesome and easy to use.
- Classes inside classes as attributes dont work so well when tried to use in window.
- WPF is really easy to use and windows can be made inside classes.
- Cannot really interrupt window initialize if I choose to not continue in a window where I ask for more information, because window doesn't return other values than only true or only false on function related to it.
- You can open window and use ShowDialog() function at the sametime so program waits until that window is closed. It's great for asking for more information and using it to set more information to Business logic classes like I used Settings.

###What would I do other way next time?

- I would start next game program the same way, but when I start new game, I would start loading screen from game class (which I dropped out after I found it troublesome and time was clicking) and use loading screen as visible indicator window until it's init is finished.
- I also would use most fuctions inside game class and open the game window then when they are ready (probadly the same thing as before but I'm quite sleepy now...).
- Do not use wrappanel to make strategy game. I used grid to add multiple objects inside one cube, which was nice, but then looking for those hidden objects I had to use a function I found internet.

###Am I going to continue this project?

Hell no! ;D It needs total rework to OpenGL so I can play it in linux. When I have time.

##Self-evaluation

I think I deserve 2 out of 5.
I used WPF alot in various ways, way too much. I dont have any database xml or mysql uses or even save game functions which would be really easy to add...

#Thanks

##For reading this

##It's 0:22 so Good night

##And good bye Charply!

##You won't be missed!