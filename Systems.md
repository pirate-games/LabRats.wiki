There are several systems in the game.

# Element System

The periodic table is huge, with around 118 elements. These individual elements are generated into the project by reading data from a json file and passing it on as values in a scriptable object. (Correct me if im wrong Caleigh) 

# TriggerDetector

The trigger detector script is a generic script used for detecting objects with a specific component, it sends events in the onTriggerEnter, ontriggerStay and onTriggerExit functions when the correct type is detected. To add new types of detectors create a new script that inherits from TriggerDetectorT and set the correct type. For example:
![image](https://github.com/pirate-games/LabRats/assets/71704175/83825ea0-7cb4-4fa8-b724-b2b175ec922b)

NOTE: The new scripts cannot be put into a single file with other TriggerDetectorT<T> classes
because of how Unity handles the setting of generic types in the inspector
Unity will only show the first generic type in the inspector

# AudioSystem



