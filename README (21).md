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

## School days: day and night in every town

Every free-roam town has a school day (except **Admin HQ and Owner HQ**: no school, no clock and no bedtime there), and you do all of it by walking around: no pop-up choices. A clock in the top right shows the day and time, and in the normal-sky towns the sky changes from morning to sunset to a dark night with stars and a moon. (Space, underwater and the other special towns keep their own sky, but the clock and the school day still run.) Yellow rings on the ground mark the places you can walk into, and the ★ on your radar always shows where to go next.

1. **Morning (7:00 AM), at home:** you wake up next to your bed in your pajamas. Your house is your **checkpoint**: you start here, and if you get knocked out or use *Back to checkpoint* you come back here.
   - Walk into your **closet** to get dressed.
   - Sit at the **kitchen table** to eat your cereal.
   - Walk out the **front door**. Mom won't let you leave in your pajamas or without breakfast!
2. **The school bus:** a yellow school bus waits at your town's bus stop. Walk in its door, walk down the aisle to the empty seat with the ⭐, and sit down. The bus drives to school while the world rolls past the windows. When it stops, walk out the door.
3. **Sunny Hills School:** every town's school bus goes to the same school. Walk into each class in order (the ★ shows the next one):
   - **Math, Science and History** are classrooms in the main building. The question is on the chalkboard. Walk onto mat **A**, **B** or **C** to answer. Right is an **A**, wrong is a **C**.
   - **Lunch** is in the cafeteria: walk up to the counter and grab a tray (pizza, salad or Mystery Meat).
   - **Art** is in the art room: same as a classroom, with mats for the answers.
   - **Gym** is on the field: run through the ring at every cone.
   - Arriving after a class starts is a tardy.
4. **After school (about 2:00 PM):** you get your report card and an allowance from Mom ($10, plus $10 for every A). Walk into the parked school bus, take your seat and ride back to your bus stop. Then it's **free time** until 8:00 PM: do jobs, ride, take the bus to other towns, anything you want.
5. **Skipping school:** if you never get on the bus, you skip school and get no allowance that day.
6. **Night (8:00 PM):** walk in your front door and get in **bed** before **9:30 PM**. If you're still out at 9:30, Mom carries you home and puts you to bed. (You can also sleep early during free time with the button at your bed.)
7. **Next day:** you wake up at home again, and a new day starts.

**Special days.** Day 2 is always a special event day. After that, some days are normal, some are events and some are test days. The sign in front of the school and the clock say what today is.

| Day | What happens |
|---|---|
| 📝 **Test Day** | Math, Science and History each have a 3-question test. 3 right is an A, 2 is a B, 1 is a C, 0 is a D. |
| 🛌 **Pajama Day** | Everyone wears pajamas to school, even the teachers. You keep your PJs on and just grab your backpack from the closet. |
| 🎩 **Crazy Hat Day** | Everyone at school wears a silly hat (you too). |
| 🚩 **Field Day** | Gym is outside: grab all 8 flags around the school. Do it in 60 seconds for a gold ribbon (A), or slower for a B. |
| 🏃 **Marathon Day** | Gym is a marathon: run 2 laps around the whole school through every ring. |
| 🍕 **Pizza Party Day** | Every lunch tray is pizza, there are balloons, and Mom adds $20 to your allowance. |

Time runs while you play: getting ready and catching the bus takes about a minute, free time is about 3 minutes, and bedtime gives you about a minute and a half.

## Free roam: Maple Heights

