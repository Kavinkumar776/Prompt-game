# Chronobound · Last District 3D

Last District 3D is a browser game built with HTML, CSS, and JavaScript. Outlast 19 AI rivals in a shrinking safe zone or explore the city in Free Roam. Collect weapons, drive cars, escape the police, and control the camera with a mouse or touchscreen.

[Quick start](#quick-start) · [Controls](#controls) · [Original prompts](#original-prompts) · [Combined prompt](#combined-prompt)

## Quick start

1. Download the repository and extract the ZIP.
2. Open `index.html` in a modern browser. If you have the original standalone download, open `Chronobound-3D.html` instead. Both filenames refer to the same game.
3. Choose **Match location** to pick a city, then select **Play solo** or **Free roam**.

The game runs locally without an installation or server. The playable streets are fictional. **Satellite view** shows the selected region using an embedded globe and can load additional imagery from NASA when you have an internet connection.

## Game modes

| Mode | What to do |
| --- | --- |
| **Solo Royale** | Start with a pistol and face 19 computer opponents. Walk over loot to collect it. Follow the blue arrow to stay inside the shrinking safe zone and be the last survivor. |
| **Free Roam** | Hunt three bosses marked with gold crowns for a $1,500 bonus. Spend your earnings on weapons and gear, drive around town, or meet Maya for a rooftop date and a musical memory game. A police hit or arrest ends the run. |

**In your first match**, walk straight ahead to pick up the Pulse SMG. Press **Z** to track a rival in front of you, then hold **Enter** to fire. Press **Z** again to look around freely.

## Controls

| Action | Keyboard or mouse |
| --- | --- |
| Walk forward or run | Press **W** or hold it to run |
| Move left, backward, or right | **A**, **S**, **D** |
| Rotate the camera | Drag across the street or hold **Q** or **E** |
| Follow the cursor | Double-click the street, then move the mouse. Click once to stop. |
| Face north | **N** |
| Toggle scope | **Z** |
| Shoot | **Enter** or hold for continuous fire |
| Switch weapons | **1** pistol, **2** Pulse SMG, **3** Ion rifle |
| Reload, dash, or heal | **R**, **Space**, **H** |
| Enter or leave a nearby car | **C** |
| Open the shop | **B** |
| Meet Maya in Free Roam | **L** |
| Open the city map or satellite view | **M** or **V** |
| Switch between 3D and overhead views | **P** |
| Pause | **Esc** |

**Touch controls.** Move with the left stick. Swipe the street to rotate the camera without firing. Tap **Scope** to aim and hold the right stick to shoot.

## How it works

- **Rendering.** WebGL 2 draws the city on supported devices. A Canvas 2D renderer handles the fallback. The graphics menu offers Auto, Sharp, and Fast modes.
- **Camera.** JavaScript smooths horizontal and vertical movement, slows turns near the target angle, and brings the camera closer when a wall blocks the view.
- **Audio.** The Web Audio API generates game music and sound effects. Use Settings to adjust the volume.
- **Packaging.** The HTML file contains the styles, scripts, art, fonts, and bundled asset notices. The game is single-player.

## Original prompts

The project began as a time travel story and became a 3D city shooter. The prompts below preserve the original wording in chronological order. The image request is included where it occurred. Later decisions replaced earlier ones, particularly the switch from **S** to **Enter** for shooting and the removal of time travel.

<details>
<summary><strong>Prompts 1–5 · The story, open world, and companion</strong></summary>

**1. The first story idea**

> role:act as a game developer css,html,javascript
>
> task:create a time travel game
>
> content:the user can travel past,present,future with selected date ,year,day,time and travel all the countries in the world and for time travelling to past go to stone age people and introduce the how to make fire easily, travelling to present meet the current people talk about past timeline and see what changes in a present, time tavelling to future go and collect the important solution and information and go to present timeline and implement the future solution and informations and make more money. show the real viualization of a all the countries in a real time viualization and apply a creative colours and effect for the game ,it is story game
>
> constraints:game music is important,high graphics,no more bugs,include advanced gaming concepts

**2. Open world, police and rewards**

> i changed my little content of my game the user will do to different countries in a open world and shoot the ennemy or a people after shooting the people the government of a country try to catch and shoot him,he ha the ability to time travell one country to another country and there also kill the rich people and ennemy then go to the another country and earn more money buying weapons and more gajets ,after the country shoot him the game will over and start from fresh begining

**3. Open world reference**

> take reference as gta 6 but time travell different countries in open world

**4. A companion**

> add a girlfriend for user to love and make some fun with her

**5. A travel limit**

> set a button for time travel and set a minimal limit 3 times per attempt

</details>

<details>
<summary><strong>Prompts 6–12 · Animation, controls, and maps</strong></summary>

**6. 2D animation**

> give a clear 2d animation

**7. Pace**

> do little faster

**8. Image editing request**

> Remove the background from this image. Keep all foreground subjects unchanged and fully intact, with clean, smooth edges. Make the background transparent.

**9. Movement controls**

> desingming game in 2d rotatable open world game with control of for moving and runnning press w button,for moving backward press s button ,for moving rigth side press d button , for moving left side press a button

**10. First shooting and scope keys**

> keep the shooting control for press s button and scoping the enemy press button z

**11. Travel shortcut**

> keep the t button for time travel for different countries

**12. Travel animation and satellite maps**

> during time travel show animation and go to different countries and show that country real time satellite location and places

</details>

<details>
<summary><strong>Prompts 13–17 · The 3D game and camera refinements</strong></summary>

**13. 3D view and Enter to fire**

> ok now i wand a 3d animation and while i am moving and shooting i want  rotated screen and update the shooting button s to enter button  take a free fire as reference

**14. Removing time travel**

> take the reference as free fire game and remove the time travell concept

**15. Animation clarity**

> ok make it as clear animation

**16. Camera movement without firing**

> when double tap and move the curson it should move not shoot and clear the blurness and clear the environment while moving and rotating

**17. Smoother rotation**

> make the smooth rotation and clear the rought rotation

</details>

## Combined prompt

This reusable prompt combines the final design decisions with the features in the playable game. The original requests above show how the design changed.

```text
Act as a game developer. Build an original single-player browser game
called Chronobound · Last District 3D using HTML, CSS, and JavaScript.
Deliver one playable HTML file with embedded assets and simple controls.

Use GTA 6 as a reference for open city exploration and Free Fire as a
reference for battle royale pacing and third-person aiming. Create
original characters, streets, artwork, and music.
Let the player choose a city before starting. Build a fictional district
with roads, buildings, traffic, streetlights, and places to explore.
Include a separate satellite map for the real region. Keep the game
playable offline when online imagery is unavailable. Remove time travel,
portals, travel limits, and the T shortcut.

Include two game modes.

1. Solo Royale
   Let the player face 19 AI opponents. Place weapons, armor, cash,
   and med kits around the district. Shrink the safe zone over time,
   guide the player back with an arrow, and reward the last survivor.

2. Free Roam
   Let the player drive cars, hunt bosses, earn money, and buy weapons
   and gadgets. Add police pursuits with a wanted level. End the run
   if the police hit or arrest the player. Allow a fresh start.
   Include Maya, the player's girlfriend, as a companion for drives,
   conversations, rooftop dates, and a musical memory game.

Use a rotating third-person 3D camera and an optional overhead view.
Press W to walk forward and hold it to run. Use S to move backward,
A and D to move sideways, and Q and E to rotate. Use Z to toggle
the scope, Enter to shoot, R to reload, and Space to dash.

Let players rotate the camera while running or firing. Dragging the
street or moving the cursor after a double-click must never fire a
shot. A single click should stop cursor tracking. On touchscreens,
use the left stick to move, swipe to look, and use the right stick
to fire.

Ease into turns and slow down smoothly when the player stops or
changes direction. Keep the camera clear of walls. Keep the streets,
rivals, and pickups sharp during movement. Animate running, aiming,
reloading, and shooting. Add music, sound effects, a minimap, health,
ammo, and settings for volume and graphics quality.

Test the controls with a keyboard, mouse, and touch input. Check fast
turns, direction changes, aiming near walls, running while firing,
victory, defeat, and restarting with a fresh loadout.
```
