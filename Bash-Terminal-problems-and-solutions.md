For the longest time, I have been scared to use the terminal (Bash before that) to run basic operations, breaking it and then fixing it. However, once you get comfortable it's not too bad. Here are some basic issues that I faced as a noob and hopefully, it will help others in my position. So here goes: 


1. if native (to MAC OS) commands like open, ls, cd are not working in your terminal, it is because the ~/.bash_profile is broken. it took me very little googling to see what was the cause of this, however, I have an additional .profile file on top of my bash profile which made the debugging a little more complicated. However, if the basic native to Mac OS commands are not working, it is possible that you have something in there which is making this file unreadable. In my case, it was as simple as missing a 'H' from $PATH and that was making my file unreadable. So check all spellings, all eols , anything syntatctical. The path can be wrong but that won't stop your native commands from working. So go basic. 

2. This is  more sepcifically a brew installation section, where we install softwares using brew (which btw is the best way to install anything in Mac) and it doesn't mostly work the way we want it to. There are mostly three types of issues I came accross: 
    
      a. we have another non brew installation of the same software (different version maybe) and because it was manually installed, there are files which `brew uninstall` wouldn't clean up. One thing that made me run around like crazy in all my new instalaltions was the dangling files(not symlinked) which were not pointing to any particular installation. In this case, we have to manually clean up the physical files from the disk and change any PATH declaration that may have been done. A good way of doing that is grepping the files by the name of the software , 

      `ps aux | grep 'name' `will give you everything in the system. 

      b. another sceanrio is when you have installed the right soiftware but missed a dependeny, in case of node and nvm (I had this situation where I had nvm from another installation and when I tried to install node it conflicted with an existing nvm installation. ) In this scenario, your only option is to strip the depending software and install all over again on a clean slate (make sure you take care of point a). It is possible that you may have an installation that has not symlinked the dependent files. 

      c. Mostly, the messiest situation according to me is to have two different versions of the same software, while this is pretty straight forward as long as you tag them differently and use the right path. It can get rather messy and confuse your system to never do what you want it to do, afterall, if things worked perfectly, how would our companies bill the insurances. Here is a rather messy example that i am using from personal life, needed to have two versions of mysql (5.6 and 5.7 because of JAVA dependency, actually this example is rather messy and brings a lot of problems, I have another post in case you need to have both these versions of mysql in your machines. For anything else, use the following approach.) 

       start with one version of mysql 

     `  brew install mysql@5.7`

       then do the old version of mysql (5.6)

     `  brew install mysql@5.6`

       lets say we want to unlink one version to be tagged as something

     `  brew unlink mysql `(note: at this point it is looking at mysql 5.6) 

     `  brew switch mysql56 5.6.43`

       this is going to make sure that when you call mysql it switches to 5.6, once we are ready to work with the other one, we simply unlink this one. 

      ` brew unlink mysql56`

       and switch to mysql 5.7 
      ` brew switch mysql 5.7.10`

       check version both times, using `mysql --version `

       Now, this may seem like a neat solution, it did not work for me. (Does not mean it won't work for you). In essence, Mysql 5.6 and Mysql 5.7 are the two versions that DO NOT like each other (this was indeed a major upgrade and should've been called 6.something) I finally had to have a docker image of 5.7 running in a container that I locally connected using a different port. However, this way of doing the same software but two different versions definitely works. 


3. there may be times when we change something and it doesn't reflect like pointing to a different JAVA version in your PATH. What most of us forget is that terminal does not get auto refreshed and we generally have to terminate the current session to reflect the newer results. So don't panic if you don't see results as expected , refresh your window and it might just work. 

4. Now my favorite, this is for developers who mostly, like me, forget that they have a  million processes running and some of them are on the same ports as we want something else. Then we get confused and turn everything off! Well, we don't need to do that. a super simple bash command can tell you exactly what you need to kill 

		`lsof -t -i:port `

	as a result of this, we get processes that might be running on these ports with their respective PIDs and once we have them all we have to do is kill these processes. 

	`kill PID `

	sometimes we are confident there is a process running on a port.  and we want to skip the checking, you could directly use the following command to kill the process directly, 

	`KILL (lsof -i:PORT)`


This is majorly the four very basic noob issues, and while I have used MAC terminal as my example. The problems and their solutions are global to all kinds of Operating Systems. 

In the end (also a linkin park song), I would like to emphasize that bash/terminal/CMD are all just ways to browse the physical locations on your computer. It might look overwhelming with the black screen and green font but at the end you're only looking for things with a keyboard rather than a mouse. 

Happy searching!  







