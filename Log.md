### Week 1 Term 2 
I spent the whole week thinking of ideas for my project, I had many different ideas but some of them were either too hard for my coding level and others wouldn't have met the standard, one of my classmates had the idea of making their project for their chosen sport so I decided I would think of a way I could make something useful for my sport too. I then came up with the idea to make a program that will store the data that is gotten from a workout we do at the gym so that it can be shown in a better way because the current way we were displaying the data was just a whiteboard on the wall which wasn't very effective as some of the data would be rubbed off by the younger boxers in the academy, and you would not be able to see how much you have improved or slacked. 
### Week 2 Term 2
This week was a bit hectic for me as I still didn't have a laptop I could use at home, so I decided to start drawing my GUI for the program, I was able to come up with several designs that I liked and was ready to go show my shareholder. I then showed my coach the different GUI designs and we decided to go with the most functional and easiest one to input data, this is because my coach will have to enter over 40 boxers' data and he wants to do this in the fastest manner otherwise it would be too time-consuming. 
### Week 3 Term 2
This week I got my laptop and I started setting things up at this point my GitHub account was looking very bleak because I had set up my own one and when I did work on it I thought that it was like google docs and I lost quite a bit of progress on my GitHub so I was a bit unmotivated to do work on my Github. I tried doing some research to see what it would look like if I animated my program by making the data move to show progression as visibly as possible but this was well out of my skill range. The majority of this week was spent looking for different ways I would be able to display the data that would be inputted. 

### Week 4 Term 2
I worked on my GUI for my program some more. I did all of this on pen and paper because that is the easiest way to show my coach and make immediate feedback. I then lost these papers with my GUI on them. I am going to re-create the GUI I made on draw.io. I choose this because I can then print off the GUI to take to my boxing coach. This way I don't have to redraw the whole GUI every time I make a mistake or if I want to try and make it look a little different.  
### Week 5 Term 2
I didn't get much done this week, just looked more at how I'm going to store the data and how I want the program to work. One fundamental change about the data storage that I'm going to make is that the user doesn't have to enter the averages and the totals, this will just be done with equations in my program. This is to minimize human error when entering data as the end-user will have fewer numbers to enter.   
### Week 6 Term 2
I finished making the GUI again on draw.io this is what it looks like [DRAW.IO](https://drive.google.com/file/d/1CS9sUwdQBVrkmzauo1qrYhRxiXbRpM9r/view?usp=sharing)
### Week 7 Term 2 
I  met with my stakeholder and got feedback about my GUI, I then made another draft for the GUI with the feedback that I got. I also continued to Try and make bar charts with java, it's started to make a bit more sense to me, and am starting to get to grips with how the basic principles work however I do not fully understand it. I have encountered a big problem with my method of showing data using the graph. Because all the numerical values of the numbers are so different some numbers would look unproportional to each other. 
### Week 8 Term 2
I am going to start making my program using NetBeans. My first step will be to actually make the GUI in the program and then creating the different classes that I will be needing. At the moment I need to have a member class, and data storing class that will store the data that is entered. 
### Week 10 Term 2
I have gotten the card layout to fully work how I want it to work. I have decided that I am not going to do a graph but just do a table. I am now planning on making the numbers on the table have colors instead, so if there's a decrease in the number then the number is going to be red, and if there is a increase in the number then the number will be green. This will allow me to track the progress easily in a visual manner.  
![image](https://user-images.githubusercontent.com/105576788/184247707-1855a2e9-b9bc-4691-b334-daa6fa8433c7.png)

### Week 1 Term 3 
There have been numerous problems with the GUI, because Netbeans autogenerates the GUI code I can't change the window size easily. This was quite a big problem for me as I had to constantly redo pages. I found out the reason why the window size was changing was that the gaps in Netbeans were set to 
fixed instead of resizable. 
![image](https://user-images.githubusercontent.com/105576788/184247367-03c19fac-5f41-4dc5-aef1-b3201fbd5177.png)

### Week 2 Term 3 
I worked on making the program add a new member to the combo box every time a member is added. I didn't get a lot of progress done with this as it's very confusing to me. 
![image](https://user-images.githubusercontent.com/105576788/184247187-39fdea5c-55ce-4d34-9281-4e933f2744a6.png)

### Week 3 Term 3 
This week I worked on storing the data that is entered in the program but I'm still unsure on how to make a new csv file to store the data in when you create a new member. I wont be able to store any of the entered data before I figure this out because at the moment I cant store data but the data goes away once the program is closed which makes the program useless as you'd have to re enter the data every time after starting the program. This would be very time consuming and is not ideal. 

### Week 4 Term 3 
I'm still stuck on how I'm going to store the data in the program, I've tried using an array list and a builder to store the data. If I was doing this program in python I would be able to make the program create a new variable each time a member is added, I would then be able to store data inside of the variable that I just created. It would also be a lot easier to make the stored data show up in the program. 

### Week 5 Term 3 
I worked on the Combobox again, I tried switching the variable around but I don't know how to convert the ArrayList into a string format to make it printable in the Combobox. This is what my attempt looked like:
![image](https://user-images.githubusercontent.com/105576788/186770081-9de2831e-d5b3-48ef-ac48-257de987c4b3.png)
### Week 6 Term 3 
I had a in depth meeting with my mentor Trevor about how the data is going to be stored. I hen decided that I'm going to store the data in a ArrayList of Arrays format. This allows me to have Arrays inside of my array list. This makes it so that my data is more secure to store and it also allows me to allocate my data easier. This is what the array list will be storing:
![image](https://user-images.githubusercontent.com/105576788/187300430-d3167cd9-d0f7-43bc-9b12-402236cb0fb9.png)
There might be some slight alterations to the variables that are being stored and the positioning of the data but the concept stays the same. Each member will get their own line in the text file. The first few variables that are going to be stored will be the member's unique data such as their name, weight, and a number of bouts. 
### Week 7 Term 3 
I have been struggling with coding the code to be able to read the data from the text file, my try-and-catch codes aren't properly working. This is what my code looks like:
![image](https://user-images.githubusercontent.com/105576788/189554453-24032ed2-b7a5-4ecb-a7d6-36f7f424fd59.png)
### Week 8 Term 3 
I had lots of meetings with Trevor about how the data would be processed and this helped improved my understanding of how to code the program. 
### Week 9 Term 3 
I managed to get the program to read the file and into the program. I also made it so that the program can process the information in the text file. I also got the program to be able to add names to the Combobox where you select the member. 
![image](https://user-images.githubusercontent.com/105576788/190936397-270b6269-1899-494b-b206-ed637a8d97e3.png)
![image](https://user-images.githubusercontent.com/105576788/190936461-3f6ecc8c-b5ed-408e-9a88-d3ef044c130d.png)

Due to it being so late into the program and me needing to complete it within a time frame I have decided to remove some features that would take way too much time so I wouldn't be able to complete the program and have a working program in the time required. The features I have removed are: adding a new member in the GUI, however, this can still be done by adding the member in the text file. The second feature I removed is the ability to edit the member data in the GUI, this will also have to be done in the text file. Another feature that I removed is the view overall data this could be something I add to the program in the future however I don't have the time right now to mess with the variables and try and change them. I have had a quick meeting with my stakeholder and they are fine with the changes that I have made.  

### Week 10 Term 3    
 