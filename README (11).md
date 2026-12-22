# Saturday Morning Grind 3D

A cartoon 3D comedy browser game for ages 10 and up, with three ways to play:

- **Story (first person):** get to Jordan's house for the big co-op raid. You get there in three missions: pull off your video game bank heist, sneak out past Mom (and her rainbow belt and slipper), and cross the street.
- **Free roam (third person):** seven towns to explore. **Maple Heights** is a neighborhood: save $1,000 for the Hyper Console. **Coral Cove** is a beach town with a pier, a big wheel and a lighthouse: save $1,500 for the Mega Drone. **Atlantis** is completely underwater: save $2,000 for a Pet Shark. **Skyline City** is a big city with skyscrapers, taxis and a monorail: save $2,500 for a Jetpack. **Moon Base** is in outer space: save $3,000 for a Robot Buddy. **Mars Colony** is on the red planet: save $3,500 for Blorp, an Alien Pet. **Planet Frostiatune** is an ice planet: save $4,000 to adopt Fluffles, a Baby Yeti. Beat all seven and the secret **God Map** unlocks. A bus stop by your house goes between them.
- **Online:** explore any town with up to 3 friends, each on your own computer or tablet.

There are ten endings to find. All the "crime" is cartoon mischief: knocked-over mailboxes, water balloons and getting grounded. There's no violence.

## Play

Open `index.html` in a browser. No build step: it's a single HTML file that loads three.js from a CDN. Online play uses PeerJS (MIT license), which is included in the file.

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
| F / click | Throw a water balloon (Balloon War and Splash Battle jobs) |
| G | Hide or show the goal box (or click its – / + button) |

On phones: stick to move, drag to look, and on-screen Use, Jump, Sneak, Run, Ride, Map, Throw and Backpedal buttons. On a ride, the stick's up and down is gas and brake, and left and right steers.

**Full screen:** click **⛶ Full screen** on the title screen or at the top of the game, or press **O**. Press **O** again, click **Exit full screen**, or press Esc to go back.

**Game controllers** (PS5 DualSense, Xbox or any standard gamepad, plugged into or paired with the computer): left stick moves, right stick looks, Cross / A jumps and picks menu buttons, Square / X uses and talks, Circle / B hops on your ride, Triangle / Y opens the map, R1 or R2 throws, L1, L2 or L3 runs, Options opens the menu. The D-pad moves around menus. When you use a controller, the on-screen hints switch to controller buttons, so a shop shows **□ Square** instead of **E**.

## Free roam: Maple Heights

**The Cereal Question:** every time you start the story or a town from the title screen, you're asked: milk first or cereal first? The answer is **MILK**, and you get a free $1,000. Pick cereal and the cops send you straight to jail (it counts as a jail trip). From the story, cereal sends you to the Maple Heights jail. (Taking the bus between towns doesn't ask.)

A whole neighborhood with streets, traffic, people on the sidewalks, shops, a park, a school and a skate park. **Main goal: save $1,000 and buy the Hyper Console at Pixel Palace.** Your cash, rides and golden cards are saved in the browser.

**Jobs** (colored letters on the radar). Every job in every town pays 200,000,000 times the normal amount, and money shows with commas so the giant numbers are easy to read:

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Pizza Rush (P) | Slice Palace | Deliver 3 pizzas to the right houses before they go cold | $3,000,000,000+ a pizza, 200,000,000x pay |
| Lawn Pro (L) | Oak St | Mow all the tall grass in a back yard | up to $16,000,000,000, 200,000,000x pay |
| Skate Jam (S) | Skate park | Big air off the ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Kart Race (R) | School, Main St | Drive through 10 rings around town | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Balloon War (B) | Maple Park | First to 7 water-balloon hits | $12,000,000,000, 200,000,000x pay |

**Shops:** Wheelz sells four rides: a skateboard ($40), a BMX bike ($120), a Turbo Scooter ($180) and a go-kart ($300). Snack Shack sells a Fizz Rocket soda (super speed) and Hop-Pop candy (super jumps). Hoodie Swap sells a new hoodie color, which also clears your Trouble stars. Pixel Palace has the Hyper Console and a claw machine.

**Golden cards:** 20 are hidden around town ($25 each, $200 bonus for all 20). Some float in the air above the ramps.

**Trouble stars:** knock over mailboxes, trash cans or hydrants, or bump into people with your ride, and you get Trouble. One star brings the Hall Monitor, two brings the Neighborhood Watch golf cart, and three brings Mom in her minivan. Outrun them until they lose you, or buy a new hoodie. If they catch you, you're grounded: you're sent home and lose 20% of your cash. Nobody gives you a job while you have Trouble stars.

