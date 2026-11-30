# studylog
A study tracker with a to-do list and a timer that runs in the browser.

## The Problem

I have a lot of things to keep track of over a lot of different platforms. For school I have to check Brightspace and Ed, and for extracurriculars there's a bunch of other apps to check. I built this so everything I need to keep track of is in one place, to help with time management.

## How It Works

It's one file, `index.html`. You add to-dos with a class and due date (or make them repeat weekly), time your study sessions, and see your hours per class for the week. Everything saves to localStorage.

![System diagram](system-diagram.png)

[Eisenhower Matrix](eisenhower-matrix.pdf)

## Tech Stack

- HTML, CSS, JavaScript
- No libraries
- Data is saved in localStorage

## Setup

```
git clone https://github.com/JeffLi0/cs193-final.git
cd cs193-final
open index.html
```

### Example

Add `hw 10.3`, `MA 162`, `2026-12-01`. Start the timer for `MA 162`, then stop it. This week shows `MA 162: 1h 5m` and upcoming shows `2026-12-01: hw 10.3 (MA 162)`.

## Roadmap

- [x] Add to-dos with a class and due date
- [x] Check off to-dos
- [x] Study timer
- [x] Weekly hours per class and upcoming to-dos
- [x] Delete a to-do
- [x] Weekly recurring to-dos
- [ ] Pull assignments from Brightspace and Ed
- [ ] Reminders before something is due
- [ ] Charts of study time per class
- [ ] Edit a to-do

## Demo

[Video walkthrough](https://youtu.be/E5sf6LKXsLQ)

## Author

Jeff Li, [JeffLi0](https://github.com/JeffLi0)
