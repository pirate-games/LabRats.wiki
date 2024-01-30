There are several systems in the game.

# Element System

The periodic table is vast, containing around 118 elements. These individual elements are incorporated into the project by reading data from a JSON file and passing it on as values to a scriptable object. This scriptable object can then be placed on an object that has the "Element Model" script attached. The object will subsequently adopt the element that was assigned to the scriptable object slot. To create a new object with an element not currently present in the scene, you can add an element prefab and switch the scriptable object in the "Element Model" script, and you are good to go. If you wish to add a new element with new values, you need to edit the JSON file from which the values are being read.

# TriggerDetector

The trigger detector script is a generic script used for detecting objects with a specific component, it sends events in the onTriggerEnter, ontriggerStay and onTriggerExit functions when the correct type is detected. To add new types of detectors create a new script that inherits from TriggerDetectorT and set the correct type. For example:
![image](https://github.com/pirate-games/LabRats/assets/71704175/83825ea0-7cb4-4fa8-b724-b2b175ec922b)

NOTE: The new scripts cannot be put into a single file with other TriggerDetectorT<T> classes
because of how Unity handles the setting of generic types in the inspector
Unity will only show the first generic type in the inspector

# AudioSystem



