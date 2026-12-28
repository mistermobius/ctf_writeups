# [OSINT] Ocean Source Intelligence — Writeup

**Category:** OSINT  
**Difficulty:** 300 pts  
**Author:** blzzxrd  
**Tools:** Image metadata check, visual analysis, web search

## Challenge
We were given a black-and-white panoramic photo (`chall(1).png`) taken in the Caribbean, along with the prompt:
> “While touring the Caribbean, I couldn’t resist taking a picture of the beautiful waters! Could you identify the natural tourist attraction I was visiting?”

Flag format: `idk{attraction_name}`.

## What I tried
First, I checked the metadata on `chall(1).png`. There was no EXIF data, so GPS coordinates weren't an option. With the color stripped out, I couldn't rely on shades of water either, so I just looked at the layout and contrast instead:

* A wide, dark, rounded patch of water sitting right next to pale sand, with a sharp curve between them. That usually means the bottom drops off suddenly.
* A steep, rocky bank with bushes/trees along the left side.
* A small white floating platform parked over the dark water.
* A calm bay with a flat coastline in the background.

## Solution
1. A deep circular drop-off starting right next to a beach is a dead giveaway for a blue hole.
2. In the Caribbean region, the most famous one that matches a beach on one side, cliffs on the other, and a freediving platform is **Dean’s Blue Hole**, just west of Clarence Town on Long Island in the Bahamas.
3. A quick search confirmed the details: a sheltered cove, rocky cliffs wrapping around it, a beach along part of the edge, and a white floating platform sometimes set up there for freedivers.

Approximate coordinates: `23.106, -75.009`.  
Sources: Wikipedia, Atlas Obscura, Bahamas tourism blog.

## Why it worked
Turning the image grayscale hides the usual turquoise-to-navy color shift, but the brightness gap between shallow sand and deep water is still obvious. Combine that outline with the cliff and the floating platform, and the spot stands out pretty clearly.

## Flag
`idk{deans_blue_hole}`