Mom and Jordan hang out in town too. Talk to them for tips.

## Traffic rules: tickets, jail, hearts and your ride license

These rules apply in every town. You start with 3 hearts (shown next to your cash, along with your tickets).

- **Crash into a car:** 1 ticket.
- **Hit a pedestrian on a ride:** the worst offense. 2 tickets, a Trouble star, and you lose a heart right away.
- **Too many tickets:** at 6 tickets on Easy (5 on Normal, 4 on Hard), the officer takes you to the jail cell at the town's police station. You sit there for 20 seconds on Easy (30 on Normal, 45 on Hard): no rides, no jobs and no warping to friends. Then you're free with a clean record. Tickets never cost money.
- **Too many crashes:** every 4 crashes on Easy (3 on Normal, 2 on Hard) costs a heart.
- **Third pedestrian:** the Traffic Judge revokes your ride license for 2 minutes (no rides, no races) and sends you to jail.
- **Out of hearts:** an ambulance takes you home, you pay a hospital bill of 30% of your cash, and you get 3 fresh hearts.

**Police stations:** every town has one, marked 🚓 on the map, with a jail cell next to it. Talk to the officer out front and answer a **Road Safety Quiz** question. Get it right and one ticket is torn up (one question every 20 seconds).

**Kid Prison:** go to jail 3 times and the third time you go to Sunny Hills Kid Prison instead: 45 seconds on Easy (60 on Normal, 90 on Hard) in a fenced yard with a guard tower. Mop up the puddles in the yard: each one takes 5 seconds off. When you get out, your tickets and jail count start over.

Tickets and hearts carry over when you take the bus. They reset when you go back to the title screen.

## Rides in each town

Each town's ride shop sells rides that fit that town. You keep every ride you buy, but a ride only works in the towns it fits. In the other towns it stays parked.

| Town | Rides | Race ride |
| --- | --- | --- |
| Maple Heights | Skateboard ($40), BMX bike ($120), Turbo Scooter ($180), Go-kart ($300) | Go-kart |
| Coral Cove | Roller Skates ($60), Skateboard ($40), BMX bike ($120), Dune Buggy ($400) | Dune Buggy |
| Atlantis | Sea Turtle ($250), Sea Scooter ($350), Mini Sub ($600) | Mini Sub |
| Skyline City | Turbo Scooter ($180), BMX bike ($120), Hoverboard ($260), Mini Car ($650) | Mini Car |
| Moon Base | Hoverboard ($260), Moon Rover ($500), Mini UFO ($750) | Moon Rover |
| Mars Colony | Dune Buggy ($400), Moon Rover ($500), Jet Bike ($800, new) | Dune Buggy |
| Planet Frostiatune | Hoverboard ($260), Moon Rover ($500), Snowmobile ($850, new) | Snowmobile |
| The God Map | Hoverboard ($260), Mini UFO ($750), Magic Cloud ($1,200, new) | Magic Cloud |
| Admin & Owner HQ | Mini Car, Hoverboard, Mini UFO, Magic Cloud | Mini Car |

If you don't own the race ride yet, you get a loaner for the race.

Mom says different things in every town (sunscreen warnings at the beach, "do not lick the rocks" on Mars, mittens on Frostiatune), and has a special line for each town once you buy its big prize.

## Free roam: Coral Cove

A beach town with palm trees, a boardwalk, a pier out over the water, a big wheel and a lighthouse. **Main goal: save $1,500 and buy the Mega Drone at Gadget Hut.** Once you own it, it follows you around in every town. Take the bus from the stop by your house (or by Mom in Maple Heights) to travel between towns. Your cash, rides, gear and hats come with you; each town has its own goal and its own treasure.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Ice Cream Rush (I) | Cone Zone | Deliver 3 ice cream cones before they melt | $3,000,000,000+ a cone, 200,000,000x pay |
| Beach Cleanup (C) | Coral Beach | Pick up all 24 pieces of litter | up to $20,000,000,000, 200,000,000x pay |
| Skate Bowl Jam (S) | Skate Bowl | Big air off the ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Coast Race (R) | Ocean Dr | Drive through 9 rings around town | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Splash Battle (B) | Palm Plaza | First to 7 water-balloon hits | $12,000,000,000, 200,000,000x pay |

**Shops:** Sea Snacks (snacks), Surf & Wheels (rides), Tee Shack (new hoodie, clears Trouble) and Gadget Hut (the Mega Drone and a grab bag). **Golden shells:** 20 hidden around town, including on the end of the pier and up in the air above the yellow ramps.

## Free roam: Atlantis (underwater)

