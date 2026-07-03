Build me a Next.js web application for a heart disease prediction tool.

What the app does: The app lets a user input multiple variables and get back a predicted output based on a pre-trained Logistic  regression model.

Pages and structure: Landing page — explains what the tool does, has a "Get Started" button, and a "Login" button in the top right Login page — email and password login form. After logging in, redirect to the dashboard Register page — sign up with name, email, and password Dashboard — protected page (only logged-in users can see it). Shows a welcome message with the user's name, a summary card showing how many predictions they have made, and a button to make a new prediction Prediction page — a form where the user enters the input variables. On submit, it sends the inputs to the model and displays the predicted result clearly on the same page History page — a table showing all past predictions the user has made, with the inputs they entered and the result they received
Also create the dashboard on my project


Design: Clean, modern, and professional. Use a white background with a dark navy accent colour. Use a sidebar layout for the dashboard and inner pages. The app should work on mobile and desktop.

Technical requirements: Use Next.js 15 with the App Router, Tailwind CSS for styling, and shadcn/ui for components. Use SQLite as the local database — no external services or accounts needed, everything runs on the local machine. Use NextAuth.js for authentication with a credentials provider (email and password stored in the local database). The regression model logic should live in a server action — it does not need to call an external API, just calculate the prediction server-side using hardcoded model coefficients for now.
Start by building the folder structure and navigation first. Then set up the local database and authentication. Then build each page one at a time starting with the prediction form.

Must be clear folder Structure.