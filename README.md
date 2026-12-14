# Laptops-Extra-Labor-TME441
The goal of this experiment is to test all the laptops battery capacity from the laptop cart used in TME441. We noticed that the laptops greatly differentiate in the time it takes for the battery to drain. So, to reduce the inconvenience of using these laptops for future students, we designed an experiment to help quantify this observation. In this experiment we will run a battery drain test on each laptop and time how long it takes before powering off.

## Methods
In order to get the most accurate results we need to set some Identical test parameters:
- Environmental conditions (temperature, cooling conditions)
- Initial Charge state 
- Power settings (power saver, balanced, performance)
- Brightness
- Programs running
- Testing program
  
This will ensures each laptop undergoes the same exact test. The testing program used for this test is called "silver bench" (https://silver.urih.com/), a website that loads your cpu usage to 100% by rendering high quality images. 

## Procedure
- Take each laptop out of the rack with its charger and logging in while keeping it plugged in
- Change the sleep settings on each laptop so the screens do not turn off while the testing is underway. At this time also ensure that the battery settings and brightness are the same (100% and Balanced)
- Navigate to the web based testing site we intend to use.
- Once we have all the laptops ready we will go from laptop to laptop starting the stress test and unplugging the laptop at the same time. 
- Now we start the timer and wait for the laptops to drain, observing when each laptop dies and recording the time

# Results
| Laptop | CPU % | Time | Frame |
| --- | --- | --- | --- |
| 1 | 42 | 24:30 | 6 |
| 2 | 40 | 32:30 | 8 |
| 3 | 60 | 27:45 | 7 |
| 4 | 45 | 26:00 | 5 |
| 5 | 50 | 26:00 | 6 |
| 6 | 33 | 22:30 | 6 |
| 7 | 3 | 28:30 | 8 |
| 10 | 55 | 26:30 | 6 |

Laptop 9 was excluded due to the battery being broken. We discovered that laptop 9 only charges to 26 percent then stops charging. Laptop 8 was excluded due it being checked out by a student. In addition to time, we kept track of the frames rendered on by the laptop as well as their idle cpu usage. After graphing we found that there was no distinct correlation between time and idle cpu usage nor frames and idle cpu usage. But what seems like an obvious result, more time resulted in more frames being completed.

### Frames vs. Time

![Frames vs Time](Framevstime.jpg)

Laptops 2 and 7 were the best performing for time and frames and laptop 6 was noticabley the worst performing. The fact that laptop 6 had only 33 percent idle cpu usage and laptop 7 had 2 had 40 percent shows that the idle cpu usage doesn't really mean much. So, for future students we'd tell them to use 2, 7 and 3, avoid 6 and the rest fall in between the good and bad.

## Conlcusion







