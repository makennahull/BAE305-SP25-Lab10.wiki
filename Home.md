# Lab #10: Python and AI
* By: Leah Moylan and Makenna Hull
* Date submitted: April 23rd, 2025

# Summary 
The goal of this lab was to become familiar with using AI to develop software. In this lab, we worked with ChatGPT to create a code that can be read through databases to display only the necessary information. Once the code could correctly locate specific information, we asked AI to help us create an app that displays the wanted information on a map. 

# Materials
* Computer with internet access
* A Python compiler and IDE

# Assembly Procedures
### Part 1
1. Download station.csv from the files in this repository.

2. Open the file and familiarize yourself with the contents and column headings.

3. Open ChatGPT and write a prompt that asks to create a Python function that reads station.csv and filters by water measurement sites and shows the location information for every site once. Make sure to upload station.csv to ChatGPT when you submit your prompt.

4. Ask ChatGPT to build off of this by creating a map that shows the physical location of every water measurement site.

### Part 2
1. Download narrowresult.csv from the files in this repository.

2. Open the file and familiarize yourself with the contents and column headings.

3. Prompt ChatGPT to generate a Python function that reads narrowresult.csv and filters for a selected water quality feature and plots the results for each site on a graph. The graph's X-axis should be time and the y-axis should be the feature values. Each site should be an individual line on the graph. Make sure to upload narrowresult.csv to ChatGPT when you submit your prompt.

4. Ask ChatGPT to build off of this by changing the code so that two features can be selected and graphed at once.

### Part 3
1. Visit streamlit.io and sign in with your GitHub account.

2. Create a new public repository in GitHub.

3. Add a new empty file named streamlit_app.py and commit the changes.

4. In the Streamlit portal, click "create app" and "deploy a public app from GitHub."

5. Select the name of the repository you created, choose main branch, select the file you made as the "main file path," change the url name to something you will remember, click deploy.

6. Open ChatGPT and ask it to create a streamlit app that allows you to upload the two files we used in part 1 and part 2, select for a contaminant, select a contaminant value range using a slider, and select date ranges. The app should then create a map showing the sites that have the contaminant within the range and within the dates and a graph of the contaminants over time for each site on the map.

7. Copy and paste the code results from ChatGPT to the streamlit_app.py file.

# Test Equipment
* ChatGPT
* Streamlit
* Dr. Jarro

# Test Procedures
1. After each ChatGPT prompt entered, open the code window and run the generated code to test if it is functioning as intended. Debug the code if necessary. Ask ChatGPT to make changes if necessary.

2. Use the Simple Browser window to test the Streamlit app.

3. Show Czar Carlos that your code is working.

# Test Results
<p align="center">
<img width=90% src="https://github.com/makennahull/BAE305-SP25-Lab10/blob/main/Screenshot 2025-04-22 111933.png">
</p>
<p align="center">
  <em>Figure 1. ChatGPT prompts </em>
</p>

The url for our Streamlit app is:
leahmakennalab10.streamlit.app

The url for our repository is:
github.com/LeahMoylan/Lab10

# Discussion
For this lab, we used the premium version of ChatGPT. Having this application made it easier to upload Excel sheets into chat to be integrated into the code and later the app. However, this version of ChatGPT takes significantly longer to respond to your prompts, as it seemingly is formulating a stronger answer than using the free version of ChatGPT. Since we had only recently subscribed to ChatGPT Plus, this different formatting for responses was not something we anticipated. With time, the plus version of chat will become more familiar, and we will be able to adjust our inputs to ChatGPT accordingly. 

# Conclusion
In conclusion, AI is becoming more and more integrated into our culture, making it an important technology with which to become familiar. This lab showed us that certain projects can take significantly less time when AI is used to assist. We were able to create an app that sorts through given data sheets to share only the requested information with the user.  


 
