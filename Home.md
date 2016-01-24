## Tones

Generates tones for musical intervals, for aural music theory training.
It will be a Windows Universal App, so will run on PC and Phone.

Right now (January 2016), it is pretty modest:

**Basic execution**<p\>
This outputs 2 octaves from C3 (about 131 Hz) to B4 inclusive, with each note using a simple tone, lasting for 1 second.
How to execute:<p\>
    <code>cd (checkout folder)<p\>
   dnx -p .\Model\project.json run</code><p/>
![](https://dennisaa.files.wordpress.com/2016/01/tones03.jpg)

**Tests**<p\>
The test framework is XUnit, as this works in DNX off the bat, and MSUnit does not. Right now the tests are limited to checking that the randomizing of interval ranges is working. As you cannot deterministically test random or pseudo-random things (well, let's just **_say_** that for now), I execute each of the tests a constant number of times, and if any 1 iteration fails, then the test fails.


By default, on success, XUnit from the command line is pretty quiet about what was included, so I have made use of the 4.5 capability in CallerMemberName to expose the name of the caller:

![](https://dennisaa.files.wordpress.com/2016/01/tones04.jpg)

<h2 id="RunningTests">Running the tests</h2><p/>
<code>cd (checkout folder)<p\>
dnx -p .\Model.Tests\project.json test</code><p/>

![](https://dennisaa.files.wordpress.com/2016/01/tones05.jpg)
