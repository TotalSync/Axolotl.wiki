# Dev Notes & Code Explanation

## __Table of Contents:__
1. [Introduction](#Introduction)
2. [Items](#Items)
3. [Interactables](#Interactables)


## Introduction

Hello, this document is aimed at listing out all of the code I wrote to help newcommers understand what they are looking at. First and foremost, I feel it is important to note that I am an Electrical Engineer by trade. I have no official learning in programming. if I am doing something that goes against convention, I am sorry, I do not know better. Do not take my advice as law, but more in the vein of suggestion. 

I am using thunderkit to help develop this mod. If you do not know what thunderkit is, I highly suggest using it, as Twinner has put a massive amount of work into this tool, and argueably more helping people understand it. Thunderkit can be found [here](https://github.com/PassivePicasso/ThunderKit). Additionally the RoR2 modding community wiki is a fantastic, (if not scattered), resource for many things modding ([link](https://github.com/risk-of-thunder/R2Wiki/wiki)).

For overall tools, I highly suggest [downloading dnSpy](https://github.com/risk-of-thunder/R2Wiki/wiki/Code-Analysis-with-dnSpy), or an equivalent. This is an extremely powerful tool that lets you unpack and view the code of a dll. You can even use this on your own mod once it is compiled. This can be helpful to view the code you wrote in IL which is what your error message stack traces will be returned in.

(include error message image)

Now the last tool I suggest downloading is a Unity Runtime Viewer. I have packed the zip into this github for later use for myself, but also for others :). It is the zipped file in the lib folder `Assets\_Axolotl\libs\multimod.zip`. When you open it, it should be quite self-explanatory. You would install this mod like a normal RoR2 mod. (Taking the entire multimod folder and placing it in your BepInEx plugins folder).

Enough with the initial BS of personal recommendations. Lets get started with the explanations. Last thing, this explanation expects you to have a basic understanding of how to use TK, although with enough tinkering you can bypass this statement.