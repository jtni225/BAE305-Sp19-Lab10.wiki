# Lab 10- Android

# By: Amelia Bolin, James Nichols, and Thomas Ruggles

# Summary
The purpose of this lab was to create a functioning application for an Android device. Our group chose to create an app for customers at a restaurant to use to calculate their tip amount. Our app asks the user to enter their check amount, and provides quick options for a 15%, 18%, 20%, or 25% tip. The app then prints the user's final total. There is also an option to enter a custom tip percentage if the user wishes. The following image shows the app while in use for a 15% tip.

![](https://github.com/jtni225/BAE305-Sp19-Lab9/blob/master/15.png)


# Materials
Android emulator software

# Assembly Procedures
Assembly Procedures will focus on programming and needs to display both layout and blocks.

# Test Procedures
The first step for creating the app was to determine the input modes required for the task to be completed. Text boxes were used for custom bill and tip amounts and buttons were used for various common tip amounts. The calculation used within the code is a simple percentage multiplication to determine a tip on a bill. The code used for the app is shown below. 

![](https://github.com/jtni225/BAE305-Sp19-Lab9/blob/master/Code.png)

To avoid confusion, both the required tip amount and final bill, based on the inputs of the user, is displayed below the input options. This is to maximize convenience and usability of the app.
# Test Results
Below are screenshots of the app successfully calculating one of the preset tips as well as a custom tip.

![](https://github.com/jtni225/BAE305-Sp19-Lab9/blob/master/20.png)

![](https://github.com/jtni225/BAE305-Sp19-Lab10/blob/master/Custom%20Tip.png)

# Discussion
The logic of our app was fairly simple. After the user has entered their check amount and desired tip, the two values were multiplied together, then added to the initial check value. The total was printed to the screen as the user's final check total.

