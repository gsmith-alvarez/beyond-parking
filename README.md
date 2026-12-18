# Beyond Parking · Pitch deck and Blender guide

[Open the 14-slide deck](https://gsmith-alvarez.github.io/beyond-parking/) · [Download for offline use](https://github.com/gsmith-alvarez/beyond-parking/raw/refs/heads/main/index.html) · [Deck references and report notes](REFERENCES.md)

**What can a parking space offer someone who isn’t parking?** Beyond Parking explores temporary services at Green P Carpark 91 near Jane Station. The deck starts with a two-space pop-up, compares three ways to run a business on site, then shows how the same idea could grow into a one-evening market.

The team tested a temporary pop-up at York University. The Carpark 91 scenes are **design proposals**, not photographs of that pilot or completed installations.

## Walk through the deck

Use landscape mode. Tap **Next** to advance or the grid icon to jump to a slide. For an offline presentation, open the downloaded `index.html` in a WebGL-capable browser.

| Slide | What to look for | What to try |
| --- | --- | --- |
| 01 · Carpark 91 | How Jane Station, the two parking areas and the proposed vendor space relate. | Locate the west edge facing Armadale Avenue. |
| 02 · Our purpose | “We want to create spaces that serve not just vehicles, but the people in the community.” | Use this as the project’s opening statement. |
| 03 · Temporary pop-ups | The smallest test is a two-space stand. A weekend pop-up and bike clinic show how the service can change. | Compare the setups with ordinary parking. |
| 04 · Business opportunity | Why a vendor might serve people already passing through the site. | Consider which customer trip the vendor could save. |
| 05 · Reaching customers | Examples of how a proposed Green P notification might work. | Tap a business type to change the sample alert. |
| 06 · Food truck | A mobile business using four spaces. | Rotate the truck and switch to **Parking only**. |
| 07 · Semi-permanent kiosk | A seasonal counter on the same four-space footprint. | Compare the serving side with the truck. |
| 08 · Permanent storefront | A five-space café as a separate long-term option. | Rotate the model to inspect the seating and entrance. |
| 09 · Service options | Six uses compared by the number of spaces they need. | Use this board for a side-by-side figure in a report. |
| 10 · Vendor packages | Community, Standard and Promoted describe service and marketing, not building types. | Select a package to see its example. |
| 11 · Booking calculator | Illustrative temporary booking costs. | Hold the space count constant and vary time, days or locations. |
| 12 · The case for TPA | Historical parking revenue and a municipal permit precedent. | Open the two cited reports before comparing the figures. |
| 13 · Night market | A temporary event in the east parking area. | Choose a view, then drag the **Day / night** divider. |
| 14 · Scaling up | How 24 portable tents and three food trucks could fit for one evening. | Note the 92 spaces still available and the return to 148 after teardown. |

## Find the right Blender scene

[Download the four editable Blender files](https://github.com/gsmith-alvarez/beyond-parking/releases/download/handoff-v1/Beyond-Parking-Blender.zip) · [Download the deck figures without Blender](https://github.com/gsmith-alvarez/beyond-parking/releases/download/handoff-v1/Beyond-Parking-Figures.zip)

1. Extract the ZIP. Open **`GreenP_91_TPA.blend`** in Blender 5.3.1. This is the deck master. It opens on the night market.
2. In the **Scene** selector at the top right, switch to **00 Base Site**. Change scenes rather than turning individual collections on and off. Each scene already pairs the design with the correct parked cars and camera.
3. Press **Numpad 0** to toggle the active camera, or choose **View → Cameras → Active Camera**. Orbit with the middle mouse button, pan with Shift + middle mouse, and scroll to zoom.
4. For a new still, use **F12**, then **Image → Save As**. To edit, save a working copy first. The scenes share the `Base_Site` collection, so changing it can affect several views.

| Master scene | Use in the deck | Spaces in use by the concept | Parking left |
| --- | --- | ---: | ---: |
| 00 Base Site | Site and parking comparison | 0 | 148 |
| 01 Food Truck | Slide 6 | 4 | 144 |
| 02 Semi Permanent | Slide 7 | 4 | 144 |
| 03 Stop Grab and Go | Two-space pilot, slide 3 | 2 | 146 |
| 04 Weekend Pop-Up | Modular stalls, slides 2–3 | 4 | 144 |
| 05 Bike Clinic | Community service, slides 3 and 10 | 3 | 145 |
| 06 Permanent Storefront | Slide 8 | 5 | 143 |
| 07 Night Market | Slides 13–14 | 56 | 92 |

The other files are supporting studies: `GreenP_91_Base.blend` isolates the site, `GreenP_91_Popups.blend` focuses on temporary services and `GreenP_91_Concepts.blend` preserves earlier alternatives. **Use the master’s scene 07 for the final market**, not the earlier Large Events study.

## Using the work in a report

For a short visual sequence, use **slide 1** for the site, **slide 3** for the proposed trial, **slide 9** for the alternatives and **slide 14** for the temporary event. The [figure index and team report cross-reference](REFERENCES.md) give the filenames, relevant report sections and the differences between the campus evidence and the deck’s assumptions.
