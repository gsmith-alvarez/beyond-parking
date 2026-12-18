# Beyond Parking · Pitch deck and Blender guide

[Open the 14-slide deck](https://gsmith-alvarez.github.io/beyond-parking/) · [Download for offline use](https://github.com/gsmith-alvarez/beyond-parking/raw/refs/heads/main/index.html) · [Deck references and report notes](REFERENCES.md)

We ran a one-day pop-up at York University’s Atkinson Parking Lot. The Blender renderings show how we’d try a similar idea at Green P Carpark 91, across from Jane Station.

We’d start with a stand in two parking spaces just inside the Armadale Avenue entrance. Someone leaving the station could pick up an order on the way home. Once the vendor packs up, drivers get both spaces back.

The deck also compares how much room a food truck, a seasonal kiosk and a permanent café would need. For the night market, we modelled what it would take to use the east parking area for just one evening.

## Choosing figures for a report

You can [download all 20 figures as PNGs](https://github.com/gsmith-alvarez/beyond-parking/releases/download/handoff-v1/Beyond-Parking-Figures.zip) without opening Blender.

For a short overview, we’d use the site plan on **slide 1**, the pop-up layouts on **slide 3** and the side-by-side comparison on **slide 9**. Add **slide 14** to show how the east parking area could host a market and reopen to drivers after teardown.

The [figure index and report notes](REFERENCES.md) match each image to its filename and point to the sections of our team report that cover the campus pilot. They also explain which site figures and prices we used in the deck.

## Presenting the deck

On a tablet, turn the screen sideways. Tap **Next** to move forward or the grid icon to jump to a slide. To present offline, open the downloaded `index.html` in a browser that supports WebGL.

| Slide | What to show |
| --- | --- |
| 01 · Carpark 91 | Find Jane Station on the left. The proposed stand is across Armadale Avenue, on the west edge of the first parking area. |
| 02 · Our purpose | “We want to create spaces that serve not just vehicles, but the people in the community.” |
| 03 · Temporary pop-ups | Compare everyday parking with the two-space stand, the weekend pop-up and the bike clinic. |
| 04 · Business opportunity | A vendor could reach commuters who already pass the stand and save them a separate trip. |
| 05 · Reaching customers | Tap a business type to see an example of the alert a customer could receive through the Green P app. |
| 06 · Food truck | Rotate the truck, then switch to **Parking only** to see the four spaces it would use. |
| 07 · Semi-permanent kiosk | The seasonal kiosk fits in the same four spaces. Compare its serving counter with the truck’s window. |
| 08 · Permanent storefront | Rotate the five-space café to see where customers would enter and sit. |
| 09 · Service options | Compare how many parking spaces each of the six options would need. |
| 10 · Vendor packages | Select Community, Standard or Promoted to see which services and advertising each package includes. |
| 11 · Booking calculator | Try the two-space stand for one day. Keep the space count at two and change the hours, days or locations to see how the estimated price changes. |
| 12 · The case for TPA | Open the two sources. One gives historical parking revenue at Carpark 91. The other shows what Toronto charged for an on-street courier permit. |
| 13 · Night market | Choose a camera angle, then select **Day / night** and drag the divider to compare the same area before and during the market. |
| 14 · Scaling up | With 24 portable tents and three food trucks in the east parking area, 92 spaces would stay open. After teardown, drivers could use all 148 again. |

## Exploring the Blender files

[Download the four editable Blender files](https://github.com/gsmith-alvarez/beyond-parking/releases/download/handoff-v1/Beyond-Parking-Blender.zip) and extract the ZIP. Start with **`GreenP_91_TPA.blend`** in Blender 5.3.1. It contains all eight scenes and opens on the night market.

1. In the **Scene** menu at the top right, choose **00 Base Site** to see the carpark on an ordinary day. Then switch to **03 Stop Grab and Go** to see where the stand would go. Each scene loads the right camera and parked cars, so you can leave the collections alone.
2. Press **Numpad 0** to switch between the camera and a free view. Without a number pad, choose **View → Cameras → Active Camera**. Drag with the middle mouse button to orbit, hold **Shift** while dragging to pan, and scroll to zoom.
3. To save a new image, press **F12** to render it, then choose **Image → Save As**.

Save a working copy before editing. Several scenes share the `Base_Site` collection, so moving a wall in one scene can move it in the others.

| Scene | Where it appears | Spaces used | Spaces left for parking |
| --- | --- | ---: | ---: |
| 00 Base Site | Site and parking comparison | 0 | 148 |
| 01 Food Truck | Slide 6 | 4 | 144 |
| 02 Semi Permanent | Slide 7 | 4 | 144 |
| 03 Stop Grab and Go | Two-space pilot, slide 3 | 2 | 146 |
| 04 Weekend Pop-Up | Modular stalls, slides 2–3 | 4 | 144 |
| 05 Bike Clinic | Community service, slides 3 and 10 | 3 | 145 |
| 06 Permanent Storefront | Slide 8 | 5 | 143 |
| 07 Night Market | Slides 13–14 | 56 | 92 |

For the night market on slides 13 and 14, use **07 Night Market** in `GreenP_91_TPA.blend`. The **Large Events** scene in `GreenP_91_Concepts.blend` is an earlier design.

The other two files let you work with a smaller part of the project. `GreenP_91_Base.blend` contains just the site, and `GreenP_91_Popups.blend` focuses on the temporary setups.
