# Closed-Loop Control

Closed-loop control is the process of using sensors to make decisions about how to set the output of a system.  Normally, I would implement this tutorial on some sort of hardware system, but I think that a pure-software tutorial is a good way for y'all to get to experiment without having to worry about breaking things.  Anyways, with no robot in sight, let's do some imagining.  These concepts apply to all sorts of things (in the scope of robotics, mostly motors), but I think the easiest way to start off is to think about ovens.  Imagine you are trying to hold a specific temperature in an oven, just by setting the strength of the heater.  This is impossible, since depending on the temperature of the room, or how much heat is leaking, you can't just set a specific power output and expect the oven to reach a certain temperature.  The oven needs a thermometer inside to tell it how hot the oven actually is, so that it can adjust appropriately.  This lesson will get into the math and software that controls that, using an 

## Building a Model
The first task in this is to build a model of an oven.  Models are often useful to test code on without a physical test unit, which is used often in industry to a) test software when a physical system is single use, prohibitively expensive, dangerous, etc. and b) build and test software while the physical system is being built.  In this situation, building an oven, both cases apply.  You don't currently have hardware, and don't want to test on live hardware, because burning down a house is a real pain.  So, the first thing is to model an oven in code.  Here are some guidelines for modeling a system:

 - The model should run in an infinite loop.
 - Every loop (usually called a tick), regardless of how long the code actually takes to run, should be considered the same amount of time in the model, for example, one loop of the oven model is equal to 1ms.

The requirements for the oven in particular:
 - The ambient temperature (temperature around the oven) will be modeled as 303 degrees kelvin.
 - The oven follow Newton's laws of heating and cooling (the change in temperature is proportional to the internal temperature minus the ambient temperature), or deltaT = coeff*(ambientT - internalT).  For the temperature coefficient, use 0.003 seconds^-1.
 - Assume that the oven's internal heater puts out 3000W when on, and 0W when off.
 - Every tick, your oven model should output the time since simulation start, the current temperature, and whether the heating element is on or off.

Once you have written your oven model, write some test code that turns the element on for 100 seconds, then off for 100 seconds.  Submit results to Mentor Alex for review.  This project is designed to be difficult, and to have loose requirements.  Spend some time on this, and remember to use all resources at your disposal, including the internet, and your mentors.