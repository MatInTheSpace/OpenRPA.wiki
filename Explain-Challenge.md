### Welcome to the OpenRPA Challenge, I explain the steps I made and the various functions of the blocks!

First, you have to understand well what the text asks you to do before you start the robot.
In this case the main difficulty was figuring out how to put the data fields on the excel in the right positions since each time you SUBMIT the position of the labels changes. 

Procedure:
1. I have the robot read the requested excel with --> Read Range and write in the output -->dt otherwise he reads the file but doesn't know what to get out.
2. Let's do a GetElement(NM), so we can select any element, in our case we select the start button to start the 
   challenge otherwise it doesn't work.
3. Now the somewhat tricky part begins, in order to be able to better manage the excel and to make the rows flow, 
   we need to create a -->FOREACH DataRow, so we start to create a loop, which will allow us to write in the next 
   steps the various rows in the excel.
For each row in dt (inside the foreach).
4. Now comes the final part of the challenge.
Inside the foreach we start to add a GetElement by selecting with the Selector the desired field (in my case I selected FirstName as the first label) well now that we have selected the field we need to add a --> A+B Assign, in the To I added an item.Value because it is a value used by default by OpenRPA and allows us to write a value.
In the Value we need to enter the row we want our robot to read --> row(0).ToString(),
wrote this our robot inserts the name into the selected field.
Now do the same process with all the other remaining fields and you are almost done.
PS: I found out that excel rows start at 0 like arrays.
5. Let's add a Get Element that selects the Submit button, having done that you're done with the challenge, 
   but before we conclude I'd like to give two tips:

1) When using the Get Element and we want to select a button or I don't know whatever you need, double check by doing Highlight which will show you in red what you selected because sometimes it's not accurate.

   If not, if you want to be even more sure of the element you want to select, always open the selector and if you see in the left side it says 
   Html,Head,Body now do a Sync Tree that synchronizes the page, then if you mash on body the open page gets all red, then if you mash the arrow next to 
   body there are select, you locate which one you need among those and once you locate it do right click and then mash the check-box.

   Some times even doing that doesn't work, but only because the display is in the wrong resolution and OpenRpa goes haywire.

2) only one search engine must be open or it may not work.




