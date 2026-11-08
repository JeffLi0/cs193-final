# studylog
A study tracker web page with a to-do list and a study timer that runs right in your browser.

## The Problem

I have a lot of things to keep track of over a lot of different platforms. For school I have to check Brightspace and Ed, and for extracurriculars there's a bunch of other apps to check. I built this so everything I need to keep track of is in one place, to help with time management.

## How It Works

studylog is one file, `index.html`. You open it in a browser and it shows three sections: your to-dos (each with a class and a due date), a study timer, and a summary of this week. When you add or change anything, the page saves it to the browser's localStorage, so it's still there when you close and reopen the page. The timer saves the time you pressed Start instead of counting in the background, so it keeps going even if you close the tab. The weekly section adds up your timed sessions per class since Monday and lists to-dos you haven't finished, soonest due first.

![System diagram](system-diagram.png)

My original plan and priorities are in the [Eisenhower Matrix](eisenhower-matrix.pdf).

### What changed from the plan

The original plan was an Express server on localhost:3000 that saved to a JSON file. I dropped the server because the browser's localStorage can save everything on its own, so the whole app fits in one file and there's nothing to install. Because of that I also didn't need Day.js or Jest. Logging hours by hand turned into the timer only, since the timer already records every session.

## Tech Stack

- **Language:** HTML, CSS, JavaScript
- **Libraries:** none
- **External tools:** a web browser, Git, GitHub, draw.io
- **Data storage:** the browser's localStorage

## Setup

```
git clone https://github.com/JeffLi0/cs193-final.git
cd cs193-final
open index.html
```

On Windows use `start index.html`, on Linux use `xdg-open index.html`, or just double-click `index.html`. Any modern browser works.

### Example

1. Under To-dos, type `hw 10.3`, class `MA 162`, pick due date `2026-12-01`, and press Add. The list shows `hw 10.3 (MA 162, due 2026-12-01)`.
2. Under Study timer, type `MA 162` and press Start. The status reads `studying MA 162 for 0 min` and the button changes to Stop.
3. Press Stop after studying. Under This week you'll see `MA 162: 1h 5m` (for a 65 minute session), and under Upcoming `2026-12-01: hw 10.3 (MA 162)`.
4. Check the box next to `hw 10.3`. It gets crossed out and drops off the Upcoming list.
5. Press Add with a field empty and the browser asks you to fill it in instead of saving.

## Roadmap

- [x] Add to-dos with a class and due date
- [x] Check off and delete to-dos
- [x] Study timer that survives a page refresh
- [x] Weekly view of hours per class and upcoming to-dos (Schedule feature, built on `feature/weekly-view`)
- [ ] Pull assignments from Brightspace and Ed automatically
- [ ] Reminders before something is due
- [ ] Charts of study time per class
- [ ] Edit a to-do
- [ ] Recurring to-dos (weekly homework, club meetings)

## Demo

[Video walkthrough](LINK_TO_VIDEO)

## Author

Jeff Li, [JeffLi0](https://github.com/JeffLi0)
