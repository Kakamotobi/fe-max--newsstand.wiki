# Overview

## Table of Contents
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Plan](#plan)

## Tech Stack
- Vite, Vitest
- Web Components
- TypeScript
- SCSS

## Features
### Recent Headlines
- Two boxes that each automatically roll through different sets of 5 recent headlines.
#### Requirements
- [ ] Each set has 5 headlines that roll every 5 minutes infinitely.
- [ ] Avoid rolling at the same time (give a 1 second difference).
- [ ] The headlines should roll "over".
- [ ] Upon hover, pause rolling, and underline the headline.
### Entire Press and Media
#### Grid View
- A 6x4 table with a width of 930px, and height of 388px.
- _The default view._
##### Requirements
- [ ] Randomize the order of the press on refresh.
- [ ] Left and right arrows to move to another page (max. 4 pages).
  - [ ] Disable arrow at both ends.
#### List view
- A navigational view of articles organized by category.
##### Requirements
- [ ] A bar with tabs of different categories.
  - [ ] The current category.
    - [ ] Display the total number of press and the the number of the current press being displayed.
    - [ ] The category tab displays an animated progress bar.
    - [ ] Randomize the order of the press on refresh.
  - [ ] Upon click, move to that category.
- [ ] Display the current turn's press' contents.
  - [ ] Each press is exposed for 20 seconds.
  - [ ] Move on to the next category's press if reached the last of the current category.
  - [ ] Left and right arrows to move to the contents of the next press.
- [ ] Subscribe Button
  - [ ] Upon click, reveal a snackbar for 5 seconds. Then, immediately redirect the user to the list view of My Subscriptions.
### My Subscriptions
#### List View
- Similar to that of "Entire Press and Media" but contains specific subscriptions instead of categories.
- _The default view._
##### Requirements
- [ ] A bar with tabs of subscribed press in order of earliest subscription.
  - [ ] Allow scroll when there is not enough space in the bar.
- [ ] Cancel Subscription
  - [ ] Upon click, reveal alert for confirmation.
#### Grid View
- Similar to that of "Entire Press and Media" but contains only subscribed press (and empty boxes).
##### Requirements
- [ ] Upon hover, reveal a button to cancel the subscription.
  - [ ] Alert when about to cancel.
  - [ ] Immediately remove the subscribed press from the view.

## Plan
### State
- Entire Press View vs My Subscriptions View
- Current Category (Entire Press View)
- Current Press (Entire Press View)
- Current Press (My Subscriptions View)
- Grid View vs List View
- My Subscriptions
### Client
### Server
#### Subscriptions
- `GET /my_subscriptions`
- `POST /my_subscriptions`
#### News
- `GET /recent-headlines`
### Data
- Press name and logo image
- Recent headlines
- Articles

