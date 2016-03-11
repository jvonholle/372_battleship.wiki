#James R Von Holle
---
[Github profile](https://github.com/jvonholle)  
##Project Diary by date:  
####2/5/2016  
Met Scott, seems like nice guy. Looking forward to working on this project.  
####2/8/2016  
No progress yet. Decided on using SDL as a basic framework.  
####2/10/2106  
Have a math test on Friday so I asked Scott to do the presentation on Friday. He said it was no bother and agreed.  
####2/12/2016  
Skipped class  
####2/15/2016  
Talked to Scott again, sounded like presentation went well on Friday.  
####2/17/2016  
Worked on super simple tests in class, didn’t get anything really done. Probably going to throw it away, depends.   
####2/19/2016  
Gave presentation, felt like a tool but got it done. Talked to Scott after class about project scope and other things, sounds like we’re mostly on the same page.  
####2/22/2016  
Didn’t get anything done over the weekend, blew up my computer and had to fix it. Going to start on a more comprehensive testing suite/ the actual code tonight.  
####2/24/2016  
Got a working testing suite, nothing passes but that’s ok. Showed Dr. Chappell in class and he said I might have written too many tests to start with. Makes sense, it does test every aspect of the board and ship but at least now we’ve got a target to work towards.  
####2/26/2016  
Gave presentation, most tests pass but couldn’t show it due to technical difficulties on both our parts. Showed the git repo though, so I guess that’s a thing. Scott’s problems with git seem to be working themselves out.  
####2/29/2016  
Met with Scott over the weekend, he agreed to start on the single player functionality. I stilll need to implement an actual game loop and print tests, at that point it’ll be more or less done and we can start messing with sdl.  
####3/2/2016  
No real progress on game, its almost done though, working on other things. Going to work on touching up twoplayer tonight.  
####3/4/2016  
Finished twoplayer more or less, meeting with scott called off, both of us were feeling pretty unwell. Going to fix overlapping ships this weekend.  
####3/7/2016  
Fixed overlapping ships over the weekend and touched up twoplayer, sounds like Scott has worked out most of single player. Decided that we probably won’t get SDL stuff done.  
####3/9/2016  
Scott has singleplayer just about wrapped up, only a bug or two left, probably errors in my functions that didn't get tested for well 
enough.  
####3/11/2016  
Project is due today. I feel good about the work we've done. Helped me realize that testing is a reaaaaaaally good idea, and that I need to 
comment more. The problems Scott was having getting single player to work were totally problems with my code, turns out place would 
still set ships down sometimes if it failed, causing a loop because they would never pass again because it'd always fail because of the
check if it was placed.