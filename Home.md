![](https://github.com/zhengd3/Iron-Man-Repulsor/blob/master/Pictures/Repulsor.png)

[**[VIDEO DEMO]**](https://youtu.be/CD0JFJTlHo4)

# Introduction
Iron Man has always been one of the most popular and powerful superhero in Marvel Universe. His iconic weapon, the Repulsor,  is a form in which a high density muon beam can be projected, as a powerful blast of concussive energy called Repulsor blasts. 

# Objective
My objective for this project is to further enhance the knowledge that I've gain from my [Midterm Project](https://github.com/zhengd3/ECE-387-Midterm-Project/wiki) by creating a functional Iron Man Repulsor. Using Flex sensor as a trigger to toggle on/off the Neopixel Ring (Repulsor), playing audio files (sound effects) using Adafruit Wave Shield, and using a push-button to activate a stepper motor (Forearm Missile Compartment).

# Features (see Demo Video)
1. **"Idle" State:**
    * The Initial State.
    * Neopixel Ring glows and rotate with rainbow color.
2. **"Bend" State:**
    * Turns all LEDs off as Flex Sensor is bent (Hands close).
3. **"Fire" State:**
    * Brighten and Fade the LEDs in white as Flex Sensor is straight (Hands open).
    * Plays Repulsor audio file with Adafruit Wave Shield (Fires the Repulsor Beam).
4. **"Recharge" State:**
    * Needs Repulsor to recharged itself by bending the Sensor again (Hands close); Blink Red LEDs.
    * If sensor is not bent (hands not close), then a timer starts, after a while, it goes to Idle state.
5. **"Missile: State:**
    * Motor rotates 180 degrees (opens Forearm Missile Compartment).
    * Plays Missile audio file with Wave Shield (Fires Missile).
    * Motor rotates back in place (closes Forearm Missile Compartment).
***

[**Next Page**](https://github.com/zhengd3/Iron-Man-Repulsor/wiki/1.-Components-and-Schematic)