A whole town at the bottom of the sea: dome houses, mini-sub traffic, divers, kelp, coral, fish, jellyfish, a whale swimming overhead, a shipwreck (the S.S. Soggy) and a volcano vent. Everyone wears a diving helmet, and gravity is low, so your jumps float way higher. **Every job pays 200,000,000 times as much here (like every town).** **Main goal: save $2,000 and buy the Pet Shark at Fin Friends.** Once you own it, your shark swims next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Pearl Post (P) | Pearl Post | Deliver 3 parcels to dome houses | $3,000,000,000+ a parcel, 200,000,000x pay |
| Kelp Trim (K) | Kelp Forest | Trim all 24 overgrown kelp tufts | up to $20,000,000,000, 200,000,000x pay |
| Ramp Jam (S) | Ramp Reef | Big floaty air off the ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Reef Race (R) | Anchor Ave | Drive through 9 rings around town | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Bubble Battle (B) | Coral Garden | First to 7 hits | $12,000,000,000, 200,000,000x pay |

**Gear Lab** (where the snack shop would be) sells upgrades instead of snacks. Each has 3 levels ($60, $150, $300), they last forever, and they work in every town:

| Gear | What it does |
| --- | --- |
| Speed Sneakers | Run faster |
| Spring Boots | Jump higher |
| Treasure Magnet | Grab golden treasures from farther away |
| Turbo Engine | Every ride goes faster |

**Fin & Wheel** sells underwater rides: the Sea Turtle, the Sea Scooter and the Mini Sub, all extra fast underwater. **Shell Boutique** sells hats and shades: Red Cap ($25), Cool Shades ($40), Propeller Beanie ($80), Shark Fin Hat ($100), Pirate Hat ($120), Wizard Hat ($180) and Gold Crown ($250). You can swap or take off hats you own at the hoodie shop in any town, and your online friends see your hat. **Golden pearls:** 20 hidden around town, including in front of the shipwreck and the volcano and up above the yellow ramps.

## Free roam: Skyline City

A big city laid out in blocks: skyscrapers, apartment towers, yellow taxis, traffic lights, a monorail train circling Neon Square (with a gold statue in the middle), Skyline Stadium, a construction site with a turning crane, and City Park with a pond. You live in an apartment tower on the west side; the bus stop is right outside. **Main goal: save $2,500 and buy the Jetpack at Sky High Tech** (the glass tower with the big screen). Once you own it, you wear it in every town and every jump gets a big boost with flames.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Noodle Dash (N) | Noodle Bar | Deliver 3 bowls of noodles to apartments before they get cold | $3,000,000,000+ a bowl, 200,000,000x pay |
| Graffiti Wash (G) | Neon Square | Scrub every paint splat off the square | up to $20,000,000,000, 200,000,000x pay |
| Skate Plaza (S) | Skate Plaza | Big air off the ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Street Race (R) | Avenue A | Drive the Mini Car through every yellow ring across the city | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Park Splash (B) | City Park | Water balloon fight, first to 7 hits | $12,000,000,000, 200,000,000x pay |

Shops are on the shopping street next to your home: **Corner Deli** (snacks), **City Cycles** (city rides, including the Hoverboard and the Mini Car) and **Drip Store** (hoodies and hats). **Golden tokens:** 20 hidden around the city, including by the statue and above the yellow ramps on Avenue A and Harbor St. Traffic rules apply here too, and taxis do not stop for kids.

## Free roam: Moon Base (in space)

A moon base in outer space, with stars, the Earth and a ringed planet in the sky. Gravity is very low, so your jumps float way up, and everyone wears a space helmet. There are dome habitats, moon rover traffic, astronauts, a rocket on the Launch Pad that blasts off every 45 seconds, a crashed UFO (with an alien who waves at you), a Big Dish, a Solar Farm and Crater Park. **Main goal: save $3,000 and buy the Robot Buddy at Robo Works.** Once you own it, your robot rolls along next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Moon Mail (P) | Rocket Way | Deliver 3 space parcels to moon habitats | $3,000,000,000+ a parcel, 200,000,000x pay |
| Solar Sweep (D) | Solar Farm | Sweep every pile of moon dust | up to $20,000,000,000, 200,000,000x pay |
| Crater Jump (S) | Crater Park | Big floaty air off the crater ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Rover Rally (R) | Orbit Ave | Drive the Moon Rover through every yellow ring | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Goo Battle (B) | Alien Garden | Goo balloon fight, first to 7 hits | $12,000,000,000, 200,000,000x pay |