**The Yes-or-No Question:** every time you start the story or a town from the title screen (or join a friend online), you get a random yes-or-no question from a big list of 30, never the same one twice in a row. Some are about animals, space, food or math, and one of them is the famous cereal question (milk goes in FIRST). Get it right and you win a free $1,000. Get it wrong and the cops send you straight to jail (it counts as a jail trip). From the story, a wrong answer sends you to the Maple Heights jail. (Taking the bus between towns doesn't ask.)

A whole neighborhood with streets, traffic, people on the sidewalks, shops, a park, a school and a skate park. **Main goal: save $1,000 and buy the Hyper Console at Pixel Palace.** Your cash, rides and golden cards are saved in the browser.

**Jobs** (colored letters on the radar). Jobs pay normal amounts from Maple Heights to Planet Frostiatune. **The God Map pays 3x**, **Admin HQ pays 2,000,000,000,000,000,000x** and **Owner HQ pays 6,000,000,000,000,000,000x**. Money shows with commas so the giant numbers are easy to read:

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Pizza Rush (P) | Slice Palace | Deliver 3 pizzas to the right houses before they go cold | $15+ a pizza |
| Lawn Pro (L) | Oak St | Mow all the tall grass in a back yard | up to $80 |
| Skate Jam (S) | Skate park | Big air off the ramps for 60 seconds | up to $200 |
| Kart Race (R) | School, Main St | Drive through 10 rings around town | $60, gold $120 |
| Balloon War (B) | Maple Park | First to 7 water-balloon hits | $60 |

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
| Admin HQ | Mini Car, Hoverboard, Mini UFO, Magic Cloud | Mini Car |
| Owner HQ | Mini Car, Hoverboard, Mini UFO, Magic Cloud, Jet Bike | Mini Car |

If you don't own the race ride yet, you get a loaner for the race.

Mom says different things in every town (sunscreen warnings at the beach, "do not lick the rocks" on Mars, mittens on Frostiatune), and has a special line for each town once you buy its big prize.

## Free roam: Coral Cove

A beach town with palm trees, a boardwalk, a pier out over the water, a big wheel and a lighthouse. **Main goal: save $1,500 and buy the Mega Drone at Gadget Hut.** Once you own it, it follows you around in every town. Take the bus from the stop by your house (or by Mom in Maple Heights) to travel between towns. Your cash, rides, gear and hats come with you; each town has its own goal and its own treasure.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Ice Cream Rush (I) | Cone Zone | Deliver 3 ice cream cones before they melt | $15+ a cone |
| Beach Cleanup (C) | Coral Beach | Pick up all 24 pieces of litter | up to $100 |
| Skate Bowl Jam (S) | Skate Bowl | Big air off the ramps for 60 seconds | up to $200 |
| Coast Race (R) | Ocean Dr | Drive through 9 rings around town | $60, gold $120 |
| Splash Battle (B) | Palm Plaza | First to 7 water-balloon hits | $60 |

**Shops:** Sea Snacks (snacks), Surf & Wheels (rides), Tee Shack (new hoodie, clears Trouble) and Gadget Hut (the Mega Drone and a grab bag). **Golden shells:** 20 hidden around town, including on the end of the pier and up in the air above the yellow ramps.

## Free roam: Atlantis (underwater)

A whole town at the bottom of the sea: dome houses, mini-sub traffic, divers, kelp, coral, fish, jellyfish, a whale swimming overhead, a shipwreck (the S.S. Soggy) and a volcano vent. Everyone wears a diving helmet, and gravity is low, so your jumps float way higher.  **Main goal: save $2,000 and buy the Pet Shark at Fin Friends.** Once you own it, your shark swims next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Pearl Post (P) | Pearl Post | Deliver 3 parcels to dome houses | $15+ a parcel |
| Kelp Trim (K) | Kelp Forest | Trim all 24 overgrown kelp tufts | up to $100 |
| Ramp Jam (S) | Ramp Reef | Big floaty air off the ramps for 60 seconds | up to $200 |
| Reef Race (R) | Anchor Ave | Drive through 9 rings around town | $60, gold $120 |
| Bubble Battle (B) | Coral Garden | First to 7 hits | $60 |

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
| Noodle Dash (N) | Noodle Bar | Deliver 3 bowls of noodles to apartments before they get cold | $15+ a bowl |
| Graffiti Wash (G) | Neon Square | Scrub every paint splat off the square | up to $100 |
| Skate Plaza (S) | Skate Plaza | Big air off the ramps for 60 seconds | up to $200 |
| Street Race (R) | Avenue A | Drive the Mini Car through every yellow ring across the city | $60, gold $120 |
| Park Splash (B) | City Park | Water balloon fight, first to 7 hits | $60 |

Shops are on the shopping street next to your home: **Corner Deli** (snacks), **City Cycles** (city rides, including the Hoverboard and the Mini Car) and **Drip Store** (hoodies and hats). **Golden tokens:** 20 hidden around the city, including by the statue and above the yellow ramps on Avenue A and Harbor St. Traffic rules apply here too, and taxis do not stop for kids.

## Free roam: Moon Base (in space)

A moon base in outer space, with stars, the Earth and a ringed planet in the sky. Gravity is very low, so your jumps float way up, and everyone wears a space helmet. There are dome habitats, moon rover traffic, astronauts, a rocket on the Launch Pad that blasts off every 45 seconds, a crashed UFO (with an alien who waves at you), a Big Dish, a Solar Farm and Crater Park. **Main goal: save $3,000 and buy the Robot Buddy at Robo Works.** Once you own it, your robot rolls along next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Moon Mail (P) | Rocket Way | Deliver 3 space parcels to moon habitats | $15+ a parcel |
| Solar Sweep (D) | Solar Farm | Sweep every pile of moon dust | up to $100 |
| Crater Jump (S) | Crater Park | Big floaty air off the crater ramps for 60 seconds | up to $200 |
| Rover Rally (R) | Orbit Ave | Drive the Moon Rover through every yellow ring | $60, gold $120 |
| Goo Battle (B) | Alien Garden | Goo balloon fight, first to 7 hits | $60 |

Shops are next to your home dome: **Space Snacks**, **Rover Rentals** (Hoverboard, Moon Rover, Mini UFO) and **Suit Shop** (hoodies and hats). **Golden stars:** 20 hidden around the base, including above Crater Park and above the yellow ramps on Rocket Way and Comet St.

## Free roam: Mars Colony (the red planet)

A colony on Mars, with red dust everywhere, a peachy sky and two tiny moons. Gravity is low, so your jumps go high, and everyone wears a space helmet. There are dome habitats, rover traffic, colonists, Mount Olympus Jr. (a little volcano that puffs red smoke), spinning dust devils, a Crystal Field, Red Canyon, Red Rock Park with an ice geyser, and the Old Lander where Rover 1 waves hello. **Main goal: save $3,500 and buy Blorp, the Alien Pet, at Alien Pets.** Once you own Blorp, the squishy three-eyed alien bounces along next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Rock Post (P) | Red Rock Ave | Deliver 3 parcels to Mars habitats before a dust storm | $15+ a parcel |
| Crystal Pick (C) | Crystal Field | Pick every glowing crystal | up to $100 |
| Canyon Jump (S) | Red Canyon | Big air off the canyon ramps for 60 seconds | up to $200 |
| Dune Rally (R) | Red Rock Ave | Drive the Dune Buggy through every yellow ring | $60, gold $120 |
| Dust Ball Fight (B) | Red Rock Park | Dust ball fight, first to 7 hits | $60 |

Shops are next to your home dome: **Red Rock Cafe**, **Dune Rides** (Dune Buggy, Moon Rover, and the new Jet Bike, the fastest ride on Mars) and **Suit Shop** (hoodies and hats). **Golden gems:** 20 hidden around the colony, including above Red Canyon and above the yellow ramps.

## Free roam: Planet Frostiatune (the ice planet)

An ice planet covered in snow, with snowflakes falling, colorful auroras in the sky, a big ringed planet and icy mountains all around. Gravity is a bit low, and everyone wears a space helmet. There are igloo domes, snow cars, snowy pine trees, the crystal Ice Castle, the Frozen Lake, Ice Hills, a Crystal Cave where Glim the snow alien waves at you, and Mr. Freeze-A-Lot, a giant snowman who waves too.  **Main goal: save $4,000 and adopt Fluffles the Baby Yeti at Yeti Rescue.** Once Fluffles is yours, the fluffy baby yeti waddles along next to you in every town.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Cocoa Delivery (P) | Igloo Ave | Deliver 3 cups of hot cocoa before they freeze | $15+ a cup |
| Snow Shovel (S) | Snow Field | Shovel every snow pile | up to $100 |
| Ice Jump (J) | Ice Hills | Big air off the icy ramps for 60 seconds | up to $200 |
| Snowmobile Race (R) | Igloo Ave | Drive the Snowmobile through every yellow ring | $60, gold $120 |
| Snowball Fight (B) | Frozen Lake | Snowball fight, first to 7 hits | $60 |

Shops are next to your home igloo: **Cocoa Corner**, **Snow Rides** (Hoverboard, Moon Rover, and the new Snowmobile, the fastest ride on Frostiatune) and **Parka Shop** (hoodies and hats). **Golden snowflakes:** 20 hidden around the planet, including above Ice Hills and inside the Crystal Cave.

## Secret: The God Map

The God Map is locked until you **beat every other town**, which means buying the big prize in all seven: the Hyper Console, Mega Drone, Pet Shark, Jetpack, Robot Buddy, Alien Pet and Baby Yeti. The title screen shows how many you have (for example "🔒 The God Map (2 of 7 towns beaten)"), and clicking it tells you which towns are left. Once it is open you can pick it on the title screen or take the bus there.

It is a golden kingdom in the clouds with a peach sky, a giant rainbow and floating islands. Gravity is very low. There is the Golden Palace with a spinning sun on top, the Rainbow Bridge where the Sky Guardian waves, Thunder Tower that crackles with lightning, the Cloud Garden with a beam of light, the Rainbow Ramps and the Star Field. People up here wear golden halos. **Main goal: save $1,000,000 and buy the Golden Wings at the Wish Shop.** The wings show up on your back in every town, make you jump higher and let you glide down slowly.

| Job | Where | What you do | Pay |
| --- | --- | --- | --- |
| Sky Post (P) | Golden Ave | Deliver 3 golden scrolls to the cloud homes | $45+ a scroll, 3x pay |
| Star Polish (S) | Star Field | Polish every fallen star | up to $300, 3x pay |
| Rainbow Jump (J) | Rainbow Ramps | Big floaty air for 60 seconds | up to $600, 3x pay |
| Cloud Race (R) | Golden Ave | Ride the Magic Cloud through every yellow ring | $180, gold $360, 3x pay |
| Cloud Puff Fight (B) | Cloud Garden | Cloud puff fight, first to 7 hits | $180, 3x pay |

Shops: **Ambrosia Cafe**, **Cloud Rides** (Hoverboard, Mini UFO and the new Magic Cloud, the fastest ride in the game) and **Robe Shop**. **Golden feathers:** 20 hidden around the kingdom.

## Secret: Admin HQ and Owner HQ

Two VIP maps with secret codes. The codes are not written in this README on purpose: ask the owner.

**Nobody else can see these maps.** For everyone without a code, the Admin HQ and Owner HQ buttons are hidden on the home screen, and the maps don't appear on the bus or in the panels.

**To get in:** on the home screen, click **🔑 Have a code?** and type your code. (You can also type it in the code box in the pause menu.) After that, the browser on that computer remembers it, and the button goes away:
- With an **Admin code**, you see both buttons on the home screen, but Owner HQ stays locked.
- With the **Owner code**, you can go into both maps.

**Hackers can't get in.** The game never saves the code itself or a plain "I am the owner" note. It only saves a scrambled key made from the code you typed, and checks that key every time. Typing "owner" into the saved game by hand does nothing.

- **Admin HQ** opens with an **Admin code or the Owner code**.
- **Owner HQ** opens with the **Owner code only**. An Admin code there says "That is an Admin code" and only opens Admin HQ.

**Admin HQ jobs pay 2,000,000,000,000,000,000 times the normal amount** (for example $30,000,000,000,000,000,000 a pizza). **Owner HQ pays 3 times that: 6,000,000,000,000,000,000x** ($90,000,000,000,000,000,000 a pizza).

**Admin HQ:** Admin Tower with a giant spinning gem, the Badge Shop, the Admin Control Room, the Money Vault, the VIP Lounge, Stunt Ramps, the Coin Field and 20 golden keys. **Main goal: the Admin Badge ($100,000,000,000,000,000,000)**, a golden badge you wear on your chest in every town.

**Owner HQ** has better stuff: Owner Tower with a giant spinning crown and spotlights, a **giant golden statue of you**, a **pool**, the Royal Vault with the **Owner's Throne**, the Royal Ballroom, the Diamond Field, the Jet Bike at Owner Rides, and the **Owner Panel**. **Main goal: the Owner Crown ($1,000,000,000,000,000,000,000)**, worn on your head in every town.

| Admin Panel (Admin HQ) | Owner Panel (Owner HQ) |
| --- | --- |
| 💸 Money Rain: +$1,000,000,000,000,000,000 | 👑 Owner Mega Rain: +$2,000,000,000,000,000,000,000 |
| 🚀 Super speed and super jumps (60 s) | 💸 Money Rain: +$1,000,000,000,000,000,000 |
| 🎆 Fireworks party | 🛵 Unlock EVERY ride for free |
| 🚓 Clean my record | ⚙️ Max out all gear upgrades |
| 🏠 Teleport home | 🦖 Giant mode: on/off switch that stays on |
| 🔒 Log out on this device | 🚀 Super speed and super jumps: on/off switch that stays on |
| | 🎆 MEGA fireworks show |
| | 🚓 Clean my record, 🏠 Teleport home, 🔒 Log out |

### Your own panel (bottom left of the screen)

Anyone who has entered a code gets their own panel button in the bottom left, just above the radar, in every town. Click it or press **P** to open it. **Only the owner hands out the codes, so the only way to get a panel is to enter the code for Admin HQ or Owner HQ.**

Powers are switches: turn them on and they **stay on**, even after you close the game, until you turn them off. They are saved in that browser.

| 🛡️ Admin panel (better than the Admin HQ panel) | 👑 Owner panel (the most powerful thing in the game) |
| --- | --- |
| 🚀 Super speed, 🦘 super jumps | Everything the Admin panel has, but stronger (4x speed, much higher jumps) |
| ❤️ Infinite hearts | ⚡ HYPER speed (6x faster) |
| 😇 No tickets, no trouble, no jail | 🌙 Moon gravity (super floaty), 🦖 Giant mode (twice as giant) |
| 💸 Money Rain: +$10,000,000,000,000,000,000 | 💰 Money fountain: +$2,000,000,000,000,000,000,000 every second |
| Teleport home or to any map you have unlocked | ⏰ Freeze the clock |
| 🚓 Clean my record, 🔒 Log out | 👑 ULTRA Money Rain: +$2,000,000,000,000,000,000,000,000 |
| | 🛵 Unlock every ride, gear upgrade and hat |
| | 🎓 Finish school with straight A's, skip to morning, free time or night |
| | 🎉 Make today any special day (Pajama, Crazy Hat, Field, Marathon, Pizza Party or Test Day) |
| | Teleport to school or ANY map, even the God Map before you've beaten every town |

The wrong-answer jail from the yes-or-no question still happens even with "no jail" on. Rules are rules!

Numbers this big are past what a web browser can count exactly, so very small amounts (like a $25 key) may not show up once you have trillions of trillions.

This is a fun lock for a game, not real security: someone who knows how to read a web page's code could get around it.

### The crown on the tower: make your panel 3x stronger

Owner Tower (in Owner HQ) has a giant crown on top. Admin Tower (in Admin HQ) has a giant gem. There are no stairs, no elevator, no door and no jump pad. The **only way up is your own jump**: jump high enough to get over the top of the tower, steer onto it, and touch the prize.

- **How high can you jump?** A normal jump or super jumps alone are not enough. The Owner can make it with **super jumps plus moon gravity** switched on in the Owner Panel. Once you have grabbed the crown, your jumps are 3x, so super jumps alone are enough.
- **Steering in the air:** jump next to the tower. Once you are above the top, walk forward to float over it. You can land on the roof. To get down, walk off the edge.
- **Each grab makes your panel 3x stronger:**
  - **Money powers stack:** x3 after the first grab, x9 after the second, x27 after the third, and so on. This covers the Money Fountain, Money Rain, ULTRA Money Rain, and the Mega Rain on the map panel.
  - **Speed, jumps and giant mode** become 3x. They stay at 3x after more grabs, because faster than that sends you flying through walls.
- **It comes back 1 minute** after you grab it. Jump up and grab it again for another 3x.

The crown only works for the Owner, and the gem only works for Admins. Your panel shows how many times you've grabbed it. It also has a **Crown Power / Gem Power** switch to turn the boost off and on.

### Settings: switch your pets on or off

Pause the game (**Menu** or **Esc**) and use **⚙️ Settings: your pets** to switch each pet or gadget you own on or off: the Pet Shark, Baby Yeti, Blorp the alien, the Robot buddy, the Drone and the Jetpack. Your choice is saved. (Switching off the Jetpack only hides it; you still jump high.) The Owner and Admin panels have the same switches.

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
