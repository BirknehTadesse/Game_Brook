# Saturday Morning Grind 3D

A cartoon 3D comedy browser game for ages 10 and up, with two ways to play:

- **Story (first person):** get to Jordan's house for the big co-op raid. You get there in three missions: pull off your video game bank heist, sneak out past Mom (and her rainbow belt and slipper), and cross the street.
- **Free roam: Maple Heights (third person):** an open neighborhood to explore. Do odd jobs, buy rides, race, find golden cards, and save up $1,000 for the Hyper Console.

There are eight endings to find. All the "crime" is cartoon mischief: knocked-over mailboxes, water balloons and getting grounded. There's no violence.

## Play

Open `index.html` in a browser. No build step: it's a single HTML file that loads three.js from a CDN.

## Controls

| Input | Action |
| --- | --- |
| WASD / arrow keys | Move |
| Shift | Sprint |
| Mouse (click the game first) | Look |
| E / Space | Use, talk, crack locks |
| 1–3 | Pick a dialogue choice |
| Space | Jump |
| C (hold) | Crouch and sneak quietly |
| B | Backpedal (during the chase) |
| P / Esc | Pause menu (checkpoints) |
| Q | Hop on or off your ride (free roam) |
| M | Town map (free roam) |
| F / click | Throw a water balloon (Balloon War job) |

On phones: stick to move, drag to look, and on-screen Use, Jump, Sneak, Run, Ride, Map, Throw and Backpedal buttons. On a ride, the stick's up and down is gas and brake, and left and right steers.

## Free roam: Maple Heights

A whole neighborhood with streets, traffic, people on the sidewalks, shops, a park, a school and a skate park. **Main goal: save $1,000 and buy the Hyper Console at Pixel Palace.** Your cash, rides and golden cards are saved in the browser.

**Jobs** (colored letters on the radar):

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Pizza Rush (P) | Slice Palace | Deliver 3 pizzas to the right houses before they go cold | $15 per pizza, faster tips, +$20 bonus |
| Lawn Pro (L) | Oak St | Mow all the tall grass in a back yard | $40 + time bonus |
| Skate Jam (S) | Skate park | Big air off the ramps for 60 seconds | up to $200 |
| Kart Race (R) | School, Main St | Drive through 10 rings around town | $60, $120 for a gold time |
| Balloon War (B) | Maple Park | First to 7 water-balloon hits | $60 |

**Shops:** Wheelz sells a skateboard ($40), a BMX bike ($120) and a go-kart ($300). Snack Shack sells a Fizz Rocket soda (super speed) and Hop-Pop candy (super jumps). Hoodie Swap sells a new hoodie color, which also clears your Trouble stars. Pixel Palace has the Hyper Console and a claw machine.

**Golden cards:** 20 are hidden around town ($25 each, $200 bonus for all 20). Some float in the air above the ramps.

**Trouble stars:** knock over mailboxes, trash cans or hydrants, or bump into people with your ride, and you get Trouble. One star brings the Hall Monitor, two brings the Neighborhood Watch golf cart, and three brings Mom in her minivan. Outrun them until they lose you, or buy a new hoodie. If they catch you, you're grounded: you're sent home and lose 20% of your cash. Nobody gives you a job while you have Trouble stars.

Mom and Jordan hang out in town too. Talk to them for tips.

## 2 Players: Kart Race

Race a friend on the same screen. On the title screen, choose **2 Players: Kart Race**. The screen splits in two: Player 1 (red) on the left, Player 2 (blue) on the right. On a tall screen the halves stack top and bottom.

| | Player 1 (red) | Player 2 (blue) |
|---|---|---|
| Keyboard | W gas · S brake/reverse · A/D steer | ↑ gas · ↓ brake/reverse · ←/→ steer |
| Touch | left stick | right stick |

- Drive through the 8 gold rings around Maple Heights in order. The white ring is the finish line.
- Before the race, choose 1, 2 or 3 laps, and turn town traffic on or off.
- Yellow turbo pads (with red arrows) give a speed boost. Road ramps send you flying. Hitting a car spins you out for a moment.
- After the race, **Rematch** keeps a running score between the two players.

## Online: race a friend

Race a friend who is on **their own computer or tablet**. Both of you open the game website.

1. One player clicks **Online: race a friend**, picks laps and traffic, then clicks **Host and get a code**. A 4-letter code appears, for example `K7QM`.
2. The other player clicks **Online: race a friend**, types the code under **Join a friend**, and clicks **Join race**.
3. The race starts on both screens. The host drives the red kart and the friend drives the blue kart.

- Drive with W A S D or the arrow keys. On a tablet, use the stick.
- After the race, both players press **Rematch** to race again. The score keeps count.
- Players connect straight to each other. The free PeerJS service (peerjs.com) only helps them find each other with the code.
- Some school or office networks block this kind of connection. If joining keeps saying "Still trying…", try a home network.

## Missions

1. **The Heist**: crack the vault, survive Mom's chase (hide in the closet, outlast her, or backpedal), trick her with a "health gummy," and answer Jordan's call.
2. **Sneak Out**: Mom is asleep on the couch. Grab your sneakers and the house key, then get out the front door without filling the noise meter. Crouch to stay quiet, avoid the dark squeaky floorboards, jump over LEGO, and dodge the robot vacuum.
3. **Street Run**: roadwork blocks the sidewalk. Cross the road between cars, jump the median and the hedges, dodge the sprinklers, and get to Jordan's house.

Every mission hides 5 cookies ($10 each). Finishing a mission pays a cash reward ($100, $150, $250). Earn up to 3 stars per mission: one for finishing, one for all 5 cookies, one for beating the par time. Beating a mission unlocks the next one on the title screen.

The HUD always shows the main goal and your progress, and a radar minimap in the corner shows your objective (yellow), Mom (pink) and the cars (red).

## Endings

1. Model Citizen
2. Belt & Slipper
3. Houston, We Have a House
4. Cardboard Crime Spree
5. Sun Roast
6. The Pigeon Won
7. Co-op Saturday
8. Legend of Maple Heights (buy the Hyper Console in free roam)

## Difficulty

Pick Easy, Normal or Hard on the title screen or in the pause menu. In free roam it changes job timers, traffic speed, how fast the chasers are and how well the balloon rivals aim. In the story it changes how fast Mom runs, how many slipper hits you can take, how long she lasts, how wide the green zone is when you crack the vault, how lightly Mom sleeps, how fast the cars drive, and the par times.

To escape the chase, run to the closet in the living room (follow the yellow arrow), outlast Mom until she runs out of breath, or press B to backpedal when she's close.

Found endings and your last checkpoint are saved in the browser.
