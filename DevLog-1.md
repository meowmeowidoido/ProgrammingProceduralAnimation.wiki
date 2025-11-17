This is the first Devlog for my procedural animation milestones

For this milestone my plans were to have set up a simple walking animation, where the character will walk and detect different terrain causing their feet to bend and change depending on the terrain and the character head moving depending on where the camera is, tilting slightly whenever the player moves the mouse and the camera.

<img width="727" height="225" alt="Screenshot 2025-11-17 083902" src="https://github.com/user-attachments/assets/15f4ad15-53f8-47d3-b3fb-edd657227f72" />

Here I used Mathf.Sin and Mathf.Max to make the walking animations for the legs for the height and forward positions of the feet, these are float variables. in the forward I would then multiply the phase with Mathf.pi * 2.

And apply it to the base position.

I would also check for terrain as well using raycasts to check whether the characters feet are touching the terrain or ground or not to allow it do bend and tilt depending on the terrain.
<img width="582" height="165" alt="image" src="https://github.com/user-attachments/assets/9476b064-aa11-4c9b-a35e-ffcd3e7db5df" />

The final WIP result:

![Untitled video - Made with Clipchamp (29)](https://github.com/user-attachments/assets/4bc931bb-05fb-48ce-9e49-28b9e3228c0c)

![Untitled video - Made with Clipchamp (27)](https://github.com/user-attachments/assets/2a3437f1-8bdd-4ccf-a272-552387cf8921)

