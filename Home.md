Notes on the current state:

* We CAN'T launch the Sphero's discovery mode and the connect to the muse directly. We need to first discover the Spheros and connect to them, and only then connect to the headband. Otherwise the bluetooth adapter goes bananas. 

* We can probably connect to two different spheros lanunching the discovery mode after we have connected to one sphero, but we need to test this. 

* Muse has launched a new version of the sdk but we MUST stick to the previous version as we are using experimental features that got eliminated. It might also be a bad idea updating the muse firmware, so avoid opening the official muse app. 

TODO:

* Panic Button:
  A big red button that stops the spheros in case they go nuts. (DONE?)

* Smooth how the sphero moves around:
  Calibrate and smooth how the sphero moves when connected to the Muse.

* Sphero calibration:
  Currently the sphero shows its tail for two seconds once it's connected, we need to be able to calibrate it properly. 

* We need to get the Sphero battery level. (RAMÓN)

* Colour mapping
  Utility class to map the concentration level (a value from 0. to 1.) to a colour. See the  [rainbow colour map](http://rin.io/wp-content/uploads/2013/04/rainbow1.png), although it has many criticisms, so we could implement something else, [see this](https://eagereyes.org/basics/rainbow-color-map). I discovered this  [navigable class ](https://docs.oracle.com/javase/7/docs/api/java/util/NavigableMap.html) that might be handy for this. 

* Keep score by adding up the concentration values during the game. 

* Have a instant feedback score as well as the overall game.

* Concentration level:
  Make a two phase concentration detection, first based on the alpha power for a short time and then mix this with the concentration reading from the headband.


* Test one handheld with two spheros and two muses!
