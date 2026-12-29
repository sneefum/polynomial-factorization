# 1.1.0
- Added tags to the mod
- You can now select degree 5 polynomials (quintic equation)
- Raised the frequency limit to 200
- Fixed a bug where the cursor would hide even with the "Show Cursor In-Game" option enabled
- Fixed a bug where the frequency was set to 20 on first boot, even though the slider in the settings showed 5 as the default
- Fixed a bug where exiting the level without solving a polynomial caused your icon to freeze on the next attempt, making the game unplayable until you reopen it (#2)

# 1.0.4
- Fixed a crash if you exited a level too fast after solving a polynomial

# 1.0.3
- Increased the exit window to 1 second
- Switched async library to the Geode one instead of the standard library one
- Optimized text filtering

# 1.0.2
- Added a 750ms window to exit the level after solving a polynomial. This was added because otherwise levels with buffer clicks and death farms would be impossible to exit
- Fixed a bug where the cursor would stay hidden in the polynomial UI on MacOS (I hope it's fixed, I don't own a mac to test it ;-;)
- Made it so that when you enter a wrong answer the polynomial textboxes reset
- Textboxes for polynomials will now only accept numbers as inputs
- "Solution" in the textboxes was changed to be "Root" to be a more accurate description

# 1.0.1
- Fixed a formatting bug if the rightmost coefficient was zero

# 1.0.0
- Mod released
