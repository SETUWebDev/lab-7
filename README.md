# Lab Sheet 7: Grid

A short lab: four exercises that test the grid from Section 8 (tracks and fr, placing items by line and span, named areas, overlapping items and auto-fit), and an extension that lays out your own Introduce yourself site with grid.

Hand in by committing and pushing every exercise to this repository, which already holds the starter files.

The full brief, with live previews and automatic checks for every exercise, is in **Lab 7** on the course site (Section 8).

> **Due date to be confirmed.**
>
> **Comments (header and body) should be included in all files.**
>
> **Declare any AI use: an AI: line in every commit message, and AI-DISCLOSURE.md filled in (see Using AI).**

## Your progress

Tick each one off as you commit it (edit this README on github.com, or in VS Code).

- [ ] Exercise 1: A photo wall (`E1.html`)
- [ ] Exercise 2: A conference timetable (`E2.html`)
- [ ] Exercise 3: A dashboard with named areas (`E3.html`)
- [ ] Exercise 4: A recipe card (`E4.html`)
- [ ] Extension 5: Grid on your own site (the `E5` folder)
- [ ] `AI-DISCLOSURE.md` filled in, and an `AI:` line in every commit message

## Exercise 1: A photo wall

E1.html is a wall of photos from a society trip (coloured boxes stand in for the images). Some photos are landscape and some are portrait.

- [ ] Make .wall a grid of three equal columns using repeat(), with every row 120px tall (grid-auto-rows) and an 8px gap.
- [ ] Make the .wide photos cover two columns with span.
- [ ] Make the .tall photos cover two rows with span.
- [ ] Add grid-auto-flow: dense to .wall, so later photos fill any holes. Notice the order changes: dense is fine for photos, but not for content that must be read in order.

**Commit as:** `E1.html`

## Exercise 2: A conference timetable

E2.html is the timetable for a student tech conference: a column of times and three rooms. The headings and times are already in place; you'll place the sessions.

- [ ] Make .timetable a grid with an 80px column for the times and three equal columns for the rooms: 80px repeat(3, 1fr). Give it a 6px gap.
- [ ] The .keynote is in every room at 10:00: place it in row 2, from column line 2 to the last line (-1).
- [ ] The .workshop runs for two hours in Room B: place it in column 3, from row line 3 to row line 5.
- [ ] The .lunch break goes across the whole timetable, including the times column, in row 5.

**Commit as:** `E2.html`

## Exercise 3: A dashboard with named areas

E3.html is a student dashboard with a header, a sidebar, a main panel, a stats panel and a footer.

- [ ] Make .dash a grid with a 200px sidebar column and a 1fr column, and a 12px gap.
- [ ] Draw the layout with grid-template-areas: header across the top; the sidebar down the left beside both main and stats; main above stats on the right; footer across the bottom.
- [ ] Give each part its grid-area name: header, side, main, stats and footer.
- [ ] Add a comment above grid-template-areas that sketches the layout in words, so the next person can read it at a glance.

**Commit as:** `E3.html`

## Exercise 4: A recipe card

E4.html is a recipe card: a photo with the recipe title on top of it, and a row of quick facts.

- [ ] Make .hero a grid, and put both the .photo and the h1 in the same cell with grid-area: 1 / 1, so the title sits on the photo.
- [ ] Move the h1 to the bottom of the photo with align-self.
- [ ] Make .facts a grid of as many 100px-or-wider columns as fit, sharing the spare space: repeat(auto-fit, minmax(100px, 1fr)), with a 10px gap.
- [ ] Centre the text in each fact both ways with place-items on the .facts li elements (make each li a grid too).

**Commit as:** `E4.html`

## Extension 5: Grid on your own site

Copy your Introduce yourself site (with your style sheets from earlier labs, if you did them) into the E5 folder of this repository, then lay it out with grid.

- [ ] Lay out each page with grid-template-areas: header, nav, main and footer (and an aside if you have one). Move your nav out of the header into its own nav area beside main; inside it, the links can stay a flex container from Lab 6.
- [ ] Turn your hobbies, projects or photos into a gallery with repeat(auto-fit, minmax(…, 1fr)), so it adapts to any width without media queries.
- [ ] If you have a contact form, line up its labels and inputs with grid-template-columns: auto 1fr.
- [ ] Add a comment to each grid saying why you chose grid rather than flexbox there.
- [ ] Open DevTools, turn on the grid overlay with line numbers and area names, and save a screenshot as grid-overlay.png in your E5 folder.
- [ ] Test on a narrow screen and validate your CSS at jigsaw.w3.org/css-validator.

**Commit in:** the `E5` folder

## Handing it in: commit and push

There's no saving to a share drive. **Your work is handed in when you push it to this repository.** Whatever is here at the deadline is what gets marked.

1. **Accept the invitation** from GitHub (check your email) so you can push to this repository.
2. **Clone** it to your computer:
   - **VS Code:** *Source Control* → *Clone Repository* → paste this repository's address.
   - **GitHub Desktop:** *File* → *Clone repository*.
   - **Command line:** `git clone <this repository's address>`
3. Work in the cloned folder: edit the starter files that are already here (`E1.html`, `E2.html` …). Open them in **Chrome** to check them. The same exercises are on the course site, with live previews and automatic checks: copy your finished code back into these files.
4. **Commit** each time you finish an exercise, with a short message saying what you did, e.g. "Finish exercise 2", and a last line saying whether you used AI (see *Using AI* below). Little and often is best: your commit history shows how you built your work.
5. **Push** your commits to GitHub. Check on github.com that your latest work is there.

Commits pushed after the deadline aren't marked.

## Using AI

AI is allowed in this module, but you must declare it, **as you go** and **at the end**. Together they keep a history of how you worked.

- **Every commit message ends with a line starting `AI:`** that says whether and how you used AI for that work:

  ```
  Finish exercise 2

  AI: ChatGPT explained :nth-child; I wrote the selectors myself
  ```

  or simply `AI: none`. In **VS Code**, press Enter for a new line in the commit message box. In **GitHub Desktop**, put it in *Description*. On the **command line**: `git commit -m "Finish exercise 2" -m "AI: none"`.
- **Pasting in code from AI?** Commit it unchanged first (`AI: pasted from Copilot`), then commit your own changes, so the difference between the two commits shows exactly what you changed.
- **Before the deadline, fill in [`AI-DISCLOSURE.md`](AI-DISCLOSURE.md)**: whether you used AI, where, your prompts or share links, the code you got, how you changed it, and what you learned. Commit it with your work.

## Feedback

After marking, your mark and feedback appear in this repository as `FEEDBACK.md`.
