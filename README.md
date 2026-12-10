Pictorio - The Picture Dictionary


Pictorio is a learning aid that helps people learn complicated words through pictures. It is a picture dictionary built to make harder, less everyday words easier to understand and actually remember, instead of just throwing walls of text definitions at the reader. Pictorio is developed by the Web Warriors team as our semester project for Web Application and Design at IIIT Lucknow.





The Idea Behind It

\------------------



When you look up a difficult word in a normal dictionary, you usually get a dry definition packed with two other words you barely use. Pictorio flips that around. Every word sits on a card with a picture on the front that gives you the feel or idea of the word first. Once you click the card, it flips over to show the part of speech, a plain meaning, and a sentence showing how it is actually used. The goal was to keep the whole thing simple, calm, and intuitive so studying vocabulary feels closer to flipping through flashcards in a quiet library than reading a textbook.





What Pictorio Does

\------------------



1\. 24 Challenging Words on Flip Cards

&#x20;  The site starts with a built-in set of 24 harder words: Procrastinate, Audacity, Ephemeral, Serendipity, Ubiquitous, Cacophony, Labyrinthine, Obfuscate, Sycophant, Melancholy, Magnanimous, Quixotic, Pernicious, Esoteric, Recalcitrant, Sanguine, Avarice, Chiaroscuro, Mellifluous, Iconoclast, Languid, Voracious, Clandestine, and Venerable. Each card flips in 3D when clicked, using a lightweight CSS checkbox trick rather than heavy scripting, with color-coded badges for verbs, nouns, adjectives, and adverbs.



2\. Live Search

&#x20;  The search bar at the top filters the card grid as you type. It checks both the word itself and the wording inside its definition, and hitting Search scrolls straight down to the cards.



3\. Add Your Own Words

&#x20;  Right at the start of the word grid, there is a dashed plus card (along with an Add Word button in the navbar) that opens a popup window. Typing in any English word pulls its part of speech, definition, and an example sentence straight from the Free Dictionary API, and automatically renders a matching illustration in one consistent, clean, easy-to-read visual style.



&#x20;  - While the picture is loading, the card displays a matching SVG loading spinner instead of a broken or placeholder image.

&#x20;  - There is a built-in 45-second buffer timer between new image requests so the free image endpoint does not get overloaded or return rate-limit screens, plus an automatic retry if the server is busy.

&#x20;  - Custom words are stored only for the active browser session using `sessionStorage`, never permanently saved to the project files. They stay available while the tab is open, can be deleted individually from the back of the card, and reset cleanly once the session ends.



4\. Randomized Picture and Word Quiz

&#x20;  Further down the page, there is a quiz section that pulls randomly from whichever words are currently in the dictionary, including custom words added during the session.



&#x20;  - You decide how many questions you want to answer.

&#x20;  - You can pick between three formats: Picture to Word (see a picture, guess the word), Word to Picture (see a word, pick the right picture), or Mixed mode which shuffles both.

&#x20;  - After each pick, the quiz highlights the right and wrong choices, reveals the word labels on image options, shows the definition so you actually learn from mistakes, tracks your score, and lets you replay with a fresh random set.





Design and Look

\---------------



We wanted the site to have a consistent library aesthetic rather than looking like a default template. The page uses a dimly tinted bookshelf background layered with deep forest-green panels, dark pine accents, soft sage buttons, and warm cream card fronts. The backs of the flip cards and quiz headings switch to Georgia serif type with a subtle left-bordered quote box for example sentences so the reading side feels distinct from the front.



Instead of bolting on bulky extra sections, adding custom words was folded directly into the card grid through the plus card and a matching forest-green popup modal. The quiz card follows the exact same spacing, borders, and colors so every part of the site feels like it belongs together, and the layout scales down cleanly for smaller mobile screens.





How the Project Took Shape

\--------------------------



Pictorio started off as a very small static page with just four hardcoded HTML cards and basic search. As we expanded it, a few practical changes shaped the final version:



\- Moving from hardcoded cards to a JavaScript word list kept the HTML short, readable, and easy to maintain once the deck grew past 20 words, and let search, custom cards, and the quiz all read from the same list.

\- Early external image links turned out to be unreliable and threw 503 downtime errors, and loading too many dynamically rendered images at once immediately hit free-tier limits. To fix that, all 24 starter words now fetch hosted thumbnails together in one fast call through the Wikipedia PageImages API, leaving on-demand image rendering strictly for newly added custom words.

\- Earlier drafts had a separate form section with manual art-style selectors and extra preview steps, which felt cluttered and broke the visual consistency of the deck. Dropping the style picker, locking in one lucid visual style, and moving word creation into a simple popup triggered by the plus card made the page cleaner and much easier to use.

\- Switching custom word storage from `localStorage` to `sessionStorage` and caching loaded images in-session stopped old custom cards from re-triggering requests on reload and ensured the site stays fresh for each session.





Tech Used and Files

\-------------------



Pictorio runs purely in the browser with no backend, build tools, or frameworks beyond Bootstrap 5 (loaded via CDN), plain HTML5, custom CSS3, and vanilla JavaScript.



Project folder structure:



\- `index.html` — page layout, navbar, word grid, add-word modal, quiz interface, and all JavaScript logic

\- `style.css` — library theme, flip-card animations, SVG spinner, modal, quiz styles, and mobile adjustments

\- `README.md` — full overview of the project





How to Run

\----------



1\. Extract or download the project folder and keep `index.html` and `style.css` in the same directory.

2\. Double-click `index.html` to open it in any modern browser.

3\. Stay connected to the internet so Bootstrap, the background photo, Wikipedia starter thumbnails, Free Dictionary API definitions, and custom card illustrations can load.



Components used:-

\-----------

The components used are the bootstrap framework, native css, native javascript and HTML.

Several different external APIs have been called including:-
1. Pollination AI open source visual model
2. Wikimedia images (API) for the starter set of words
3. Dictionary API for the meaning of words



Built by Team Web Warriors for Web Application and Design at IIIT Lucknow.

