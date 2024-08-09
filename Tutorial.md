
When I started learning Godot, I started with Godot 3. When Godot 4 came out, a lot of things changed — especially GDScript. To this day, I still type `deg2rad` instead of `deg\_to\_rad`, and nothing annoys me more than getting that error `"Function "deg2rad()" not found in base self. Did you mean to use "deg\_to\_rad()"?"`

You’d think I know better by now, but it’s a habit I can’t break. That’s why I decided to play around with a plugin for Godot to help upgrade your GDScript code from Godot 3 to Godot 4. This plugin automates the process of updating deprecated methods, properties, and syntax, ensuring your projects are compatible with the latest version of Godot.

All you have to do is download the plugin, add the folder to your project (your project/addons/upgrader/…), activate it, and paste in the code that you want to convert. Easy enough, right? 😅

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/1024/1*mXPooJbM-trGbVaONnI76A.png)

Okay, you might not be convinced that this works, so let’s put it to the test by converting one of the very first games I made in Godot 3 to Godot 4 — using only the plugin.

All you have to do is install the plugin, activate it, and paste in the code that you want to convert. Easy enough, right? Okay, you might not be convinced that this works, so let’s put it to the test by converting one of the very first 2D projects that I made in Godot 3 to Godot 4 — using only the plugin!

When I started learning, I came across this YouTube video that showed me how to make a simple farming system. It’s not the best looking and I never even completed the tutorial (wow, another unfinished project), but it made younger me feel like I had the power to make **Stardew Valley 2.0**. 😎

Let’s start by seeing what happens when I open my project that was made in Godot 3.2 the latest version of Godot.

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/1024/1*vaEH8R-B9TMxccuwC9rGtA.png)

The project setup, the warnings, the blurry textures — it’s giving me the heebie-jeebies. My scripts aren’t organized, my nodes are all over the place- and don’t even get me started on my file management skills. All of these are the artifacts left by beginner me, and I am proud to be the archeologist of this expedition. But we’re not here to critique the project, we’re here to see if the plugin works.

Before we do that, I’m going to upgrade my textures and fix all of the yellow warnings (mostly StaticBody2D nodes requiring collision shapes).

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/1024/1*PlbuoXK2IIRQsXmW0QrvSQ.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/889/1*DQHzgvXDT610B6H4Hso5KA.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/943/1*7eC3fH4_RzzBUtpdzQfZgw.png)

Much better! Now let’s see what happens when I try to run my project.

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/1024/1*atlBqeYrkd79rnFKucPoCg.png)

Uh-oh! I get an error. My scenes can’t run because the scripts all contain outdated code. If only there was a quick fix for that…oh wait, the plugin!

Let’s download the plugin and enable it in the project.

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/1024/1*06QRkb7SxEYtLfPEIHV1Sw.png)

If enabled correctly, there should be a new dock on the left side of the editor. This dock has two parts: a code input and an output panel. We will paste our Godot 3 code in the input panel, and copy our Godot 4 code from the output panel.

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/541/1*t3NfT7uTqo_O-hD27BH2Nw.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/991/1*_NYXfbe_oGEY-xQfVCvxfA.png)

Let’s start with our first script, which is our Player script. Here is the code:

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/702/1*k6_RdS5l_4xA8Wl33P2POQ.png)

As you can see, it uses `KinematicBody3D` and `move_and_slide()` with a parameter motion. In Godot 4, `move_and_slide()` does not call a parameter, and `KinematicBody2D` becomes `CharacterBody2D`. Let’s see if the plugin can detect these errors and fix it.

Paste in old code and press “Execute”:

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/497/1*g5Ftuq-n83UHc14cvobU8Q.png)

New code should be upgraded automatically:

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/498/1*rF1bBEz3wkV9serw236Uzw.png)

As you can see, it made the fixes automatically. Let’s paste these changes into our script.

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/664/1*j1ij84jHtIfcvYoh5JHJag.png)

No more errors! Okay, let’s do another script. The next script is used to “plant” seeds on a plot of land. As you can see below, it uses `BUTTON_LEFT` when it should be `MOUSE_BUTTON_LEFT`.

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/665/1*L8xl46UHUDTzgA-mLRawKQ.png)

Let’s run it in the upgrader:

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/500/1*Uy3Ys7YAYJMB1pUjSUNIBw.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/685/1*c5Voo0cR2nnEmTOTrz_1RQ.png)

You’ll see it made the fixes and no more errors. Let’s do some more. Below it uses `rand_range`, when in Godot 4 it would be `randf_range` (for floats) or `randi_range` (for ints). The plugin made the conversion.

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/684/1*4Mo0hWiP_5qShWNbbuqU8g.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/495/1*LEzx-mzyqSW-dh95y7h73g.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/846/1*3GHsCA5DEYimNnmSrkX-hw.png)

Great! One last one. The code below uses the old method of reading JSON files. The converter will not fully be able to replace your code, as your layout might differ, but it will give you a guide on how to do it. All you have to do is remove your old code, uncomment the guide, and copy in your file path. It’s easy!

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/901/1*npWVI_xDqhpYsQv48uK3CA.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/448/1*o4AhrS8aB3d5RMcpMf5ksg.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/903/1*gEr5H1XKYLofzz-HODYg3A.png)

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/840/1*WCEL_W46pD988-KfvX-AQA.png)

With the code fixes out of the way, let’s run the code to see if it works. As I said, I never finished the tutorial, so all I could do in this project was drag seeds over the land to plant them and then after a few seconds they started to grow. Don’t judge me before you look at all the unfinished projects you might have. 😅

![Screenshot 2024-08-09 090226](https://github.com/user-attachments/assets/af9e82aa-9666-4491-8f7f-32fa3e3967e2)

View the testing video here: https://christinecdev.hashnode.dev/going-from-godot-3-to-4-the-easy-way

With my project working, I can now go back and add the finishing details, and Stardew Valley 2.0 will be live and ready to be published on Steam. Wish me luck! 😄

![Godot Code Upgrader Plugin](https://cdn-images-1.medium.com/max/1024/1*Ia9V-4QP8deVCZbetI_inA.png)

---

# Conclusion

If you want to use my plugin to upgrade your code or just try it out, you can **download** it now:

- [GitHub](https://github.com/christinec-dev/GDScriptCodeUpgrader)
- AssetLib (Awaiting Approval)

Please know that I might not have picked up all the changes, as there are a lot, so if you find ones that I haven’t added, you can let me know and I will implement those fixes into the plugin!