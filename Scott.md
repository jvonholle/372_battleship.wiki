### stcorcoran2_8_16
We ran through a quick list of user stories.
Wrote up 3 of them, assigned an arbitrary unitless number assosiated with difficulty.

### stcorcoran2_9_16
I thought about different options for how we can make a simple AI.
Going with a random number generater till a hit is confirmed, from there you can 
go through a simple algorithem for solving where to fire next.

### stcorcoran2_10_16
After listening to other user stories I really wonder if having more of a paragraph 
sized story wouldnt give you a better feeling of the task.

### stcorcoran2_11_16
With the project being done by so many groups there is certainly a bunch overlap with ideas. 
There have been two groups alone after hearing our pin idea for player swapping security 
who said they wanted to implement that feature. (telling us that they liked our idea and are using it)

### stcorcoran2_12_16
I think the daily diaries are strange, it is keeping me considering the project more but it is strange.
I dont know the level of formality that should exist in here.

### stcorcoran2_13_16
Thinking about users placeing down boats. Lock the boat to their cursor where it faces downward or to the right.
This leaves the mouse always at the head of ship.

### stcorcoran2_14_16
We shouldnt allow the turning of boats without picking the ship up off the board again.
That way we can just check once at placement for legality.

### stcorcoran2_15_16
Considering maybe hasing the save state of the board so that otherrs can look at the save state to look at player positions

### stcorcoran2_16_16
Considered things about our game.
A way to simplify the ship laying process is to just always drop them in order.

### stcorcoran2_17_16
Did pair programming with partner, it was surprisingly stressfull.
I have pair programmed before with friends, but doing it as mandatory is tougher.

### stcorcoran2_18_16
Considering using the catch testing framework.
Jesse told me it was not to bad to figure out.
I also felt a little lost in how to write up my own tests.

### stcorcoran2_19_16
Set up a rough print function for ASCII testing. 
Need to look some stuff up and create a state for each location on the board.

### stcorcoran2_20_16
Reviewed are document on "requirements" it seems pretty solid but I am sure we are missing really basic stuff.
Like it actually makes you play battle ship by the rules.

### stcorcoran2_21_16
Jimmy said he would be working on the project for the weekend spliting his own branch.
I did some work on the design document but I should hit it harder and really expand on things with it.

### stcorcoran2_22_16
Did some work on the written documents. Especially the design document. 
Considering what we have left to do I feel like I will be regularly changing the stuff on it.
Because so much left on the project is still open to modification. 

### stcorcoran2_24_16
Another day of pair progroming. We have tests, and we are failing them.
Goal:: start getting some the functionality to pass them.

### stcorcoran2_25_16
The single player is started, as in some space has been set aside for it

### stcorcoran2_26_16
showed our progress today. Resolved git issues pushing right again on my branch

### stcorcoran2_27_16
Jimmy has made good progress on our program, he is working through the two player

### stcorcoran2_28_16
Single player has the guts of the two player now.
Using the placement structure

### stcorcoran2_29_16
Cleaned up so now it looks more made for single player especially from user view

### stcorcoran3_1_16
Started implementing what the bot needs to do.
Outlined ships he owns and blank function call

### stcorcoran3_2_16
Using <random> it is not seeding things properly
so it is trying to drop all the boats in the same place

### stcorcoran3_3_16
I think I may switch to an older random number generator like <rand>
I am more familiar with it so it may help

### stcorcoran3_4_16
It is generating the random numbers I need to make the facing work differently.
It isnt really needed to be so complictated

### stcorcoran3_5_16
I have it broken up and print out my placements for debugging.
It may be failing to print because I am not seeing any change of state on board

### stcorcoran3_6_16
Talking qwith Jimmy I realized I was passing it two 0-99 values when I should have handed over 0-9
This should hopefully help
Also see I need to pass them as char 

### stcorcoran3_7_16
I got the random placing ships correctly for the bot! I was passing things poorly to placement function

### stcorcoran3_8_16
Got the start of random firing working correctly

### stcorcoran3_9_16
Added additional state for firing to make it have a better chance at winning

### stcorcoran3_10_16
Added another state yet to have a more human like attack system.

###stcorcoran3_11_16
Worked with James to clean it up and make our code look more unified

###stcorcoran3_12_16
It is presentation day, time to show off our stuff
