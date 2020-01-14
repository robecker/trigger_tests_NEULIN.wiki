First of all, there is a breadboard that was created using similar circuitry presented in this paper: https://www.frontiersin.org/articles/10.3389/fnsys.2013.00024/full

![](https://www.frontiersin.org/files/Articles/46953/fnsys-07-00024-HTML/image_m/fnsys-07-00024-g004.jpg)

The device is operated by a battery and needs connection all the wires on the breadboard. The outer lines are the power rails.

![](https://cdn.sparkfun.com/assets/3/d/f/a/9/518c0b34ce395fea62000002.jpg)

Once everything is connected, the two external cables (X and Y color) need to go to the amplifier, they will transmit the information about the light-induced voltage changes. For this we use the input of the bipolar channels (the bottom row ) of the QuickAmp 40 in our current EEG lab. We have 4 bipolar, passive inputs, one active input/output (dont use this one!). In these connections, the lower two are the ones we are using.

These channels will show up as channels 34-37 (needs confirmation) in the BrainVision recorder software that you need to use to record the streams. You may have to connect some more 'EEG' channels to have the EEG operating (also needs confirmation).

[[https://github.com/robecker/trigger_tests_NEULIN/blob/master/Pictures/bipolar.PNG|alt=bipolar]]


Once you connected the device to the EEG, and you start recording data with the BrainVision Recorder software you should see the activity in the corresponding channels ramp up or go down depending on the light situation the optical diode detects. You might have to darken the booth, change your visual stimulus etc to get satisfactory results.
