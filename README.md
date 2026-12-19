# Choco Run

A 3D endless runner game that runs in the browser, on phones and computers. A fiery Lava Monster chases you across candy fields through five worlds, day and night. Swipe to change lanes, jump and slide. Pick your route where the field splits left and right, find your way through pitch-black dark zones with your lamp, cross bridges and race through tunnels. Collect coins and chocolate, grab power-ups (jetpack, magnet, shield, super sneakers, double score), unlock characters and buy upgrades.

You run on green grass fields instead of roads: mowed grass with rows of daisies marking the three lanes and leafy hedges along the edges. All the coins, chocolate, obstacles and power-ups are on the fields. The field changes with each world: green grass in Candy Meadow, golden dry grass in Chocolate Canyon, snow in Frosty Peaks, glowing teal grass in Midnight Carnival and burnt grass with glowing embers in Fudge Volcano.

## Play

Open `index.html` in a browser, or turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch, root folder).

## Controls

- Swipe left / right: change lane
- Swipe up: jump
- Swipe down: slide
- Tap: slow down for 3 seconds (the monster catches up)
- Double tap: speed up for 3 seconds
- Triple tap: fly for up to 12 seconds (then wings recharge for 15 seconds)
- Four taps: open your parachute and land slowly

When you fly, the Lava Monster spreads its lava wings and flies after you, using fire jets under its feet. It can only fly while you do. Every 10–16 seconds it lunges forward to grab you. If you trip over anything during a lunge, it catches you.
- 💡 Lamp button: light up the road at night and in dark zones
- 🦨 Spray button: skunk spray scares the Lava Monster away for 12 seconds (recharges in 25 seconds)
- Keyboard: arrow keys or WASD, Space to jump, Q to slow down, E to speed up, L for the lamp, K for skunk spray, F to fly, G to land, P to pause

## Forks in the road

Some forks split the field into 2 or 3 separate fields that never join again. Each one has its own sign (Coin Trail, Shortcut +300 or Power Path) and runs into its own tunnel through Choco Mountain, so once you pick one there is no turning back. Change lanes before the fork to choose your road.

Sometimes the road splits into two separate paths around an island. Swipe left or right before the split to choose: one side is the Coin Path, full of coins, and the other is a Shortcut with more obstacles and 300 bonus points. The signs at the split tell you which is which.

At three-way forks, stay in a lane to choose your route: left for the Coin Trail, straight for 150 bonus points, right for the Power Path.

## Dark zones

When you see the DARK ZONE cave, turn on your lamp. Inside it is completely dark, and without the lamp you cannot see the road or the obstacles. Watch out for glowing eyes in the dark.

Built with [Three.js](https://threejs.org/) (r128, loaded from cdnjs).
