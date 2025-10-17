Google Search Front-End Project

Youtube Video
A short video where I go through the required specifications of the project: https://youtu.be/wb-HX3Mkv1c 


Project Description
This project is a simple front-end simulation of Google Search, including three pages: Main Search, Image Search, and Advanced Search. The goal is to practice HTML, CSS, and form handling using GET parameters.

Project Structure
index.html      → Main Google Search page
image.html      → Google Image Search page
advanced.html   → Google Advanced Search page
style.css       → Stylesheet for all pages

Pages Overview
1. index.html – Google Search

Main page for text search.

Users can type a query and click Google Search to go to actual Google search results.

Includes links to Image Search and Advanced Search pages.

2. image.html – Google Image Search

Page for Google Image Search.

Users can type a query and click Search Images to go to actual Google image results.

Includes a link back to the Main Search page.

3. advanced.html – Google Advanced Search

Page for advanced Google search.

Includes fields such as:

“All these words”

“Exact phrase”

“Any of these words”

“None of these words”

Users can type queries and click the button to send the query to Google.

Includes a link back to the Main Search page.

How It Works

Uses HTML forms to submit data via GET parameters.

action attribute in <form> points to Google Search URL (https://www.google.com/search).

Each input field has a name attribute corresponding to Google’s GET parameters:

q → Main Search query

as_q → Advanced Search “All these words”

When the form is submitted, the browser appends the parameters to the URL and navigates to Google results.

Usage

Open index.html in a browser.

Type a query (e.g., “Harvard”) and click Google Search.

Navigate to image.html to search images (e.g., “cats”).

Navigate to advanced.html to test advanced search queries (e.g., “Harvard” in “All these words”).

Notes

The URL bar must be visible when demonstrating the project in a video.

The project only simulates Google’s interface; actual search results are shown from Google.

All styling is simple and done using style.css.
