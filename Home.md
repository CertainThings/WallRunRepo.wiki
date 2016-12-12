Welcome to the WallRunRepo wiki!

I guess if this is a real project I should lay out the plan for it eh? Well I've got some time over winter break, around a month. I don't have a real job, so now is a good time to up my programming game. A buddy and I have been toying around with game development for a couple years in our spare time - I got pretty good at UE4 blueprints, and he's now a Blender wizard.

We've never been able to get a unified enough idea to finish, and I think that's because the scale has always been too big. It's cool to know how to rig and animate a custom character or use the complex features of the engine, but we don't have the time to think that big. My goal then, is a finished project by February. So what can I accomplish in that time?

Well the idea is a simple 3d Platformer. I'm loving the wall-running/jumping mechanics in Titanfall 2, Overwatch (Lucio) and really any game with fast, high-skill movement is really cool to me. I loved surfing and bunny-hopping in Counter Strike. With that in mind, rather than jump from platform to platform, the player jumps from wall to wall. The rules for this mechanic are outlined below.

Similar to Titanfall 2, you get a double jump- a sort of jet boost which adds height if you hold it a bit, and adds mostly forwards speed if you tap it. This, combined with a great deal of air control, adds some leeway. When you touch a surface, if you press and hold the space bar, you begin to slide along it in whichever direction you were moving in along that surface, even with a tiny amount of speed. You accelerate to the "standard" wall ride speed while moving in a small upwards arc, after which you can ride horizontally across the surface until it ends. This speed is significantly faster than running. Starting a ride while moving upwards maintains your vertical speed until it levels out, while starting a ride while falling immediately cancels your vertical speed and starts the upward trajectory.  

If you release space bar, you begin to fall. You have a short time window to press it again to initiate a wall jump, which doesn't count as a double jump. Similar to the double jump, holding this adds more height, but a tap can keep you on a controlled forward trajectory. Even if the surface ends causing you to fall, the time window for a wall jump remains. This allows controlled climbing around corners. Though you can ride again on other objects, even those facing the same direction, you can't ride the same face of an object twice in a row.   


***


While you can ride most vaguely vertical surfaces, once the slope becomes low enough they are classified as ramps. If you simply let yourself slide down the ramp, it will add speed in the slope direction until you lose contact. Moving along a ramp, you can try to move in the direction uphill on the ramp, and this will slow your downhill movement to a stop; That is, looking along a ramp whose low surface is on your right and high surface is on your left, holding the left key will decelerate your downhill travel. If your mouse is not centered, you will slide slightly down or up, modifying your total speed. (Moving up slows you, down speeds you up)   

This creates somewhat of a CS-surf like mechanic, whereby you can build horizontal speed by sliding down across a ramp. You can jump off of ramps, not consuming a double jump, and if you slide off the bottom, most ramps have a wall surface underneath that you can ride along. By turning upwards at the very end of a ramp, you can sacrifice some total speed to start going upward instead of down.   

Finally, you get one "bounce". If you are in the air, by holding the Space Bar before hitting the ground, you will jump on the same frame that you land, maintaining your forwards speed. You can only do this once before contacting a ramp or wall, and like ramps and walls, it will reset the double jump.