# Exercise: Writing and Checking Code with GitHub Copilot

Time: 40 minutes
You need: VS Code, a free GitHub account, and the Copilot extension (free plan)
Goal: Students learn how Copilot suggests code, how to ask it questions, and how to check its answers.
Part 0: Setup (10 min)

- Open VS Code and go to the Extensions panel (Ctrl+Shift+X or Cmd+Shift+X).
- Search for GitHub Copilot and click Install.
- Click Sign in and log in with your GitHub account.
- Choose the Copilot Free plan when asked.
- Create a new folder called copilot-exercise and open it in VS Code.

Check: A Copilot icon appears in the top-right corner or the status bar.

## Part 1: Code Suggestions (10 min)

Create a file called artworks.js and type this comment on the first line:

// Function that takes an artwork object and returns a sentence like "Water Lilies by Claude Monet (1919)"

Press Enter and wait. Grey "ghost text" appears. Press Tab to accept it, or keep typing to ignore it.

Discussion:

- What did Copilot suggest? Did it match your comment?

## Part 2: Ask Copilot to Explain Code (10 min)

Copy the loadArtworks function from the Leaflet artworks example into explain.js. Select the function, open Copilot Chat (Ctrl+Alt+I or Cmd+Option+I), and type:

*Explain this function to a beginner in three short sentences.*

Check the answer: Look for one claim that might be wrong. For example, does it say the function stores the data, or that it draws markers? Run the code and see whether the explanation matches what happens.

## Part 3: Add a Feature (10 min)

Using the Leaflet artworks page, ask Copilot Chat to add one feature. Choose one of these prompts:

- "Add a dropdown that lets the user filter markers by artist. Keep the code simple and add comments for beginners."
- "Add a button that resets the map to show all markers."

Your job:

- Read the suggested code before you accept it.
- Run it. Does the feature work?
- Change one thing yourself, such as a colour or a label, to show you understand the code.

## Part 4: Find the Bug (5 min)

The instructor provides this broken snippet. Students ask Copilot to find the problem:

// Puts a marker for a Chicago artwork at the wrong spot
L.marker([art.longitude, art.latitude]).addTo(map);

Question for students: Did Copilot find the problem? Check the Leaflet documentation. Leaflet expects [latitude, longitude], so the bug is swapped coordinates.

## Part 5: Commit Your Work (5 min)

Open Source Control (Ctrl+Shift+G), and if the option appears, click the sparkle icon in the commit message box. Copilot writes a suggested message. Edit it if needed, then commit.

This step only appears in some VS Code versions. If you don't see it, students type their own message.
Reflection (5 min)

## Safety Rules for Students

- Never paste keys or tokens into Copilot Chat, including your Supabase key or Cesium token. Use config.js, which Git ignores.
- Read every suggestion before accepting it. Copilot can be confidently wrong.
- Check the licence if Copilot suggests a long block of code that looks copied from elsewhere. Copilot's settings can block suggestions that match public code.
