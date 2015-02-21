#LabDuino

##Introduction
This project is my contribution STEM driven classes, in order to help teachers and students on science learning.
It's an Arduino based project, feel free to fork or contribute to make it better, or just download, build it yourself or on your classes.

##How it Works?
It's an experiment box, where you can have several experiments categorized by field. You can download as it is with the default experiments (this gonna be constantly updated) or add new ones by programming your own.

There is 8 ports (default 2.5mm audio jack) 4 digital, 4 analog, where you can attach sensors or other things.

By default, you will find a menu categorized by field (Physics, Chemistry, Biology, Math), on each, you have experiments related to the selected subject.

Now plug all sensors needed on experiments, start it and get the results on LabDuino display.

###Example
Let's assume that you wants to teach how to calculate average speed. 
How about to use a HotWheels like track to mesure it?
This is what you need: 2 IR (Infra red) emitter, 2 IR receiver, the LabDuino and the track.
Connect the receivers to d1 and d3 ports.
Connect the emitters on d2 and d4 ports.
Place d1 receiver and d2 emitter on track start point.
Place the other pair on the finish.

Make sure that each pair is facing one to another, and if you put your mini car between them, the car must block them completely.

After that, turn on the LabDuino, choose Avr. Speed experiment, enter the distance between start - finish points, press enter and let the car go. 

Once the car reaches the finish point, you will see on the display the time it tooks and the average speed. I Strongly suggest that after running the experiment, you do the math on the board and show that matches :)

After that you may want to show the difference between average speed and instantaneous speed.

With the same setup above, run the instantaneous speed experiments, you will enter the car length instead, once the car passes on the sensor, it will calculate the speed on that point. So on the beginning it will be slower (if you place the track on a slope) and faster once it reaches the finish line.

##How can you contribute?
Simple, you can send me experiments suggestions, download the master, code and send it to me, or become a project contributor, i will review the pull requests and if it works, i will merge it with master.

### Soon this project will be available on Instructable.