Shops are next to your home dome: **Space Snacks**, **Rover Rentals** (Hoverboard, Moon Rover, Mini UFO) and **Suit Shop** (hoodies and hats). **Golden stars:** 20 hidden around the base, including above Crater Park and above the yellow ramps on Rocket Way and Comet St.

## Free roam: Mars Colony (the red planet)

A colony on Mars, with red dust everywhere, a peachy sky and two tiny moons. Gravity is low, so your jumps go high, and everyone wears a space helmet. There are dome habitats, rover traffic, colonists, Mount Olympus Jr. (a little volcano that puffs red smoke), spinning dust devils, a Crystal Field, Red Canyon, Red Rock Park with an ice geyser, and the Old Lander where Rover 1 waves hello. **Main goal: save $3,500 and buy Blorp, the Alien Pet, at Alien Pets.** Once you own Blorp, the squishy three-eyed alien bounces along next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Rock Post (P) | Red Rock Ave | Deliver 3 parcels to Mars habitats before a dust storm | $3,000,000,000+ a parcel, 200,000,000x pay |
| Crystal Pick (C) | Crystal Field | Pick every glowing crystal | up to $20,000,000,000, 200,000,000x pay |
| Canyon Jump (S) | Red Canyon | Big air off the canyon ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Dune Rally (R) | Red Rock Ave | Drive the Dune Buggy through every yellow ring | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Dust Ball Fight (B) | Red Rock Park | Dust ball fight, first to 7 hits | $12,000,000,000, 200,000,000x pay |

Shops are next to your home dome: **Red Rock Cafe**, **Dune Rides** (Dune Buggy, Moon Rover, and the new Jet Bike, the fastest ride on Mars) and **Suit Shop** (hoodies and hats). **Golden gems:** 20 hidden around the colony, including above Red Canyon and above the yellow ramps.

## Free roam: Planet Frostiatune (the ice planet)

An ice planet covered in snow, with snowflakes falling, colorful auroras in the sky, a big ringed planet and icy mountains all around. Gravity is a bit low, and everyone wears a space helmet. There are igloo domes, snow cars, snowy pine trees, the crystal Ice Castle, the Frozen Lake, Ice Hills, a Crystal Cave where Glim the snow alien waves at you, and Mr. Freeze-A-Lot, a giant snowman who waves too. **Every job pays 200,000,000 times as much here (like every town).** **Main goal: save $4,000 and adopt Fluffles the Baby Yeti at Yeti Rescue.** Once Fluffles is yours, the fluffy baby yeti waddles along next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Cocoa Delivery (P) | Igloo Ave | Deliver 3 cups of hot cocoa before they freeze | $3,000,000,000+ a cup, 200,000,000x pay |
| Snow Shovel (S) | Snow Field | Shovel every snow pile | up to $20,000,000,000, 200,000,000x pay |
| Ice Jump (J) | Ice Hills | Big air off the icy ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Snowmobile Race (R) | Igloo Ave | Drive the Snowmobile through every yellow ring | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Snowball Fight (B) | Frozen Lake | Snowball fight, first to 7 hits | $12,000,000,000, 200,000,000x pay |

Shops are next to your home igloo: **Cocoa Corner**, **Snow Rides** (Hoverboard, Moon Rover, and the new Snowmobile, the fastest ride on Frostiatune) and **Parka Shop** (hoodies and hats). **Golden snowflakes:** 20 hidden around the planet, including above Ice Hills and inside the Crystal Cave.

## Secret: The God Map

The God Map is locked until you **beat every other town**, which means buying the big prize in all seven: the Hyper Console, Mega Drone, Pet Shark, Jetpack, Robot Buddy, Alien Pet and Baby Yeti. The title screen shows how many you have (for example "🔒 The God Map (2 of 7 towns beaten)"), and clicking it tells you which towns are left. Once it is open you can pick it on the title screen or take the bus there.

It is a golden kingdom in the clouds with a peach sky, a giant rainbow and floating islands. Gravity is very low. There is the Golden Palace with a spinning sun on top, the Rainbow Bridge where the Sky Guardian waves, Thunder Tower that crackles with lightning, the Cloud Garden with a beam of light, the Rainbow Ramps and the Star Field. People up here wear golden halos. **Main goal: save $1,000,000 and buy the Golden Wings at the Wish Shop.** The wings show up on your back in every town, make you jump higher and let you glide down slowly.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Sky Post (P) | Golden Ave | Deliver 3 golden scrolls to the cloud homes | $3,000,000,000+ a scroll, 200,000,000x pay |
| Star Polish (S) | Star Field | Polish every fallen star | up to $20,000,000,000, 200,000,000x pay |
| Rainbow Jump (J) | Rainbow Ramps | Big floaty air for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Cloud Race (R) | Golden Ave | Ride the Magic Cloud through every yellow ring | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Cloud Puff Fight (B) | Cloud Garden | Cloud puff fight, first to 7 hits | $12,000,000,000, 200,000,000x pay |

