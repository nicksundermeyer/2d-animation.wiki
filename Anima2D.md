[Anima2D plugin for Unity](https://assetstore.unity.com/packages/essentials/unity-anima2d-79840)  
[PDF of user guide](https://forum.unity.com/attachments/anima2d-documentationanduserguide-pdf.259374/)

Free plugin for Unity

See `/Unity/Test` for an example project demoing how it works, the scene at `Assets/Examples/Scenes/TRex.unity` is a good demo of the possibilities with the system

Features/Benefits:
* Works in Unity
* Allows for using bitmap images instead of vectors
* Bone-based: place bones (invisible objects in Unity scene) on sprite, moving the bones causes them to move the nearby pixels of the sprite
* Dynamically morphs/stretches pixels based off position of bones and a morph "mesh" that can either be automatically or manually created for an image and determines how the sprite will be stretched
* Can easily change position of the bones through code as they are just object in the scene. Could blend between states by simply combining the position of the bones in two states

Drawbacks:
* Does not have as fine control over specific points like with a vector image
* I am not aware of exactly how blending would work, we would maybe need to do it through either our own implementation in code or maybe with Unity's animation blend trees if that would work
* Mostly used for character/body animation, haven't found examples of it being used for facial animation