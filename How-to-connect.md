# Basic connection:

Four wires are required for communication (3x data(ENABLE,DATA,CLOCK) + ground).

In case you are going to use navigation mode then you can use whichever three pins of your Arduino board (currently no HW interrupts are used, so no limitation here)

In case you are planning to use only radio mode (upper 2 lines of cluster screen) then enable pin should have HW interrupt capability, as it is used to time sending data to the cluster. For enable signal, pin without HW interrupt can be used but then outputting data must be timed by SW (function sendRadioData() must be called each second) and SignleENA mode must by used (fourth parameter of initialization must set to 1)