Shops: **Ambrosia Cafe**, **Cloud Rides** (Hoverboard, Mini UFO and the new Magic Cloud, the fastest ride in the game) and **Robe Shop**. **Golden feathers:** 20 hidden around the kingdom.

## Secret: Admin & Owner HQ

A VIP map that only the **Owner** and **Admins** can get into. On the title screen, click **🔑 Admin & Owner HQ** and type the secret code (you can also type it in the code box in the pause menu). The codes are not written anywhere in this README on purpose: ask the owner. Once a code works, that browser remembers it, and the map shows up on the title screen, on the bus and in online games.

What's there: **Owner Tower** (the tallest building in the game, with a giant spinning crown and spotlights), a red carpet into the **Crown Shop**, the **Admin Control Room**, the **Money Vault** with the Owner's Throne, the **VIP Lounge** with a disco ball, **Stunt Ramps**, the **Coin Field**, limos, VIPs in sunglasses and 20 golden keys to find. **Main goal: save $10,000,000,000 for the Owner Crown**, which you wear on your head in every town.

**The Admin Panel** (press E at the red panel in front of the Control Room):

- 💸 Money Rain: +$1,000,000,000
- 👑 Owner Mega Rain: +$100,000,000,000 (**Owner only**)
- 🚀 Super speed and super jumps for 60 seconds
- 🎆 Fireworks party
- 🚓 Clean my record (tickets and jail trips)
- 🏠 Teleport home
- 🔒 Log out on this device (you need the code again to get back in)

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| VIP Delivery (P) | Owner Ave | Deliver 3 golden pizzas to the VIP houses | $3,000,000,000+ a pizza, 200,000,000x pay |
| Coin Count (C) | Coin Field | Pick up every pile of gold coins | up to $20,000,000,000, 200,000,000x pay |
| Stunt Jam (J) | Stunt Ramps | Big air off the ramps for 60 seconds | up to $40,000,000,000, 200,000,000x pay |
| Boss Race (R) | Owner Ave | Drive the Mini Car through every yellow ring | $12,000,000,000, gold $24,000,000,000, 200,000,000x pay |
| Confetti Fight (B) | VIP Lounge | Confetti balloon fight, first to 7 hits | $12,000,000,000, 200,000,000x pay |

This is a fun lock for a game, not real security: someone who knows how to read a web page's code could get around it.

## Online: play with friends

Explore Maple Heights, Coral Cove, Atlantis, Skyline City, Moon Base, Mars Colony or Planet Frostiatune together, each on your own computer or tablet. Up to 4 players.

1. Everyone opens the game website.
2. One player clicks **Play online with a friend**, types their name, picks a town, and clicks **Host and get a code**. A 4-letter code appears, for example `K7QM`.
3. Friends click **Play online with a friend**, type their name and the code, and click **Join game**.

**Tips:** the host should keep the game open on the code screen until friends are in. If the host switches apps or the screen locks, the game now reconnects by itself when you come back, and a joining friend tries 3 times before giving up. In online games, everyone spawns in first and then gets the cereal question.

Everyone sees each other walking and riding around with name tags, and friends show up as colored dots on the radar and the map. Everyone keeps their own cash, jobs and saves. You get a message when a friend finishes a job, finds a treasure or takes the bus. Pause the game and press **Go to my friend** to warp next to a friend. While the host is playing, the code is shown in the info box, so more friends can still join. If the host quits, everyone else keeps playing on their own.

Players connect straight to each other. The free PeerJS service (peerjs.com) only helps them find each other with the code. Some school or office networks block this kind of connection. If joining keeps saying "Still trying…", try a home network.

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
8. Mom Is a Gamer (tell Mom the truth instead of offering the gummy)
9. Bird Buddy (share your cookie crumbs with the pigeon)
10. Legend of Maple Heights (buy the Hyper Console in free roam)

## Difficulty

Pick Easy, Normal or Hard on the title screen or in the pause menu. In free roam it changes job timers, traffic speed, how fast the chasers are and how well the balloon rivals aim. In the story it changes how fast Mom runs, how many slipper hits you can take, how long she lasts, how wide the green zone is when you crack the vault, how lightly Mom sleeps, how fast the cars drive, and the par times.

To escape the chase, run to the closet in the living room (follow the yellow arrow), outlast Mom until she runs out of breath, or press B to backpedal when she's close.

Found endings and your last checkpoint are saved in the browser.
