# Multiplayer

This game is entirely multiplayer and currently uses Unity's **Netcode for GameObjects v1.7.1**. 
There are several steps that need to be taken in order to have an object to be interactable in multiplayer.

Here is the link to the main documentation page for [NetCode](https://docs-multiplayer.unity3d.com/netcode/current/installation/index.html).

## Scripts
Netcode provides us with a few scripts that we can use to synchronize the object's data in both instances (client-side & host-side) of the scene. These two scripts are:

* NetworkObject
 
* NetworkTransform

All interactable objects need to have the NetworkObject script in order to work. The NetworkTransform script makes sure that the object's transform (the position, rotation and scale of the object), gets synchronized in both instances. 

### Important
When adding objects to a hierarchy, it is important to note that when you add an interactive object as a child to another GameObject in the scene hierarchy, you will have to add the NetworkObject script to the parent of that interactive object, all the way to the root object. If you fail to do this, you will get an error in the console (we got this way too many times at the start).

## NetworkVariables
To sync other variables like booleans or floats that do not represent the object's transform, it's best to use NetworkVariables, which are set with the method ServerRpc and are retrieved with the method ClientRpc. These two methods are also provided by Netcode.

Code from Lab Rats/Assets/Lab/Materials/General/Liquid/Wobble.cs
<pre>
    //NetworkVariables
    NetworkVariable<Color> thisColor = new NetworkVariable<Color>();
    NetworkVariable<float> fillHeight = new NetworkVariable<float>();
    NetworkVariable<float> intensity = new NetworkVariable<float>();

    //When spawning the object in the scene, set these networkvariables in this method
    public override void OnNetworkSpawn()
    {
        base.OnNetworkSpawn();

        if (IsHost)
        {
            CalculateValuesServerRpc();
            SetValue();
        }
        else
        {
            Debug.Log("SetMaterial");
            SetValue();
        }
    }

    private void SetValue()
    {
        Debug.Log("SetValue");
        rend.material.SetFloat("_EmissionIntemsity", intensity.Value);
        rend.material.SetFloat("_Fill", fillHeight.Value);
        rend.material.SetColor("_EmissonColor", thisColor.Value);  // Fix the typo here
        rend.material.SetColor("_LiquidColor", thisColor.Value);
        rend.material.SetColor("_SurfaceColor", thisColor.Value);
    }

    [ServerRpc]
    private void CalculateValuesServerRpc()
    {
        float randomHue = Random.Range(0f, 1f);
         intensity.Value = Random.Range(3, 9);
         fillHeight.Value = Random.Range(0.485f, 0.52f);
        // Set saturation and value to their maximum for full color strength
        thisColor.Value = Color.HSVToRGB(randomHue, 1f, 1f);
    }
</pre>

**ServerRpc** is a method that the client can invoke. It will run code on the server side of the network. Useful when you have some methods that require the server's permission.

**ClientRpc** is a method that the server can invoke. It will run code on the client side of the network. 

### Important
When using any methods like ServerRpc or ClientRpc, any methods that uses the ServerRpc must have the ServerRpc or ClientRpc Suffix in the method name, and [ServerRpc] or [ClientRpc] methods on top of the method. The class that holds these functions must also inherit from the NetworkBehaviour class instead of the MonoBehaviour.

Example (SynchKnob.cs):

```
    [ServerRpc(RequireOwnership = false)]
    public void ChangeValueServerRpc(float value, ServerRpcParams serverRpcParams = default)
    {
        if (knob == null) return;
        var clientId = serverRpcParams.Receive.SenderClientId;
        if (NetworkManager.ConnectedClients.ContainsKey(clientId))
        {
            ChangeValueClientRpc(value, clientId);
        }
    }

    [ClientRpc]
    private void ChangeValueClientRpc(float value, ulong clientId)
    {
        knob.value = value;
    }
```


Normally, grabbing objects are only permissible for the server side of the network, which is often the player that hosts. Clients are unable to change the variables or even interact. In order to pass over this permission, you will have to add this [script](https://github.com/pirate-games/LabRats/blob/f-water-color/Lab%20Rats/Assets/BackUpSphere/Sphere.cs) to the object in question.


If you need more information, it's best to check out this [page](https://docs-multiplayer.unity3d.com/netcode/current/about/) with Netcode's documentation. 


# Sources

https://docs-multiplayer.unity3d.com/netcode/current/advanced-topics/message-system/serverrpc/

https://docs-multiplayer.unity3d.com/netcode/current/advanced-topics/message-system/clientrpc/

https://docs-multiplayer.unity3d.com/netcode/current/basics/networkvariable/