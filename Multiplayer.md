# Multiplayer

This game is entirely multiplayer and currently uses Unity's **Netcode for GameObjects v1.7.1**. 
There are several steps that need to be taken in order to have an object to be interactable in multiplayer.

## Scripts
Netcode provides us with a few scripts that we can use to synchronize the object's data in both instances of the scene. These two scripts are:

* NetworkObject
 
* NetworkTransform

All interactable objects need to have the NetworkObject script in order to work. The NetworkTransform script makes sure that the object's transform, what contains the position, rotation and scale of the object, gets synchronized in both instances. 

### Important

When adding objects to a hierarchy, it is important to note that when you add an interactive object as a child to another GameObject in the scene hierarchy, you will have to add the NetworkObject script the the parent of that interactive object, all the way to the root object. 

## NetworkVariables

To sync other variables like booleans or floats that do not represent the object's transform, it's best to use NetworkVariables, which are set with the method ServerRpc and are retrieved with the method ClientRpc. These two methods are also provided by Netcode.

[example] > Look at Wobble.cs and insert the code here

**ServerRpc** is a method that the client can invoke. It will run code on the server side of the network. Useful when you have some methods that require the server's permission.

**ClientRpc** is a method that the server can invoke. It will run code on the client side of the network. 


Normally, grabbing objects are only permissible for the server side of the network, which is often the player that hosts. Clients are unable to change the variables or even interact. In order to pass over this permission, you may use this script

>What used to be MultiPlayerGrab.cs

If you need more information, it's best to check out this [page](https://docs-multiplayer.unity3d.com/netcode/current/about/) with Netcode's documentation. 


# Sources

https://docs-multiplayer.unity3d.com/netcode/current/advanced-topics/message-system/serverrpc/

https://docs-multiplayer.unity3d.com/netcode/current/advanced-topics/message-system/clientrpc/

https://docs-multiplayer.unity3d.com/netcode/current/basics/networkvariable/