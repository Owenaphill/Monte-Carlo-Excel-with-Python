# Monte-Carlo-Excel-with-Python
A spreadsheet I created utilizing Monte Carlo simulation programmed with Python in Excel. I created this because my father works for a gas company, and the Engineering Estimator needed help with a spreadsheet. He said that he made it with MATLAB but it stopped working for him. So I created it using Python and implemented easy-to-use inputs for the user.

## Technologies
* Microsoft Excel
* Python

## Features
What the spreadsheet includes is
* **Input for number of simulations**: Can change quickly how many simulations to do for accuracy of data
* **Up to 15 different inputs**: Can add multiple items that can help calculate multiple items
* **Updating names for each input**: Input names added will be updated to the side
* **Display a graph of the total data**: Using Pyplot it displays a graph that can help better understand what the data looks like
* **Displays mean, standard deviation, and risk of loss**: Calculates totals for everything with every simulation used

## The Process
I originally started with learning how Monte Carlo simulation works since I hadn't learned that yet. And I then learned how to do it in both excel with MATLAB and Python, so I had an idea of what I need to do to make it work.

Next I created the Monte Carlo in Excel with Python using both of my previous simulations as a base to go off of and incase calculations are off. After I got it done I ran a test with the same numbers and inputs and it returned back very similar means, standard deviations, and risk of loss.

Lastly, I went back to make it easier for a user to just be able to plug in numbers. I originally built them for 3 inputs, but I wasn't sure how many inputs the gas company used for their projects. So I ended up with 15 inputs and if an input isnt used it wont be added to the total profit. I also added the graph since it was very quick to add a Pyplot into Excel.

## What I Learned
During this project, I got to mess with math functions and improve my excel skills. As well as give a refreser on writing Python since it has been a while since I've made a python program.

### UI and User-Friendly
  * **Creativity**: Learning how to make something simple to understand within Excel was something I hadn't done before. It made me have to get creative on making a spreadsheet easy to understand.

### Mathematics
  * **Learning**: I never knew before this how Monte Carlo worked. I got to really dive deep and learn how to take the luck out of a problem that may vary in numbers.

### Excel skills
  * **Problem Solving**: I didn't have much knowledge in MATLAB or much programming within Excel.

### Python skills
  * **Python Refreshing**: The last Python I wrote was back in high school. Being able to go back and write for it again was good to make sure I still have my skills up to date.

## Overall Growth
Overall, I feel proud of what I created, utilizing a combination of Excel and Python to run the simulation. And I'm happy I got to do it for a good purpose and I enjoyed solving this problem every step along the way.

## How can it be Improved?
* Only works for finances, nothing else
* Code can be better optimized
* Code can't be accessed unless you have Microsoft 365

## Running the Project
1. Download the spreadsheet
2. Enter number of simulations
3. Enter an input name, mean, and standard deviation
