# Game-design-projects
This is where I will store all of my game data and progress.

DAYMARK · GAME PLAN

# Daymark - Core Loop

> This note is the foundation of the game. Read it before building or suggesting anything. If a feature does not make this loop better, it does not go in the game. Full detail lives in `Daymark - Design Doc`.

## The game in one sentence

Defend a lighthouse through a stormy night: burn and shoot the creatures climbing out of the sea, keep the lamp fueled with oil, and survive until dawn.

## The core loop (one night = one round, about 4 minutes; 5 nights make a run)

1. **FIGHT** - Creatures come out of the sea and climb the cliffs and the tower. Burn them with the spotlight that rolls around the balcony rail, and shoot them off the walls from the balcony.
2. **FUEL** - The spotlight and lamp burn oil. When oil runs low, fire the signal gun on the balcony to call a supply ship, light its way in, run down to the harbor, and carry a barrel back up to the generator.
3. **UPGRADE** - At dawn, three pieces of salvage wash up and the team votes on 1, then the next, harder night starts.

The key tension: everything strong costs oil, and getting more oil means leaving the tower.

## Win and lose

- **Win the night:** the lamp is still lit at dawn.
- **Lose the run:** creatures reach the lamp room and put out the light.

## What the player sees in the first 60 seconds

1. Spawn on the lighthouse balcony at dusk. One line: "Keep the light on. Burn what climbs."
2. A creature climbs the wall below. The player shoots it and it falls to the ground below.
3. A glowing arrow points to the spotlight on the balcony rail. The player sweeps it and burns a creature on the wall or the cliff.
4. The oil gauge drops. A prompt says "Fire the signal gun to call a ship." If a new player cannot do this without reading anything else, the start is too complicated.

## Version 1 - build ONLY this

- One lighthouse on one cliff, with lamp room, balcony, stairs and a harbor below
- Spotlight on a carriage that rolls around the balcony rail, with two modes: Sweep (wide, reveals, slows, cheap) and Focus (narrow, burns, costly)
- Lantern (everyone, short range), one gun (the Keeper's Rifle) and a Flare Pistol as a tool (2 flares that light an area)
- Two enemies: the Crawler, climbing fixed lanes on the tower, and from night 2 the Shade, which climbs the same lanes and shows only in light (added Dec 15, 2026). Light marks its outline for everyone for 5 s, and rain splashes off it (added Dec 16, 2026)
- Oil gauge, signal gun on the balcony to call a ship, barrel carry from the harbor
- 5 nights of about 4 minutes that get harder (changed Dec 16, 2026), with Salvage at the 4 dawns between them (team votes on 1 of 3 pieces, 20 pieces in the version 1 pool; Salvage replaced the 8 dawn cards, notes updated Dec 15, 2026)
- Works solo and with up to 4 players
- Two difficulties, Easy and Normal, picked at the boat; a grade for each night (S, A, B, C) and an end-of-run report with personal bests (added Dec 16, 2026, Nicholas; Design Doc section 17)
- Pings: one button puts a marker where you aim, or tags the spotlight, a barrel or the generator (added Dec 16, 2026, Nicholas)
- Lore letters found in the lobby and reread at the Logs desk in the Seamen's Bethel (added Dec 15, 2026; lobby and story only, it changes nothing in a night)

## Not in version 1 (do not build yet)

- Other enemy types (Leaper, Smasher, Spitter) and bosses
- More guns, traps, cliff floodlights
- Storm modifiers, other lighthouses, coins and the rifle workbench, gun wraps and crates
- Shop, pets, skins, Robux items, leaderboards, daily rewards
- The Hard and Nightmare difficulties (added Dec 16, 2026; after version 1 has been playtested)

## Rules for adding anything later

Before adding a feature, it must pass all three: 1. Does it make FIGHT, FUEL or UPGRADE more fun? 2. Can a new player understand it in 10 seconds? 3. Have real players tested version 1 and asked for something like it? If any answer is no, do not add it. Fix the loop instead of adding to it.

## Style

Realistic (changed Dec 14, 2026; see `Daymark - Model References`): real proportions, PBR textures, muted colors (grays, dark blues, weathered whites, rusty reds), real Roblox materials, realistic lighting, heavy fog, rain and lightning. The warm yellow light is the only bright color. Creatures are thin and tall, hard to see in fog. No blood: creatures burst into mist.

# Daymark - Game Plan

> Read `Daymark - Core Loop` first, then `Daymark - Design Doc`. That note wins if anything here disagrees with it. Before building, check this plan against every note in `Knowledge/Tizzy Playbook` and `Tizzy Rules/`, and list any rule it breaks under "Tizzy Rules check" at the bottom.

## Pitch

Defend a lighthouse through a stormy night. Burn and shoot the creatures climbing out of the sea, keep the lamp fueled with oil from supply ships, and survive until dawn.

## Who it's for

- Players 16+ at launch (Roblox shows new games only to age-checked 16+ players until they pass evaluation).
- Fans of co-op "survive the night" games.
- Phones first: big buttons, readable fog, light aim assist.

## Session flow

1. Join, spawn on the balcony at dusk.
2. Play nights back to back (about 4 minutes each) until the light goes out or the team sees the dawn after night 5.
3. Dawn between nights: three pieces of salvage wash up and the team votes on 1 (Salvage tab). Target first session: 5 nights, about 21 minutes, with 4 salvage votes (Nicholas, Dec 16, 2026; check it in the first playtest).

## Version 1 systems (only these)

See `Daymark - Design Doc` for detail.

| System | What it does |
| --- | --- |
| Spotlight | Rolls around the balcony rail on a carriage. Sweep mode (wide, cheap) and Focus mode (narrow, burns, costly) |
| Lantern + Keeper's Rifle + Flare Pistol | Lantern: short range burn. Rifle: the main gun, headshots. Flare pistol: 2 flares that light areas and reveal Shades |
| Signal gun | Bolted to the balcony rail on the harbor side. Calls the supply ship, one at a time |
| Crawlers | Rise from glowing landing zones, climb 8 fixed lanes up the tower |
| Shades | From night 2: climb the same lanes, visible only in light. Any light marks the outline for every keeper for 5 s, and rain splashes off them in the dark (added Dec 16, 2026) |
| Lamp health | Creatures that reach the lamp drain it; zero ends the run |
| Oil | Drains with use; call a ship, run to the harbor, carry a barrel back |
| Salvage | At dawn, 3 random pieces wash up and the team votes on 1. 20 pieces in version 1 (Salvage tab) |
| Night scaling | More creatures and zones each night; scales with player count |
| Difficulty | Easy and Normal, picked at the boat (added Dec 16, 2026). Hard and Nightmare after version 1, each a different game: smarter creatures, harder hits, less oil and flares, fewer helpers (Design Doc section 17) |
| Pings | One button puts a marker where you aim for the team, or tags the spotlight, an oil barrel or the generator (added Dec 16, 2026) |
| Run report and night grades | A grade (S, A, B, C) at each dawn, and an end screen tab with your headshot rate, oil per kill, lamp damage and fastest carry next to your bests (added Dec 16, 2026) |
| Letters and Logs | Lore letters found on Fish Street in the lobby, one more after each run, reread at the Logs desk inside the Seamen's Bethel. Story only (Lore tab) |

## Build order with playtest gates

Do not start a step until the one before it passes its test.

- ☐ **1. Grey box:** lighthouse, balcony, cliff, stairs, harbor, sea, fog. Test: runs smoothly on a phone.
- ☐ **2. Crawlers and shooting:** landing zones, climb lanes, rifle, flare pistol, lantern. Test: shooting a climber off the wall feels good.
- ☐ **3. Spotlight:** sweep and focus. Test: a new player finds and uses it without being told.
- ☐ **4. Oil and the ship run:** gauge, signal gun call, guiding, barrel carry. Test: the run feels tense, not like a chore.
- ☐ **5. One full night:** dusk, 3 waves, dawn, win and lose. Test: 5 people play; at least 3 want "one more night". A night lasts about 4 minutes and needs about one ship run.
- ☐ **6. Salvage, night scaling, the Shade and pings:** Test: in a 4 player test, keepers ping a spot or a barrel without being told. Players can name the piece of salvage the team picked and feel it next night. A full run of 5 nights lasts about 21 minutes. A new player finds a Shade from its outline or the rain on it and shoots it without being told how. Then add the night grades, the run report and Easy (multipliers on the tuned Normal). Test: players can say what grade a night got and why, and a new player wins Easy within their first few runs.
- ☐ **7. Art pass:** the realistic style in Model References (PBR textures, muted colors, R6 keepers with realistic clothing), lighting, rain, lightning. Test: screenshots look serious, not cartoony. Also build the lobby letters and the Logs desk in the Bethel here (Lore, World and Art and UI tabs). Test: a new player finds the first letter in the Bethel and opens Logs at the desk without being told.
- ☐ **8. First minute:** onboarding with no text walls. Test: a brand new player shoots a climber and uses the spotlight in the first 60 seconds.
- ☐ **9. Publish to 16+ and watch:** how many finish night 1, how many reach night 3 and how many see the dawn after night 5.

Only after step 9: pick ONE new feature from the LATER list, based on what players asked for, and run it through the three questions in the Core Loop note.

## Monetization (later, never power)

Beam colors, lighthouse skins, keeper outfits, a pet seagull. Add after players are staying, not before. Coins and rifle parts (the workbench, LATER) are earned by playing. Gun wraps (from coin crates) are bought with coins too. Robux items (added Dec 15, 2026, Design Doc section 8): Get Up (a paid revive, one per player per night), New Salvage (a team reroll at dawn), Double Coins (a game pass) and coin packs. No paid oil. Rifle parts and coin upgrades are real but capped upgrades: a headshot always kills, and a Crawler outside light always takes 3 body shots.

## Biggest risks and the plan for each

- **Crowded "survive the night" genre:** lead thumbnails and videos with the spotlight burning climbers off the tower.
- **One player hogs the spotlight:** everyone has a lantern and a rifle, and the rail is where most of the action is.
- **Dark fog on phones:** test brightness on a phone at every step.
- **Repetition:** random landing zones and salvage first, then night grades, personal bests and harder difficulties (added Dec 16, 2026); new enemies and lighthouses only after version 1 proves people come back.

## Tizzy Rules check

(Vault Claude: fill this in. For each rule in `Tizzy Rules/` and `Knowledge/Tizzy Playbook`, write pass, fail, or change needed.)

# Daymark - Lore

Made Dec 14, 2026, from Nicholas's idea: people attacked by Crawlers catch a disease, go through set symptoms and turn into Crawlers; the dead melt to liquid, rise as mist and come back when it rains; they fear light because the disease can only spread in the dark, so they attack the light.

> Updated Dec 14, 2026: every writer now has their own voice, most finds are full letters, diaries and logs, and the documents link to and contradict each other.
> 
> This tab is story only. It changes nothing about how the game plays.
> 
> Changed Dec 15, 2026 (Nicholas): the letters never wash up during a run. Players find them in the lobby, on Fish Street, and every letter they find is kept in their **Logs**, which they reread at the reading desk inside the Seamen's Bethel (changed Dec 16, 2026: a desk to walk up to, like the workbench). Where each one is found: **Where the letters are found**, below. The Logs screen: UI tab.

## The story in one paragraph

In 1923 a survey ship dredged up something alive from a trench at the bottom of the sea: a black, cold, faintly glowing silt. It is a living colony of tiny cells that can only grow in the dark. It got into one sailor through a cut on his hand, and two weeks later he walked into the harbor of Harrowmouth on all fours. Now the sickness is called **Tenebrosis**, and everyone on the coast calls it **the Damp**. The people it took are the Crawlers. When one dies it melts into dark water and rises as mist; when the rain comes down, the mist comes down with it and grows back into the same body. Light kills the colony, so the Crawlers hate it and climb toward it to put it out. Venn Rock lighthouse is the only big light between the trench and the town. If it goes dark on a stormy night, the fog and the Crawlers reach Harrowmouth. You are a volunteer keeper, rowed out at dusk to keep it lit until morning.

## The sickness

### Names

- **Tenebrosis:** the doctors' name, from Dr. Imogen Hale's first report.
- **The Damp:** what keepers and sailors call it, because the first sign is a wound that never dries. "He's got the Damp" means he's done for.
- **Tenebra pelagica:** the name Dr. Hale gave the living silt itself. Keepers just call it "the black."
- **Turned / gone to the water:** what people say about someone who has become a Crawler.

### What it is

One kind of thing, not a germ and a virus mixed together: a colony of tiny single cells that live packed together, like coral in a jelly. On its own it is a black, cold silt that glows a faint green-white, the same glow you see in the sea where Crawlers rise. - It lives only in total dark, deep under the sea, where it has never seen sunlight. - It makes its own cold light, which doesn't hurt it. Warm light (a flame, the lamp, the sun) breaks its cells open. That is the whole weakness. - It spreads through water: seawater, rain, the wet off a Crawler's skin. A splash in the eyes or the mouth, or the black getting into a cut, is enough, but only in the dark. In good light it dies on your skin before it can take hold.

### Why the dead come back (the rain cycle)

1. **Melting:** when a Crawler dies, the colony lets go of the body all at once. The body loses its shape and collapses into dark water.
2. **Mist:** in the cold air the colony doesn't die. It dries out into tiny hard seeds, lighter than dust, and they rise off the puddle as gray mist and drift into the fog. The fog over Venn Rock on a storm night is thick with them. That's why it smells of low tide.
3. **Rain:** rain gathers the seeds and brings them down into the sea and the rock pools, in the dark.
4. **Regrowing:** wet again and in the dark, the seeds wake and find each other. Each seed carries the shape of the body it came from, so together they grow it back: the same long arms, the same bent spine, even the scrap of coat still stuck in the barnacles. A storm night is never-ending because every one you kill is coming back on the next heavy rain.
5. **Burning, as far as anyone knows:** a Crawler burned to ash by the lamp's beam is cooked through, and Silas never saw one come back. Keepers say "Burn them if you can. Shoot them if you must." Dr. Hale was testing the ash after rain when her journal stops, so nobody can be sure.

### Why it attacks the light

The colony can't think, but it pulls toward one thing: dark places with people in them. Every lit window, lantern and lamp is a place it can't spread. So the turned go for light the way water goes downhill. They cover their faces in it, they hiss and shriek, but they keep climbing. If they put the light out, the dark is theirs, and so is everyone sitting in it.

### Why keepers don't turn

Keepers get grabbed and splashed all night. They don't catch the Damp because they never leave the light: the lantern is always lit in their hand, the lamp always turning over their heads. The Harbor Board's rule for keepers is lettered by hand over the oil room door (the room the game calls the generator room): **"Never let your lantern go out."** A keeper who is downed and lies in the dark too long is the one who should worry.

### The symptoms (Dr. Hale's stages)

| Stage | When | What it looks like |
| --- | --- | --- |
| 0. Taken in | The moment the black gets into a cut, eyes or mouth in the dark | Nothing yet. A cut that feels cold. |
| 1. The Damp | Hours 1 to 12 | The wound stays wet and won't dry or close. Cold to the touch. A raging thirst for salt water; fresh water tastes wrong. A smell of low tide on the breath. Still fully themselves. Strong light can still save them. |
| 2. The Shy | Hours 12 to 36 | Can't bear lamplight; eyes water and the pupils stay wide. Skin goes gray-green with dark wet patches. Hides in cellars and under beds. Fingernails thicken and curl. Sleeps in the bath. Talks less, and when they do, it's about the sea. |
| 3. The Bend | Hours 36 to 72 | The spine curves; walking upright hurts, so they move on all fours. Arms grow longer than legs. A crust like barnacles forms down the back. The voice goes, replaced by a wet clicking breath. Eyes fade to two pale points. They stop answering to their name. |
| 4. Gone to the water | After about 72 hours, always at night | They walk, then crawl, into the sea. They come back only with the others, in the dark, climbing. |

There is only one cure, and only in stage 1: keep them under strong, warm light day and night until the wound dries. Dr. Hale found it by chance when a patient left under the operating lamp all night woke up with a dry wound. After 12 hours, nothing works.

## Where it came from

- **The Kettle Deep:** a trench about 30 miles out past Venn Rock, so deep no light has ever reached the bottom. Fishermen always said the water over it was too cold and too quiet.
- **The survey steamer Calloway** dredged the bottom of the Kettle Deep in October 1923 for a new telegraph cable route. The dredge bucket came up full of black silt that glowed faintly in the hold at night.
- **Patient zero: Edwin Pruitt**, 19, deckhand. He cut his hand on the dredge bucket's edge while emptying it in the dark. He kept a diary; the last pages are among the lore items.

## The places

- **The coast:** a made-up stretch of the New England coast in the 1920s. Venn Rock is a town light, kept by the Harrowmouth Harbor Board with its own tender, the Halcyon, not by the national Lighthouse Service, which is why a few men in Harrowmouth could make such terrible choices about it.
- **Harrowmouth:** the mainland fishing town. The lobby pier is its old fishing pier, the last part of the harbor still lit. Most of the harbor district has been dark and empty since the Black Night.
- **Fish Street (added Dec 15, 2026):** the short waterfront street the lobby pier runs out from, the only stretch of the harbor with its lamps still lit. The Board barricaded both ends after the Black Night. On it: the Harbor Board office, the Seamen's Bethel (the sailors' mission, where crews wait by the stove), Doyle's Tackle (Pip's mother's shop since the family left Tanner Row), Abel's boathouse and the wharf where the Halcyon ties up. One old lamplighter walks it every dusk.
- **Harrowmouth Cottage Hospital:** where Dr. Hale treated the first cases and ran the light cure. Shut up now.
- **Venn Rock (renamed from Grey Point, Dec 15, 2026):** the rocky island and lighthouse between the Kettle Deep and Harrowmouth. **Why it has that name:** the light was built in 1851 and its first keeper, Josiah Venn, kept it for 38 years; the fishermen called the place "Venn's rock" long before the charts did, and the Harbor Board made it the official name when he died. His son kept it after him, then his grandson Silas. Silas and Abel grew up on the rock, which is where their boyhood signal comes from: three flashes from the lamp meant "come and get me". So when the Board chose to use the light as bait, it was the Venn family's own light, and Abel now rows strangers out to the place he was born. On a storm night it is the only big light the Crawlers can see from the deep, so they all go for it first. As long as it burns, they climb Venn Rock instead of crossing to the town.
- **The daymark:** the black and white stripes on the tower, painted so ships can see it by day. Since the outbreak, people in Harrowmouth look out at dawn to see the stripes. If the stripes are there and the lamp is still turning, the keepers made it. Keeper crews took the name "Daymark crews" from it.
- **The daymark at dawn in the game:** the win cutscene shows it from the town: Abel finds the stripes through his spyglass, a child shouts, he blows out the pier lantern (Moments section 15, added Dec 15, 2026).
- **The Kettle Deep:** never visited. The landing zones glow the same green-white as the silt, because that's the colony waking in the water.
- **Salvage Cove:** where the sea brings things in at dawn. Since the Black Night it brings in belongings from the drowned harbor district, from the Calloway, and from keepers.

## The people

- **Edwin Pruitt:** patient zero. A cheerful deckhand who wanted to buy his mother a house. First to turn.
- **Dr. Imogen Hale:** Harrowmouth's doctor. Named the sickness, wrote down the stages, found the light cure. Stayed in the hospital until the end of the Black Night. Her last notes are lore items. Nobody knows what happened to her.
- **Silas Venn:** the last full-time keeper of Venn Rock. Kept the light alone through the first winter. Caught the Damp in March 1924 when his lantern blew out on the harbor stairs, and logged his own symptoms while he kept the lamp lit. On his last night the light went out. Players will sometimes see a Crawler with a rusted lantern still hooked on its arm (story idea, not decided).
- **Abel Venn:** Silas's older brother, the old man in the oilskin on the lobby pier. Captain Calder brought him Silas's log the morning after the Black Night. He rows every Daymark crew out himself and has never once set foot on the island again. He still thinks the missed oil was his fault.
- **Gideon Marsh:** Superintendent of the Harrowmouth Harbor Board. Calm in public, cold in private. He chose to keep Venn Rock lit as bait instead of lighting the town, and held back the Halcyon's oil on March 15.
- **The Northgate Cable & Survey Company:** owned the Calloway. Paid for the new harbor wall. Wanted the Kettle Deep kept quiet and wanted samples of the black. Nobody knows why.
- **Captain Horace Dunmore:** master of the Calloway. Wrote "no injuries" in his log. His log stops after Nov 2.
- **Pip Doyle:** a ten-year-old from Tanner Row whose lamplighter dad went out on the Long Night. Saw the lighthouse "wink three times" on the Black Night.
- **Captain Ruth Calder:** captain of the supply ship Halcyon, which brings the oil barrels when keepers fire the signal gun. She talks to keepers over the wireless telephone. Brave, dry, tired. She won't tie up after dark longer than it takes to swing a barrel off.
- **The Harrowmouth Harbor Board:** runs the lights and pays the keepers. Its notices are on the lobby notice board.

## Timeline

| When | What happened |
| --- | --- |
| Oct 1923 | The Calloway dredges the Kettle Deep. Edwin Pruitt cuts his hand on the bucket at night. |
| Nov 2, 1923 | The Calloway docks at Harrowmouth. Pruitt is cold, thirsty and won't go below deck where the lamps are. |
| Nov 5, 1923 | Pruitt opens the hospital window and goes into the harbor at night on all fours. Two dock hands who tried to stop him fall sick. |
| Nov 10, 1923 | The Northgate Company privately asks the Harbor Board to keep the Kettle Deep out of any report. |
| Dec 1923 | Eleven cases. Dr. Hale names Tenebrosis, writes the stages and finds the light cure by chance. |
| Jan 10, 1924, the Long Night | A storm puts out the town's gas lamps for one night. Sixty people turn. The Board orders every lamp lit all night, every night. |
| Jan 30, 1924 | Marsh secretly sends Dr. Hale's jar to the Company, and writes that Venn Rock is cheaper than lighting the town. |
| Feb 1924 | Crawlers are seen climbing the Venn Rock tower for the first time. The light holds. Silas Venn writes that "they come with the rain." |
| Mar 15, 1924 | The Board holds the Halcyon in port to keep its oil for the town. Silas's lantern blows out on the harbor stairs and he catches the Damp. |
| Mar 16, 1924 | Abel tries to row two cans of oil out in a gale and turns back. |
| Mar 19, 1924, the Black Night | Venn Rock flashes three times and goes dark. The Crawlers cross to Harrowmouth. The harbor district is lost by morning. |
| Mar 20, 1924 | Captain Calder finds the tower empty and brings Abel the log. Dr. Hale's journal stops. |
| Spring 1924 | The Board relights Venn Rock and asks for volunteers: the Daymark crews. Abel Venn rows the first crew out. |
| Now | Another storm season. You are the newest Daymark crew. Abel hands you the oars. |

## The final reveal (the twist players earn)

For most of the game, players think the Crawlers are monsters from the sea. The documents slowly show three things, each worse than the last: 1. **They are people.** Edwin, the dock hands, the lamplighter from Tanner Row, the harbor district. The jersey with CALLOWAY on the cuff. 2. **Somebody let it happen.** The Company hid patient zero and took the jar. The Board knew Venn Rock was bait, held back the oil, and let one keeper hold the coast alone. 3. **The keeper on the wall.** Silas's unsent letter to Abel says "If you ever see a lantern out on the tower, it is not me any longer." The player realises the Crawler with the rusted lantern on its arm, the one they've been shooting off the wall, is the keeper they were sent to replace, and that Abel rows every crew out to keep his own brother away from the town, still believing it was his fault, never having read the papers that say it wasn't.

## Who writes, and how they sound

Updated Dec 14, 2026: every document is now written by hand in the English of the 1900s to 1920s, with real lighthouse and waterfront words of the time. The story is set on the New England coast, so it uses American words and dollars. Every writer still has their own voice, so a player can tell who wrote a page before reading the name, and each voice changes as things get worse.

| Writer | How they write | What they notice | How it changes |
| --- | --- | --- | --- |
| **Edwin Pruitt**, deckhand, 19 | Pencil, writes like he talks. Long sentences glued with "and", few commas, "aint", "ought to of", "on account of", "swell", "fella", "Ma" and "Pa". Spells by ear ("definately"). Signs "Eddie" with a little anchor, adds a P.S. about pie. | Food, pay, who was kind to him, the house with the green door. | Sentences shrink. He stops asking about home. Only water, cold and dark. New odd spellings creep in ("watter", "colld"). The last letter has no anchor and runs off the page. |
| **Dr. Imogen Hale**, Harrowmouth's doctor | Case notes in a busy physician's shorthand: "Pt.", "aet. 19", "Temp. 94.1°", Roman numerals, semicolons. Her letters are formal and exact ("I should be obliged", "I beg you will"). Her journal is dry and sharp. | Temperatures, wounds, timings, what the Board isn't saying. | Words get crossed out. Her hand gets faster and less tidy. Her last entry stops mid-sentence with the ink smeared. |
| **Silas Venn**, keeper of Venn Rock | Two kinds. The keeper's journal, in the plain style real keepers used: wind and weather first, "Lit up 4.52 p.m.", "Oil consumed 3 gals.", "Trimmed wicks", "Remarks". His private diary: a neat, patient hand, full of his late mother's sayings ("a light is a promise a man keeps in the dark"). | Wind, oil, tallies, his brother Abel. | Journal fields get skipped. Then lowercase, then no full stops, words repeated. He starts writing "we" instead of "I". The last page is all tally marks. |
| **Abel Venn**, Silas's brother, the pier keeper | Big, slow, careful letters. Plain and short, double negatives ("never no hand with lamps"), "when we was boys". Few commas. | Boats, oars, weather. Never feelings, except by accident. | He doesn't change. That's the sad part. |
| **Captain Ruth Calder**, master of the Halcyon, the Board's tender | A small, hard, upright hand. Clipped log entries, sea words ("made fast", "under way", "fetch up"), calls Marsh "the Super" and keepers "wickie". Says "Blast" when angry. | Hulls, weather, faces, who's lying. | Gets shorter and angrier, never scared on paper. Admits one regret. |
| **Gideon Marsh**, Superintendent of the Harbor Board | Fine handwriting on cream paper. Long polite words, "the 10th inst.", "the regrettable events", "there's a good fellow". Never says Crawler or the Damp. | Money, blame, how things look. | His printed notices stay calm. His private letters say the opposite, and ask to be burned. |
| **Captain Horace Dunmore**, master of the Calloway | Neat copperplate ship's log: "Fresh breeze W.S.W.", "bar. 29.80", "Sounded 900 fms.", "Made fast". Loyal to the Company, leaves things out on purpose. | Depths, cargo, the Company's orders. | His log just stops. |
| **Pip Doyle**, age 10, Third Grade | Big round pencil letters, a drawing in the margin, CAPITALS for the scary parts, says the things grown-ups won't. | Lamps, Pa, the lighthouse looking after them. | Only one piece of writing. It doesn't need to change. |

### Period words used in the documents

These are real words from the time, so the documents sound right and nobody has to guess what they mean.

| Word | Meaning |
| --- | --- |
| Wickie | Slang for a lighthouse keeper, from trimming the lamp wicks |
| Lit up / Extinguished | How a keeper wrote in the journal that the light went on at dusk and off at dawn |
| Trimmed wicks | Cut the burned part of the wick so the flame stays bright, done through the night |
| Watch room | The room just under the lamp where the keeper sat up through the night |
| Gallery | The keeper's word for the balcony around the top of the tower |
| Landing | The little dock at the foot of the stairs (the game's harbor) |
| Tender | The supply boat that brings oil and stores to a light station (the Halcyon) |
| The Super | The Superintendent, the keeper's boss |
| A blow / dirty weather / living gale | A storm / bad weather / a very strong gale |
| Bar. | The barometer, which falls before a storm |
| Sixty dollars a month and found | Wages with room and food included |
| Fms. | Fathoms, a sea depth of 6 feet |
| Aet., inst. | A doctor's "aged", an official's "of this month" |
| Jawing, fella, swell, fetch up | Talking idly, fellow, great, run aground |

## Read together: links between documents

Some details only make sense once a player has read another document. These are the "oh no" moments. - **"No injuries."** Captain Dunmore's log says nobody was hurt on the dredge night. Edwin's diary says he cut his hand on the bucket and the cook saw. The company hid patient zero from the start. - **The man on the pier.** Edwin's last letter mentions "an old fella on the pier with a lantern" who told him to go home. Abel's letter mentions a soaked boy he sent home the night before the first case. Abel met patient zero and let him walk past. - **Whose fault was March 15?** Abel's letter blames himself: the oil was due at Venn Rock that day, the Halcyon never came, and he tried to row two cans out himself and turned back in the storm. Silas's unsent letter says "it was never your fault." Captain Calder's log shows why: the Board held the Halcyon in port by order that day. Marsh's private letter explains: they kept the oil for the town. Abel has never read the other two. - **The light is bait.** The Board's notices say Venn Rock protects the town. Marsh's private letter says the quiet part: one keeper at Venn Rock is cheaper than lighting the whole town, because the Crawlers go for the biggest light first. - **Three flashes.** On the Black Night, Pip saw the lighthouse "wink three times". Silas's log says he flashed the lamp three times for Abel. Abel's letter says three flashes meant "come and get me" when they were boys. Silas's unsent letter says "if you see three, stay away." - **The jar.** Dr. Hale locks the jar of black water in the hospital safe. Marsh's private letter says it has been "sent on to the Company as requested". - **The bell.** Captain Dunmore's log records an old ship's bell coming up in the dredge with the silt, from a ship nobody can name. The Drowned Bell salvage piece is that bell. - **The tally.** Silas's last page is 1,204 tally marks. The same tallies are scratched into the balcony rail.

## Left open on purpose

- **Did Silas want rescue, or was he warning Abel away?** The two meanings of three flashes never get settled.
- **Do the burned ones really stay gone?** Silas is sure they do. Dr. Hale's last journal entry starts to say she has found something about the ash after rain, and stops.
- **What happened to Dr. Hale?** Her last entry ends mid-sentence. No body, no Crawler that's clearly her.
- **Why does the Company want the jar?**
- **Who rang that bell before?** Something was sunk over the Kettle Deep long before the Calloway came.
- **Why does Edwin's last letter say "they are not angry"?**

## Where the letters are found (decided Dec 15, 2026)

Nicholas's call: no letter washes up or turns up during a run. Every written document is found in the lobby, on Fish Street (World and Art tab, section 2, and the numbers on the lobby map). Once a player picks one up it goes into their **Logs**, which they can reread any time in the lobby at the reading desk inside the Seamen's Bethel, by the stove (changed Dec 16, 2026, Nicholas; UI tab). Each letter they've found sits filed in the rack above the desk. Nothing here changes how a night plays.

**How it works** - Each letter is a small object in its spot (a paper, a book, a bundle). A player sees only the letters they can pick up right now; letters they've already found, and letters not unlocked for them yet, don't show for them. Friends in the same lobby can each see different letters. - Beside each letter a player can pick up, a small candle-lantern is lit, only for that player, as if the lamplighter left it. It's the only sign. No arrows or markers on screen. - Walk up and the interact word reads **Read**. The letter opens in the reader straight away and is added to Logs. A short line, "Added to Logs", shows near the bottom for 3 s after closing it. - The two notice board documents stay on the board for everyone, because they're public notices. Reading them adds them to Logs. - The two spoken documents (17 and 18) are heard, not found. Each line goes into Logs, under Heard, the first time that player hears it: Calder's lines when a ship is called in a run, Abel's lines on the pier.

**When each one shows up (per player).** Two show from a player's first join. After that, one more shows up after every run that player plays, won or lost, as long as night 1 started. They come in the order below, which is the story's order except that Calder's log waits until after Abel's letter, so the "whose fault was March 15" reveal lands. A letter that isn't picked up just waits; the next one still shows up after the next run.

| Order | Document | Where on Fish Street | Why it's there |
| --- | --- | --- | --- |
| Start | 8. Harbor Board notices | Notice board on the pier gate | The Board's own bills, pinned up for everyone |
| Start | 1. Edwin's letter to his mother | The "Any news of" board inside the Seamen's Bethel door | Families pin letters from missing men there, asking for word. His mother pinned it |
| After run 1 | 2. Edwin's diary | A seaman's chest stenciled CALLOWAY on the coal wharf | His sea chest, never claimed, waiting with the Company's freight |
| After run 2 | 3. Edwin's last letter | The same CALLOWAY chest | The hospital sent his things back to the chest. Only after the diary |
| After run 3 | 4. Captain Dunmore's log | A split crate of Company papers on the Harbor Board office porch, addressed to Mr. Ashworth | Company papers waiting for the agent |
| After run 4 | 5. Northgate's letter to the Board | Brass tube in the mail basket on the office windowsill | Company post, never taken in |
| After run 5 | 6. Dr. Hale's case notes | Black doctor's bag under a back bench in the Bethel | Left by an orderly who ran on the Long Night |
| After run 6 | 7. Dr. Hale's letter to the Board | Notice board, pinned under the Board's notices | Somebody pinned it there on purpose |
| After run 7 | 9. Pip's school composition | The steps of Doyle's Tackle, beside Pip's lantern | Pip's copybook. Pip says one line when you walk past |
| After run 8 | 10. Marsh's private letter | Half burned in the ash can by the office's side door | Marsh asked for it to be burned; the rain put the fire out |
| After run 9 | 11. Silas's keeper's journal | Open on the workbench in Abel's boathouse | Calder brought it to Abel on March 20, 1924 |
| After run 10 | 12. Silas's private diary | An oilskin bundle on the boathouse shelf, still tied | It came ashore with the log. Abel has never untied it |
| After run 11 | 13. Silas's unsent letter to Abel | The back cover of the diary, same bundle | Only after the diary, which is why Abel has never read it |
| After run 12 | 15. Abel's letter to the Board | The locker under the stern seat of Abel's rowboat, first on the left of the pier | The Board sent it back unopened, stamped RETURNED |
| After run 13 | 14. Captain Calder's log | On a barrel at the foot of the Halcyon's gangway, on the coal wharf | Where the mate set it down |
| After run 14 and a first win | 16. Dr. Hale's private journal | An oilskin pouch on the hook under the bell at the end of the pier | The last pages of the story, as if somebody left them there on the last night |
| Heard | 17. Captain Calder on the wireless telephone | In a run, when the ship is called | Each line saved the first time it's heard |
| Heard | 18. Abel on the lobby pier | The pier | Each line saved the first time it's heard |

So a player who plays every run sees the whole story in about 14 runs, and the last journal only after they have seen a dawn. The letters, their spots and the reader never appear in a match.

**Saved per player:** which letters they've found, which they've opened (for the "New" label in Logs) and which spoken lines they've heard (Tech tab, Saving). Which letters show on Fish Street is worked out from the runs they've played and whether they've won, so no new counter is needed.

**Open choices (my pick first)** 1. **How later letters unlock.** (a) One more after every run, won or lost, in story order. **My pick:** every player gets the story at the same pace whatever their skill, and the order keeps the twists back. (b) One more for every night survived, so better play reads faster, but a player stuck on night 1 sees nothing. (c) All letters out from the first join, pure exploring, but a new player could read Marsh's letter first and the twists land out of order. 2. **What a page looks like in the reader.** (a) Each page on a paper background (lined, cream letterhead, ruled log) with the text set in a handwriting-style font from Roblox's font library, crossed-out words drawn struck through, and a **Plain text** switch that shows the same words in Roboto Mono. **My pick:** it still feels like a letter, it's readable on a phone, and the text stays easy to edit. Check which handwriting fonts Roblox offers when building. (b) A drawn picture of every page: the best look, but about 40 pages to draw and the text can't be enlarged on a phone. (c) Roboto Mono only: cheapest, but loses the letter feel the writing was made for. 3. **When to build it.** (a) In version 1, with the lobby in build step 7 (art pass). **My pick:** it lives only in the lobby and can't change how a night plays, and it gives returning players something new after every run. (b) After launch, as the first pick from the LATER list.

## Lore documents, full text

These are the finds, in the order the story happened. Each one is written by hand, in the way a person of the 1900s to 1920s would have written it. The line under each title says where in the lobby it is found (Where the letters are found, above).

How to read the marks below: ~~struck words~~ are crossed out in the original. *Words in italics and brackets* describe the page itself (a blot, a stain, writing that changes). Underlined words in the art can be shown in **bold** here.

### 1. Edwin Pruitt, letter to his mother (Oct 12, 1923)

*Found in the lobby: pinned to the "Any news of" board inside the Seamen's Bethel door, where families leave letters from missing men. His mother pinned it there. Shows from a player's first join. Pencil on lined paper torn from a tally book.*

S.S. Calloway at sea off Venn Rock Oct the 12th 1923

Dear Ma,

Well here I am aboard the Calloway like I said I would be and she is a swell big ship with two stacks and a steam crane on the after deck for the dredge, and the cook is a Welsh fella named Mr Bevan who slips me the crusts off the pies on account of he says I am too skinny to be any use in a blow. We are headed out past Venn Rock to the Kettle Deep to sound the bottom for the new telegraph cable so folks in Harrowmouth can send a wire clean across the ocean which is a wonder when you stop and think on it.

The pay is sixty dollars a month and found, and I am putting by every cent and I definately ~~wont~~ will not lose it at cards like Pa did so dont you fret about that.

The old hands say the water over the Kettle is too quiet and the gulls wont fly over it, but sailors will jaw about anything and Mr Bevan says the only thing worth being scared of on this ship is the bosun, and I reckon he is right about that.

When I come home I am going straight down Tanner Row to look at the house with the green door. It has a coal cellar and a window that gets the sun of a morning. You would like it Ma, I know you would.

Your loving son Eddie

*(A small anchor is drawn under the name.)*

P.S. Mr Bevan says to tell you the pie was mince. It was swell.

### 2. Edwin Pruitt, diary (Oct 19 to Nov 2, 1923)

*Found in the lobby: a cardboard-covered pocket diary in a seaman's chest stenciled CALLOWAY on the coal wharf, unclaimed and waiting with the Company's freight. Each day could be a separate page.*

**Oct 19th.** First day on the dredge. The bucket goes down on a chain so long it took the whole forenoon watch to get her to bottom. Come up full of black mud that stinks like the harbor at low water only worse. At night in the hold it GLOWS. Green and white like the sea does some summer nights. Bosun says we aint to talk about it ashore, not to nobody.

**Oct 20th.** Cut my hand emptying the bucket in the dark, on the lip where she is all rusted through. Mr Bevan seen it and said I ought to of wore my gloves like he told me and tied it up in a rag. It aint nothing. Only a nick. Dredge brought up an old ship's bell too, all crusted over, nobody can say what ship. Old man had it locked up in his cabin.

**Oct 23rd.** Cut still wet. It aint sore, it just stays wet like it cant make up its mind to heal. I am that thirsty all the time. Drank the rinse water out of the bucket when nobody was looking. Dont know what made me do it. It was good.

**Oct 27th.** Galley lamp hurts my eyes now. Been sleeping down in the chain locker where its dark and quiet. Mr Bevan says I look gray. I told him its the North Atlantic, everybody looks gray. He did not laugh.

**Nov 1st.** colld. Not on the outside. Inside. Old man says we are putting back early and we aint to tell nobody why. I dont know why. Nobody told me why.

**Nov 2nd.** I can hear the watter through the plates all the time now. It aint loud. Its like folks talking low in the next room.

### 3. Edwin Pruitt, last letter, never sent (Nov 5, 1923)

*Found in the lobby: folded small in the same CALLOWAY chest, among the things the hospital sent back. Shows only after the diary has been found. The pencil gets fainter and the lines slope down the page.*

Harrowmouth Cottage Hospital Monday

Ma

They got me in the cottage hospital with the lamps burning all night and the doctor lady is kind but the lamps are so bright I cant hardly think straight.

When we tied up there was an old fella on the pier with a lantern and he says go home son, your soaked through. I wanted to tell him I am going home. Only not that one.

I opened the window. Its cooler down by the watter.

Dont come looking for me nights Ma. I will come by in the daytime if I can. I dont think I can.

They aint angry. I thought they would be angry. They are only colld and they want company.

Eddie

*(No anchor this time. The last line runs off the edge of the paper.)*

### 4. Captain Horace Dunmore, log of the S.S. Calloway (Oct 19 to Nov 2, 1923)

*Found in the lobby: a swollen, waterlogged log book in a split crate of Company papers on the Harbor Board office porch, addressed to Mr. Ashworth. Neat copperplate, in ink.*

> **Fri. Oct. 19.** Fresh breeze W.S.W., moderate sea, bar. 29.80. Pos. 30 m. W.S.W. of Venn Rk., over Kettle Deep. Sounded 900 fms. 6.10 a.m. lowered dredge; 11.45 a.m. recovered. Bottom fine black ooze, unusual. Samples retained for the Company as per instructions.
> 
> **Sat. Oct. 20.** Moderate breeze, overcast. Dredging cont'd. Recovered with ooze one ship's bell, bronze, heavily encrusted, no name legible. Stowed in Master's cabin for the Company. Crew in good order. **No injuries.**
> 
> **Sat. Oct. 27.** Fresh breeze N.W. One hand, E. Pruitt, off duty sick. Kept below. Not considered serious.
> 
> **Thu. Nov. 1.** By wireless from the Company, survey suspended. Shaped course for Harrowmouth. All hands instructed that the survey is the private business of the Company and is not to be spoken of ashore.
> 
> **Fri. Nov. 2.** Made fast Harrowmouth 6.20 p.m. Pruitt sent ashore to the Cottage Hospital. Samples and bell delivered to the Company's agent, Mr. Ashworth, and receipt taken.
> 
> *(Every page after this one is blank.)*

### 5. Northgate Cable & Survey Co., letter to the Harbor Board (Nov 10, 1923)

*Found in the lobby: a brass document tube in the wire mail basket on the Harbor Board office windowsill. Typed on Company letterhead, signed in ink.*

NORTHGATE CABLE & SURVEY COMPANY Offices: 14 Exchange Street, Harrowmouth

November 10th, 1923

PRIVATE AND CONFIDENTIAL

Mr. Gideon Marsh, Superintendent, Harrowmouth Harbor Board.

Dear Sir:

We are given to understand that a member of the crew of our steamer Calloway has been admitted to your Cottage Hospital suffering from a fever of an unusual character. We trust that the matter will be handled with that discretion which the long friendship between the Company and your Board has always enjoyed.

The Company sees no occasion to connect the misfortune of this young man with the late survey, nor to make mention of the Kettle Deep, of the cargo, or of the bell, in any report made public. We should be obliged for any further samples which may come into the possession of the Board.

The Company's subscription toward the new harbor wall will, of course, continue as agreed.

We beg to remain, dear Sir, Yours very truly, R. Ashworth, for the Directors

### 6. Dr. Imogen Hale, case notes (Nov 3 to Dec 20, 1923)

*Found in the lobby: a black doctor's bag with a brass clasp under a back bench in the Seamen's Bethel, left by an orderly who ran on the Long Night. Quick, slanting ink, abbreviations of a busy physician.*

**Nov. 3, 9.15 a.m.** Pt. E.P., male, aet. 19, seaman. 1. Wound, palm of L. hand, 14 days' standing. Moist; edges will not unite. No suppuration of the ordinary kind. 2. Temp. 94.1°. Pt. complains of feeling warm. 3. Asks repeatedly for sea water. Refuses fresh. 4. Marked aversion to lamplight. Pupils widely dilated in a lighted room.

**Nov. 5, 11.40 p.m.** Pt. E.P. found absent from ward. Window open. Wet tracks across the yard toward the harbor; distance between hand and foot ~~very~~ unaccountably long.

**Nov. 9.** Two fresh cases: dock hands who sought to stop E.P. on the harbor steps. Both splashed about the face. Both now Temp. 95° and thirsting for salt.

**Nov. 20.** Under the microscope the silt from E.P.'s bedding is no germ known to me. It is a colony of cells packed close together, after the manner of coral, and it gives off a faint, cold light. Proposed name, *Tenebra pelagica*. The disease, Tenebrosis.

**Nov. 28.** Placed a slide of the colony beneath the operating lamp. In four minutes by my watch the cells had burst. Light. Of all things under heaven, light.

**Dec. 4.** Pt. M.O., first stage, left beneath the operating lamp all night by an orderly's error. By morning the wound was dry. **Recovered.** I have written the word three times to be sure of it.

**Dec. 12.** The same course observed in all eleven cases. I. *The Damp* (hrs. 1 to 12): wound remains wet; cold to the touch; thirst for salt. II. *The Shy* (hrs. 12 to 36): cannot abide light; skin gray-green; hides. III. *The Bend* (hrs. 36 to 72): spine curves; arms lengthen; voice lost. IV. *Gone to the water* (72 hrs. and after): walks, then crawls, into the sea, always by night.

**Dec. 20.** Collected the water left by Pt. T.R. after death and sealed it in a jar in the dark cupboard. In the night it dried to a gray dust which clung to the lid. After this morning's rain, the window being open a crack, the jar was full again. Black. ~~Moving~~ I am almost certain it was moving. Jar now locked in the hospital safe.

### 7. Dr. Imogen Hale, letter to the Harbor Board (Dec 22, 1923)

*Found in the lobby: the notice board on the pier gate, pinned underneath the Board's own notices, as if somebody put it there on purpose. Ink, pressed hard enough to dent the paper.*

Harrowmouth Cottage Hospital December 22nd, 1923

To the Superintendent and Members of the Harbor Board.

Gentlemen,

I have now attended eleven cases of the disease I have named Tenebrosis. Four have gone into the sea. Two have recovered. The remainder lie in the hospital cellar, where they begged to be moved, and where I can no longer prevail upon the orderlies to go.

I have three things to tell you, and I should be obliged if you would read them twice.

First: this disease spreads only in the dark. Every case began at night; below decks, in a cellar, or upon an unlighted stair. Light kills it. A town that keeps its lamps burning all night will be a town that lives.

Second: the dead do not stay dead. They wait for rain.

Third: your notice says that the first stage "is curable". It is, sometimes, if the patient be found within twelve hours and kept beneath strong light without interruption. I have managed it twice in nine attempts. I beg you will stop telling people it is a simple matter. They sit at home waiting to see whether it will mend, and by the time they come to me it is too late.

I am further informed that the Company has asked you to keep the Kettle Deep out of my reports. I have kept nothing out of this one.

I remain, gentlemen, your obedient servant, and more frightened than I have ever been in my life,

Imogen Hale, M.D.

### 8. Harrowmouth Harbor Board, public notices

*Found in the lobby: the notice board on the pier gate, from a player's first join. Printed bills, the ink run a little in the damp. Players read these before they know anything.*

**NOTICE.** Nov. 15th, 1923. The Board is aware of a slight fever among certain dock laborers. There is no cause for alarm. The illness is **contained**.

**NOTICE.** Dec. 1st, 1923. Any person having a wound that will not dry, an unnatural thirst for salt water, or a dislike of lamplight, should present himself at the Cottage Hospital. The first stage is **curable**.

**LIGHTS ORDER.** Jan. 12th, 1924. Following the regrettable events of the 10th inst., every lamp, lantern and window light in Harrowmouth shall be kept burning from sunset to sunrise. Any person found sitting in the dark will be fined Two Dollars. It is for your own good.

**KEEPERS WANTED.** April, 1924. For Venn Rock Light. Daymark crews of one to four men. Oil and rifles furnished. Paid by the night. Apply to A. Venn at the fishing pier at sundown.

**KEEPERS' RULES** (also lettered by hand over the oil room door): 1. Never let your lantern go out. 2. Never go down to the landing in the dark without a light. 3. Burn them if you can. Shoot them if you must. 4. Keep the light burning until the stripes show.

### 9. Pip Doyle, age 10, school composition (Jan 1924)

*Found in the lobby: Pip's copybook, left on the steps of Doyle's Tackle beside Pip's lantern. Big round handwriting in pencil, with a drawing of the lighthouse in the margin. A favorite to screenshot.*

Pip Doyle Third Grade, Miss Penhallow Harrowmouth Grammar School

**What I Did On The Long Night**

On the Long Night the storm blew out ALL the gas lamps on Tanner Row at once and it got so dark you could not see your own hand in front of you. Ma lit the one candle we had and we sat under the kitchen table with it.

Then the knocking started. Not on the door. On the WINDOWS. Lots of windows. Up high too where nobody could reach.

Pa said he had to go see if the lamps on the quay were lit because he is a lamplighter and it is his job. Ma said dont you go. He went.

The candle got awful small. I could see out the window and the only light in the whole world was the lighthouse on Venn Rock going round and round. Every time it come round the knocking stopped for a second. I counted. I think the lighthouse was looking after us.

Pa came back on the fourth night. But not in the door.

We live with my aunt in the high town now where the lamps are electric. Miss Penhallow says I have to write a happy ending. The happy ending is the lighthouse.

*(Teacher's note in red ink: "Very imaginative, Pip. Please see me after class.")*

### 10. Gideon Marsh, private letter to the Northgate Company (Jan 30, 1924)

*Found in the lobby: half burned in the ash can by the Harbor Board office's side door. Marsh asked for it to be burned, and the rain put the fire out. Fine, careful handwriting on heavy cream paper, the edges charred. One of the key twists.*

Harbor Board Offices Harrowmouth January 30th, 1924

PRIVATE

My dear Ashworth,

You will be glad to learn that the specimen from the hospital safe has been sent on to you as requested. Dr. Hale has not yet remarked its absence. She is, I fear, becoming difficult.

As to the larger question. You ask whether the Board intends to light the whole town every night through the winter. The answer is that we cannot afford it, and need not.

The keeper at Venn Rock, Venn, reports that the creatures make for his light before anything else. It is the largest light on this coast, and it seems they go for the largest light first. So long as Venn Rock burns, they climb Venn Rock. The town is spared at the cost of one keeper's oil, and one keeper.

I do not think it necessary to share this view with Venn. He is a dependable man and it would only worry him.

Should oil run short, the Board will naturally see to the town first.

With every good wish to the Directors, I am, Yours most sincerely, G. Marsh

P.S. Burn this, there's a good fellow.

*(Ashworth did not.)*

### 11. Silas Venn, keeper's journal of Venn Rock Light (Feb 3 to Mar 19, 1924)

*Found in the lobby: open on the workbench in Abel's boathouse, under his oilskins. Captain Calder brought it to Abel on March 20, 1924. Written in the station's ruled journal, in the plain way keepers kept the official log. The handwriting should change in the art as the days go on.*

> **Feb. 3. Sunday.** Fresh N.E. breeze, heavy rain, thick fog. Lit up 4.52 p.m. Extinguished 7.05 a.m. Oil consumed 3 gals. Trimmed wicks at midnight. Remarks: pale object on N. rocks 11.40 p.m. Took it for a seal.
> 
> **Feb. 9. Saturday.** Strong N.E. wind, rain. Lit up 4.58 p.m. Oil 3 gals. Remarks: seals do not climb.
> 
> **Feb. 14. Thursday.** Moderate E. wind, rain all night. Lit up 5.05 p.m. Oil 4 gals. Remarks: they come with the rain. Shot one off the tower; burst like a full bucket. Stain gone by morning. Next rain, as many again.
> 
> **Feb. 20. Wednesday.** Fresh E. wind, rain. Lit up 5.11 p.m. Oil 6 gals. Remarks: turned the beam on them; burns them to ash. The ones I burn do not come back. Wrote Supt. for more oil.
> 
> **Mar. 2. Sunday.** Fresh N. wind, rain. Lit up 5.30 p.m. Oil 6 gals. Remarks: one wore a jersey with CALLOWAY on the cuff. Have begun cutting a tally on the gallery rail.
> 
> **Mar. 15. Saturday.** S.W. gale, heavy rain. Lit up 5.41 p.m. Oil on hand 1 gal. Tender did not come. Remarks: lantern blew out on the landing stairs fetching last can. Twenty minutes in the dark. Splashed. Cut on wrist.
> 
> **Mar. 16.** s.w. rain. lit up. oil low. remarks cut wont dry
> 
> **Mar. 17.** wind. rain. lit up lit up. remarks cant look at it
> 
> **Mar. 18.** rain rain. we lit it
> 
> **Mar. 19.** showed three for abel
> 
> *(The rest of the page is tally marks. 1,204 of them.)*

### 12. Silas Venn, private diary (Feb 1 to Mar 18, 1924)

*Found in the lobby: an oilskin bundle on the shelf in Abel's boathouse, still tied. It came ashore with the log, and Abel has never untied it. A neat, careful hand that falls apart at the end. The fullest arc in the game.*

**Feb. 1st.** First night alone at the station since Mother passed. She always said a light is a promise a man keeps in the dark. Kept it. Abel brought the oil out in the dory at noon and stopped for coffee, which for Abel means he sat and looked at the water a full hour and said "Dirty weather coming" twice over. It did me good to see him all the same.

**Feb. 9th.** Something on the north rocks again tonight, pale and long, going on all fours. I told myself seal. Then it went up the cliff face, which seals, in my experience, do not do. Watched it from the gallery for the best part of an hour. It looked up at the lamp the whole while and never once at me. Only the light.

**Feb. 14th.** Shot one off the tower tonight. It came apart when it struck the yard; not like any animal, but like a bucket of sea water let fall from the gallery. By morning the stain was dried off and the fog smelled of the harbor at low water. It rained at noon. That night there were as many as before. I believe the rain brings them back. I pray I am wrong.

**Feb. 20th.** Swung the big beam down onto one climbing the east side. It went stiff, then black, and crumbled to ash, and the wind took it off. Watched the place through the next rain and the one after. Nothing. So: the light finishes them, and the rifle only sends them back to the sea a while. Wrote the Superintendent for more oil. Mother would say, "If the light is the only thing that answers, don't go saving it for Sunday."

**Feb. 27th.** Board's answer came out with Abel. Oil is short "all along the coast", it says, and I am to be "economical with the beam". Economical. I sat out on the gallery and laughed until I frightened myself.

**Mar. 2nd.** Close work tonight, one right under the rail, and in the lamp's glare I saw it had a jersey on it. Wool, rotted through. CALLOWAY stitched on the cuff. These were men. Sailors. Somebody's boys. And I have been counting them off like gulls. I have begun cutting a mark on the rail for each one. It seems the least a man can do, to count them.

**Mar. 9th.** Asked Abel to fetch me out the Harrowmouth paper. Not one word of any of this. A piece on the new harbor wall, "made possible by the generosity of the Northgate Company". Abel says the town keeps every lamp lit all night now and nobody will say why.

**Mar. 15th.** Tender never came. No oil. Living gale out of the southwest. Went down to the landing for the last can at dusk and a sea put my lantern out halfway up the stairs. Twenty minutes by my watch in the black, fumbling for matches that were soaked through. Something came over the stair rail beside me. Did not see it. Felt it. Cold water across my face and down my sleeve. When I got the lantern going again there was nothing there but a wet patch on the step. The cut on my wrist from the winch is open again. ~~It is only~~ It won't dry.

**Mar. 16th.** Thirsty. Drank three cups of coffee and not one did any good. Went down to the landing and put my hand in the sea, and that did. I write this down because I am a keeper and a keeper writes things down, not because I mean to read it over.

**Mar. 17th.** The lamp hurts. Not my eyes. All of me. Kept it lit just the same. I sit with my back to it now. My hands look gray of a morning. Mother would say "Don't you dare feel sorry for yourself, Silas Venn." I am trying, Mother.

**Mar. 18th.** back aches cant stand straight long. found myself on the stairs on my hands. the light hurts and it is the only thing between them and the town so it stays lit. we stay. i keep writing we. i dont know who else

### 13. Silas Venn, unsent letter to Abel (Mar 18, 1924)

*Found in the lobby: tucked in the back cover of the diary, in the same oilskin bundle. Shows only after the diary has been found, which is why Abel has never read it. The emotional center of the lore. Steady at the top, slanting badly by the end.*

Venn Rock Light Station Tuesday night, Mar. 18th

Dear Abel,

I am writing this while my hand still does what I tell it to.

I have caught it. The Damp, the doctor calls it, or Venn luck, which is what you will call it. I am not sore at you and I want you to hear that first, because I know you, and you are going to make up your mind this was your fault. The tender did not come. That is not you. You would have carried the oil out on your own back if you could have. It was never your fault. Read that over twice.

The light has to stay lit. Whatever becomes of me, it has to stay lit. They go for the biggest light first, so as long as she burns they come here and not to you. I believe the Board knows it. I believe that is why it is one man out here and not a dozen.

Now here is the hard part. When we were boys, three flashes meant come and get me. Don't. If you see three from Venn Rock, Abel, it means stay away. Promise me.

I will keep the lamp going as long as I am me. After that I don't know what I will be. If you ever see a lantern out on the tower, it is not me any longer. Don't let it make you slow.

Tell Mother I kept the promise.

Your brother, Silas

P.S. ~~The coffee is in~~ Never mind. You always knew where the coffee was.

### 14. Captain Ruth Calder, log of the Halcyon (Mar 15 to Mar 20, 1924)

*Found in the lobby: a ship's log book on a barrel at the foot of the Halcyon's gangway on the coal wharf, where the mate set it down. Shows after Abel's letter, so it is read after Abel's letter and Silas's diary. Small, hard, upright hand.*

> **Sat. 15th.** Took on 40 gals. kerosene for Venn Rk. 2.00 p.m. the Super came down to the wharf himself and ordered it all put ashore again and the Halcyon held in port. Oil to go to the town lamps. Said Venn has "plenty". Venn has not had plenty since February. Told Marsh so, to his face. Held by order all the same. Blast the man.
> 
> **Sun. 16th.** Still held. Abel Venn came down asking. Gave him the truth of it. He took two cans in his dory and pulled for the Rock into a S.W. gale. Back at dark, half drowned. Could not make the turn past the Kettle. Sat on the wharf with the cans in his lap. Never said one word.
> 
> **Wed. 19th.** Released at last. Too late to get under way before dark. 11.10 p.m., from the harbor mouth, saw Venn Rk. light show three flashes, slow. Then nothing. First time in my life I have seen that coast black.
> 
> **Thu. 20th.** Under way at first light. Thick fog. Wet tracks on the tower stairs going down, not up. Gallery rail cut all over with little marks. Lamp cold. Keeper's journal open on the desk in the watch room. Did not see Venn. Did not look very hard. Brought Abel the journal. Did not give him the Board's order. Ought to have.

### 15. Abel Venn, letter to the Harbor Board (Apr 2, 1924)

*Found in the lobby: in the locker under the stern seat of Abel's own rowboat, the first on the left of the pier. The Board sent it back unopened, stamped RETURNED. Big, slow, careful letters, like a man who doesn't write often.*

Harrowmouth April 2 1924

To the Board

I want to go out to Venn Rock. Not to keep the light. I was never no hand with lamps. Silas was the one for lamps. I can row.

You send your keepers to me and I will row them out at sundown and fetch them back at sunup. Every night. You dont need to pay me nothing.

The oil was due on the 15th. I ought to have got it there. I tried on the 16th. I could not make the turn.

He showed three on the 19th. When we was boys three meant come and get me. I did not come.

There was a boy on the pier the night the Calloway come in. Soaked through. I told him go home son. I keep thinking on that boy too.

I will be at the pier at sundown.

A. Venn

### 16. Dr. Imogen Hale, private journal (Jan 11 to Mar 20, 1924)

*Found in the lobby: the last letter of all. A leather journal in an oilskin pouch hanging on the hook under the bell at the end of the pier, as if somebody left it there on the last night. Shows only after every other letter is found and the player has won a run. Her hand gets faster and less tidy as it goes.*

**Jan. 11th.** The Long Night. Sixty, they are saying in the town; the Board says "a number". I was at the hospital with one lamp and eleven patients and I sang hymns to keep the orderlies from running off. I do not sing. They ran all the same.

**Jan. 30th.** The jar is gone from the safe. The safe was not forced. Mr. Marsh holds the only other key. I put it to him plainly. He said, "What jar, Doctor?" I have never in my life so wished to push a man off a wharf.

**Feb. 22nd.** A letter from the keeper at Venn Rock, a Mr. Venn, asking whether his observations agree with mine. They do, in every particular. He writes a clearer report than most physicians of my acquaintance. He says the beam burns them to ash and the ash never returns. I have asked him to send me some.

**Mar. 4th.** The ash came by the tender in a tobacco tin, with a very civil note. Gray, dry, and dead under the glass. I should like to believe him. I have set a pinch of it in a saucer by the open window, in the dark, to wait for rain.

**Mar. 19th.** Venn Rock is dark tonight. I can see it from the hospital roof. The harbor district is going dark street by street, like someone walking through the town blowing out candles.

**Mar. 20th.** It has rained. I went to the window to look at the saucer of ash and

*(The rest of the page is blank. The ink of the last word is smeared, as if the pen was dropped.)*

### 17. Captain Calder on the wireless telephone (when the ship is called)

*Heard, not found. Crackling, clipped, a little impatient.* - "Halcyon here. Seen your flare, keeper. Light me in and I'll leave you a barrel." - "Keep that beam on me, will you. I've no mind to fetch up on Venn Rock. Not tonight." - "Barrel's on the landing. I'm not stopping. Neither should you." - "Fog smells of low water tonight. Keep your lantern lit." - (Night 5) "There's something on my hull. A good many somethings. Light me in quick, wickie." - (Rare, after a long silence) "Abel asked me to tell you. If you see a lantern out on the tower, don't let it make you slow."

### 18. Abel Venn, spoken on the lobby pier

*Heard, not found. Low, slow, never more words than he needs.* - "Get in the boat. Light's waiting." - "Keep your lantern lit. That's the only rule worth a dime." - "My brother kept that light alone. You got each other. Use it." - (After a lost run) "It happens. They always light her up again." - (After a won run) "You seen the stripes at sunup. Good. Town seen 'em too." - (Rare) "If you see him out there... no. Never mind. Just keep her lit."

## Voice notes for later (ElevenLabs)

- **Abel Venn:** old man, low and rough, quiet, a coastal accent, never raises his voice. Long pauses.
- **Captain Ruth Calder:** a woman in her forties, crisp and dry, heard through crackling wireless static, speaking a little fast because she wants to leave. Her dawn line in the win cutscene ("Venn Rock, Halcyon. Saw your stripes from the harbor mouth. Coming to fetch you home, wickies.") is slower and almost warm, the one time she isn't in a hurry.
- **Pip Doyle:** a ten-year-old, one shouted word at the win cutscene: "THERE!"
- **Silas Venn (if his log is ever read aloud):** a tired man in his thirties, steady at first, getting slower and hoarser through the pages. The last page close to a whisper.
- **Dr. Imogen Hale:** calm, precise, a little shaky by the last note.

# Daymark - Design Doc

> Read `Daymark - Core Loop` first; it wins if anything here disagrees. Sections marked LATER are ideas for after version 1 has been playtested. Do not build them early.

## 1. The place

The lighthouse stands on a rocky point with sea on three sides. - **Lamp room (top):** the big lighthouse lamp, which turns by itself all night and burns oil, and the oil gauge. Nobody aims it. - **Balcony:** an open ring around the top. The main place players fight from. The spotlight rolls around it on a rail (section 5). The signal gun that calls the supply ship is bolted to the rail on the harbor (south) side (section 7). - **Tower floors:** stairs with windows. Creatures can break in through windows (LATER). - **Tower shape (kept on purpose, Dec 15, 2026):** the tower tapers like a real lighthouse, 32 studs across at the base and 26 at the top (World and Art), so the wall leans away from the balcony by about 3 degrees. From the rail you look down the whole wall onto the climbers' heads, instead of the wall hiding under your feet. - **Generator room (ground floor):** where oil barrels are poured in. - **Cliff stairs and harbor:** a zigzag stair down to a small dock. Only visited to fetch oil.

## 2. What you are doing, moment to moment

- Walking the balcony ring, scanning the fog for glowing eyes.
- Leaning over the rail and shooting climbers off the wall, so they fall 60 studs to the yard.
- Taking the spotlight on the balcony rail, rolling it to the side under attack, and sweeping the wall or focus-burning a group.
- Watching the oil gauge and deciding when to call a ship.
- Sprinting down to the harbor, hauling a barrel back up while creatures chase you.
- Voting on a piece of salvage at dawn.

You never have to go to the ground to fight. Climbers are shot from the balcony above. Leaving the tower only happens on the oil run, and that is the risky part on purpose.

## 3. How enemies spawn

Updated Dec 14, 2026: spawns are random. - Each wave picks **random landing zones**: random spots in the sea all the way around the island, a new set every wave. Players never know which side is next. - Fairness rules, so random never feels cheap: - Every zone glows green-white and bubbles **3 seconds** before anything rises, with a booming sound from its direction. - Two zones in the same wave are never right next to each other, and never more than 3 open at once. - The south (harbor) side is rarer: about 1 zone in 8 on night 1, more on later nights, so the oil run gets more dangerous. - **Night 1 (settled Dec 15, 2026):** only one zone is ever open at a time. Wave 1 uses one zone. Waves 2 and 3 each use two zones, opened one after the other: the second opens only after the first has closed, never at the same time. Later nights: two or three open at once (Balance tab, Waves by night). Boss night (LATER): all sides. - Lightning can reveal where the next zone will open, so players who watch the sky get a head start. - Creatures from any zone run up the nearest beach or rock gully, then take the nearest of the 8 climb lanes that has room (Feel tab, section 5).

## 4. Climbing

Creatures do not use physics to climb. They follow fixed paths, which is simpler to build and easier to read. - The tower has **8 climb lanes** around it, like hour marks on a clock. - A creature runs up the beach, up the cliff path, picks a lane, then climbs the tower in steps. - **Room on the tower (added Dec 14, 2026):** each lane has 2 columns, and climbers keep their distance: 2 at most per column, 4 per lane, 6 on any quarter of the tower, 24 on the whole tower, staggered in height. Extra ones wait at the foot of the tower until there is room, where they can be shot. Rules and numbers in the Feel tab, section 5, and the Balance tab. - Light on a creature slows it. Focused light or gunfire knocks it off the wall. - A creature that reaches the balcony rail climbs over and attacks players or heads for the lamp room door. - If one reaches the lamp, the lamp loses health. At zero the light goes out and the run ends.

## 5. Combat

### The spotlight (on the balcony rail, one player at a time)

> Moved Dec 14, 2026. From the middle of the lamp room the floor and balcony blocked any steep downward aim, so it could never light the tower wall or the beach close below, where the climbers are. - **Where it is:** a brass spotlight on a small iron carriage that rides a ring rail bolted to the outside of the balcony railing. It goes all the way around, so it covers every side, one side at a time. - **Using it:** walk up to it and tap Use. The move stick rolls the carriage left or right around the rail (half a lap in about 4 s, a starting value to tune), and the keeper walks along with it. Dragging the right side aims the light, from out to the landing zones to straight down the wall. - **One side at a time is the point:** the operator has to choose where to be, and calls for help on the other side. The operator also stands out in the open at the rail, with the climbers. - The oil comes from the same tank as the big lamp, through a pipe that runs around the rail. - **Sweep mode:** wide beam, slows creatures, reveals hidden ones, uses a little oil. - **Focus mode:** narrow beam, burns creatures to mist, uses a lot of oil. - **Focus heat (added Dec 15, 2026, from the Balance tab):** Focus can't be held forever. 6 s of Focus from cold overheats the spotlight. When it overheats, the beam drops back to Sweep by itself (the same 0.3 s switch) and Focus is locked until the heat falls below 40%. Heat only builds in Focus; it cools whenever the beam is on Sweep or off, from fully hot to cold in 4 s, so Focus comes back about 2.4 s after an overheat. A player who lets go before it overheats never gets locked out. Players see the heat on the spotlight, not on screen: the lens and the vent on the back of the drum glow orange, then red, and hiss (UI tab). Numbers: `Balance.Spotlight` (`focusHeatTime`, `coolTime`, `overheatUnlockAt`). The Cold Lens salvage piece (Cargo, after version 1) makes it heat up 30% slower. - **Why it has heat:** it stops one operator burning every climber off one side for a whole wave, so the beam stays a choice of where and when, and the shooters still matter. A held Crawler burns away in about 2 s, so one full heat is two or three kills. - Long range: it covers the beach and cliffs, before creatures reach the tower.

### Handheld (everyone)

- **Lantern:** always equipped. Short cone that burns and pushes back anything close. Recharges.
- **Keeper's Rifle (version 1, the main gun):** an old lever-action rifle. 6 rounds, then reload (one round at a time, can be stopped to shoot). Ammo is unlimited; only reloading limits you, so the night stays about oil, not ammo.
- **Flare Pistol (version 1, a tool):** each keeper carries 2 flares, refilled at dawn (3 on Easy, 1 on Hard and Nightmare, section 17). A flare lights an area for 10 seconds, makes creatures in it flinch and take 25% more damage, and reveals Shades (section 6). It does only small damage. Flares are only for light (changed Dec 15, 2026): the supply ship is called with the signal gun on the balcony (section 7), so using every flare on creatures can never stop the team calling oil.

### Damage (updated Dec 14, 2026)

|  | Body | Head (the eye glints) | Notes |
| --- | --- | --- | --- |
| Keeper's Rifle | 35 | 100 | Crawler has 100 health: 1 headshot or 3 body shots |
| Lantern burn | 20 per second | same | Close range only |
| Spotlight Focus | 40 per second | same | Burns anything it holds, for up to 6 s before it overheats |
| Flare (direct hit) | 15 | 15 | Plus the lit-area bonus |
| - **Headshots:** yes. The eye glints are the head, and climbing Crawlers look up at the balcony, so headshots come naturally from above. A headshot kills a Crawler in one shot. |  |  |  |
| - **Head hitbox (added Dec 15, 2026):** generous, because most shots go steeply down from the balcony. The Crawler's head model is about 1.1 studs wide, 1 tall and 1.4 long. Its invisible Head hitbox is about 1.5 times that each way: **1.6 wide, 1.5 deep and 2.1 long**, centered on the eyes and turned with the head. On the wall the head points up the tower, so from the rail you shoot down onto its long side. The body hitbox is 2 wide, 1.4 deep and 4.5 long (arms and legs don't count, so a shot through a gap between them misses). Touch players get both 15% bigger (Controls tab). Numbers in `Balance.Crawler.hitbox`. |  |  |  |
| - **Light bonus:** creatures inside the spotlight beam or a flare's light take 25% more damage from everything. This ties the spotlight player and the shooters together. |  |  |  |
| - **Knocked off:** any rifle hit on a climbing Crawler makes it slip down a few steps; 2 body hits or 1 headshot sends it falling to the yard. In the top 15 studs of the wall, 1 body hit is enough (added Dec 16, 2026, section 17). The fall always kills it. |  |  |  |

### How players see damage (no numbers, no health bars)

- **Hit:** the dot briefly turns into a small cross (0.15 s) with a wet thud sound. The creature flinches and dark seawater bursts from the hit spot (no blood).
- **Headshot:** a sharper crack sound, the cross flashes brighter, and the creature's head snaps back. The eye glint goes out.
- **Wounded:** a Crawler under half health drags one arm, moves slower and leaks dark water. Barnacles break off its back where it's been hit.
- **Burning (lantern or Focus beam):** steam rises off its skin and it shrieks, and the skin darkens the longer it burns.
- **Kill:** a heavier thud sound and a short, deep hiss as it collapses (see Death below).

### Death

- **On the balcony or ground:** it staggers, drops to its knees and curls up, shudders twice (1.2 s), then the body loses its shape and collapses into a pool of dark water and gray mist. The mist drifts away in the wind over 1.5 s. A dark wet stain stays on the floor and dries away over 10 seconds.
- **On the wall:** its grip fails, it twists away and falls 60 studs into the yard. It hits the rocky ground with a heavy wet slam, and on impact it bursts into dark water and mist, leaving a dark stain on the stone that dries over 10 seconds. The fall always kills it.
- **Burned by the spotlight:** it stiffens, its skin goes black and cracks, then it crumbles into ash-gray mist.
- **After death:** nothing to pick up, no bodies left behind, so the balcony stays clear and the game stays readable.
- LATER guns: **Salt Shotgun** (wide, close, great at the rail), **Harpoon Gun** (long range, pierces through a line of climbers). Bought with coins at the workbench (section 8).

### Feel

Hit flash and sound, creatures stagger, and anything knocked off the wall falls and slams into the yard below. Phones get light aim assist and big buttons.

## 6. Enemy classes

| Enemy | What it does | How you beat it | When |
| --- | --- | --- | --- |
| Crawler | Climbs a lane steadily | Anything; weak | Version 1 |
| Leaper | Jumps between lanes and onto the balcony | Shoot it mid-jump, lantern up close | LATER |
| Shade | Invisible except inside light | Any light reveals it and marks its outline for everyone for 5 s; rain splashing off it gives it away in the dark; then shoot | Version 1, from night 2 (added Dec 15, 2026) |
| Smasher | Slow and tough; breaks windows to get inside | Focus beam, or team fire | LATER |
| Spitter | Stays on the cliff and spits goo that dims lights | Beam or harpoon at range | LATER |
| Tide Beast (boss) | Rises from the sea and grabs the tower | Focus beam on glowing weak spots while others clear its adds | LATER |

Rule: add one enemy at a time, each with one clear job and one clear counter.

**Why the Shade is the one extra enemy in version 1 (picked Dec 15, 2026 from the enemies already planned):** it makes light matter even more, since the Sweep beam, flares and lanterns reveal it. It gives flares a clear job now that they no longer call the ship. And it climbs the same lanes with the same wall slots, hitboxes and animations as the Crawler, so it costs a new look, not a new system. The Leaper needs new jumping movement, the Smasher needs windows, and the Spitter needs a ranged attack from the cliff, so they stay LATER. - **When (changed Dec 16, 2026 for 5 nights):** night 2, wave 3 (2 Shades, solo numbers), then waves 2 and 3 of night 3 (2 and 3), night 4 (3 and 4) and night 5 (4 and 6). They take the place of Crawlers in the wave count, not on top of it, and scale with players the same way. - **Rules:** 70 health, so 2 body shots or 1 headshot, and the same knock off rule as a Crawler on the wall. It shows only inside the spotlight beam (either mode), a flare's light or a lantern cone, fading in over 0.2 s, and stays visible 1 s after the light leaves. It can still be shot while unseen. Its wet slaps on the stone always play, so you can hear where it is. - **Marked for everyone (added Dec 16, 2026, Nicholas):** flares alone made Shades too hard to find in the fog. Now, the moment any light touches a Shade (the spotlight in either mode, a flare's light or a lantern cone), every keeper sees a faint pale outline of it through the fog and rain for 5 s, and light touching it again starts the 5 s over (8 s on Easy, 2 s on Hard, off on Nightmare, section 17). So one keeper finds it and another shoots it. The outline never shows through the tower or rock. - **Rain gives it away (added Dec 16, 2026, Nicholas):** rain splashes off a Shade's head and shoulders even in the dark, so a careful keeper can spot a faint moving shape without light. The splashes are small and gray and only drawn within about 80 studs, so a Shade is still easy to miss if nobody is looking. Lightning does not reveal Shades. - Build it only after step 5 of the build order (one full night) passes.

## 7. Oil and the supply ship

- The oil gauge drains slowly from the lamp, faster while the spotlight is on, fastest in Focus mode.
- Low oil: the lamp dims, the beam gets shorter, creatures climb faster.
- **Calling a ship (changed Dec 15, 2026):** use the **signal gun**, a short brass signal cannon bolted to the balcony rail on the harbor (south) side. Walk up and tap Use (the button reads Signal), and the keeper pulls the lanyard (1 s). A red signal rocket climbs over the harbor and hangs, and a ship answers from the fog. Because calling no longer takes a handheld flare, a team that has used every flare on creatures can still call oil, so a night can never be lost to wasted flares.
- **Signal gun rules:**
- Any keeper can fire it, solo included, but not while carrying a barrel or downed.
- One ship at a time: while a ship is coming or docked, the gun is locked and its button reads "Ship already coming".
- It also stays locked until every barrel from the last ship has been poured, or the ship has left with it. Its button then reads "Pour the last barrel first". This stops a team calling ship after ship to stack barrels at the generator, which the 2 flares used to limit. With the Second Barrel salvage that means both barrels. Dawn clears it.
- No cooldown: the one ship rule, the barrel lock and the beam time it takes to bring a ship in already pace it.
- **Flares and the ship:** handheld flares no longer call the ship. They light areas, and several lit areas at once still stack.
- **Bringing it in:** roll the spotlight round to the harbor side and keep it on the ship for about 10 seconds so it finds the channel. While you do, the beam is not on the creatures.
- **The run:** when it docks, one player runs down to the harbor (about 15 to 20 seconds), grabs a barrel, and carries it back up. Carrying is slow and you cannot shoot. Pour it in the generator to refill.
- Solo: you choose the moment, ideally right after clearing a wave. With friends: one runs, the others hold the tower.
- **Solo safety net (added Dec 15, 2026):** while a solo keeper carries a barrel, new Crawlers rise at half the usual rate. Spawning slows but never pauses, so the trip stays tense, but the tower can't be overrun during the one trip the game forces you to make. Creatures already out move at full speed. Value: `Balance.Players.soloCarrySpawnRate`.

## 8. Upgrades

### During a run: Salvage

> Rewritten Dec 15, 2026. Salvage replaced the 8 dawn cards. The pieces, their rarities and the 20 to build for version 1 are in `Daymark - Salvage Cards` (the Salvage tab). At dawn, three random pieces of salvage wash up and the team votes on 1. The winning piece applies to the whole team and lasts until the run ends. - Three pieces of salvage wash up on the beach in a shared camera shot (see `Daymark - Moments`, section 14). Each player taps one. A small lantern flame per player shows above each piece as they vote. - 15 second timer. Most votes wins. A tie is broken at random between the tied pieces. A player who doesn't vote counts for nothing. - Solo: you just pick. - **Version 1 pool:** 20 pieces (all 13 Flotsam, 4 Cargo, 2 Treasure and the Drowned Bell). Rarity chances, stacking and the cursed slot are in the Salvage tab. - **What happened to the old cards:** seven of them live on as Flotsam pieces (Brighter Lamp became Polished Lens, Wide Sweep Wide Reflector, Hot Focus Hotter Wick, Bigger Tank Spare Tank, Quick Feet Strong Back, Lantern Plus Long Chimney, Rapid Flares Oiled Lever). Lucky Catch has no piece and is dropped.

### Between runs: coins and the workbench (LATER)

> Added Dec 14, 2026. This replaces the keeper level and XP idea. All numbers are starting values to tune in playtests.

Coins alone would be cheap to add in version 1 (one saved number and a line on the end screen), but with nothing to spend them on they don't help players until the workbench exists, so build the two together after version 1.

**Coins** (rewritten Dec 16, 2026: payouts set from the part and upgrade prices below, for the run of 5 nights of about 4 minutes and 4 salvage votes) - All coins are **team pay**: every keeper in the match gets the same, including anyone downed or out until dawn. No personal bonuses for headshots, barrels or revives (Nicholas, Dec 16, 2026): the only extra pay is the win. - **Each wave cleared:** 5 coins, on every night. 15 waves in a run, so 75 coins. - **Each dawn reached:** pays more each night, because later nights are harder: 10, 15, 20, 25 and 30 coins after nights 1 to 5, 100 in all. Paid at that dawn, so a player who leaves mid-run keeps what was already paid. This settles the old question of 15 or 25 a dawn: the dawns average 20, and the wave pay and the rise make up the rest. - **Win bonus:** 75 coins for seeing the dawn after night 5 (raised from 50 on Dec 16, 2026 when personal bonuses were dropped, so a win pays 250 in all, Nicholas's call). - **Idle keepers:** a keeper who does nothing for a whole night (no shot, no spotlight, no barrel, no revive) gets no wave or dawn pay for that night, so standing in a corner never farms coins. - **A win** pays 250 coins: 75 for waves, 100 for dawns and 75 for the win. Losing on night 2 after 2 waves pays 35. Losing on night 4 after 2 waves pays 100. - **Per run on average:** a typical player who wins about 1 run in 3 earns about 134 coins a run, about 470 an hour (lost runs are shorter). A regular who wins 3 in 5 earns about 187 a run, about 555 an hour. Double Coins doubles all of it. - **By difficulty (added Dec 16, 2026, section 17; changed the same day when the difficulties got much harder):** a win pays 125 on Easy, 250 on Normal, 400 on Hard and 625 on Nightmare. The harder two put most of the extra into the dawns and the win, not the waves, so losing early on a hard difficulty never pays better than winning on Normal:

|  | Easy | Normal | Hard | Nightmare |
| --- | --- | --- | --- | --- |
| Each wave cleared | 3 | 5 | 6 | 7 |
| Dawns after nights 1 to 5 | 5 / 8 / 10 / 12 / 15 | 10 / 15 / 20 / 25 / 30 | 15 / 20 / 30 / 40 / 45 | 20 / 30 / 40 / 50 / 60 |
| Win bonus | 30 | 75 | 160 | 320 |
| A win in all | 125 | 250 | 400 | 625 |
| Lost on night 3 | 36 | 62 | 80 | 102 |

The pacing above is for Normal. With the win rates section 17 aims for: Easy pays about 100 a run against 134 on Normal, so it never beats Normal. Hard pays a player who wins 1 in 5 about 600 coins an hour, a little over the 555 of a player who wins Normal often. Nightmare pays a good team that wins 1 in 20 about 570 an hour, about the same as winning Normal, and only the best teams, winning 1 in 5, get about 860. So Nightmare pays for being great at it, not for showing up. - Coins are earned by playing. From LATER on they can also be bought with Robux (coin packs and Double Coins, below).

**What coins buy, and how long it takes** (typical player, about 134 coins a run and 470 an hour). Nicholas's call (Dec 16, 2026): a win pays 250, and every part plus every upgrade on a gun takes about 20 games, so all bench prices were cut to about 0.15 of before.

| Goal | Coins | Typical runs | Hours | With Double Coins |
| --- | --- | --- | --- | --- |
| First part (a sight or a grip) | 60 | the first game | under 15 minutes | the first game |
| A full build (a part in every slot) | 410 to 525 | about 3 to 4 | about 1 | about 30 minutes |
| Every part | 1,205 | about 9 | about 2.5 | about 1.3 hours |
| Every upgrade, all four tracks at level 5 | 1,520 | about 11 | about 3 | about 1.5 hours |
| Everything for the rifle (every part and upgrade) | 2,725 | about 20 | about 6 | about 10 runs, 3 hours |

If every game is a win (250 each), everything for the rifle takes 11 runs, about 4 hours, or 6 runs with Double Coins. "Typical runs" assumes a player who wins about 1 run in 3 and loses the rest on nights 1 to 5 (the mix in the Balance note).

The first part comes after the first game, a full build in the first evening, and the whole rifle in about 20 games. Parts give the big jumps; upgrades are the polish. Wraps, stains and crates stay a longer goal after that (below), so coins still have a use once the rifle is maxed.

**The workbench** - A gunsmith's workbench under a lean-to beside the tackle shop on the lobby pier. Parts can only be changed in the lobby, never during a run. - **Using it (updated Dec 14, 2026):** fitting a part is a small hands-on moment, not a menu. Pacing reference: Nicholas's screen recording of a workbench in another game (Dec 14). Follow its flow and timing only; Daymark's bench, hands, screen and words are its own.

1. **Sit down (0.6 s):** walk up and tap "Workbench". The camera rises from behind the keeper to look straight down at the bench, tilted a little toward the keeper. The keeper's body leaves the shot; only their two gloved hands rest at the near edge of the bench.
2. **The rifle laid out:** the Keeper's Rifle lies flat across the middle of the bench, under the one hanging lantern. A leather tool roll lies open at the top, with screwdrivers, a small hammer and punch, a rag and an oil can. Parts you own sit in a row beside it. Rain drips off the lean-to edge.
3. **Pick a slot:** tap a slot (Barrel, Tube, Sights, Lever, Stock, Grip, Wrap) or tap that part of the rifle itself. An Upgrades button opens the coin upgrades (below). The camera pushes in a little on that part (0.4 s).
4. **Pick a part:** a short list on the left shows the parts for that slot, with the details on the right (layout in the UI note). Tap one to see what it gives and costs, and the part appears on the bench beside the rifle. If you don't own it, the button says "Buy · 75"; once owned it says "Fit". The details show what this part changes and, under it, the whole rifle's stats with it fitted, so you can see one part making up for another's downside.
5. **Fit it (2 to 3 s):** the hands do the work in close-up: loosen, pull the old part, set it on the bench, put the new one in, tighten. Each kind of part has its own short animation and sounds (Animations tab). A "Skip" button shows the whole time; tapping it snaps straight to the result.
6. **Show it (1 s):** the hands lift the rifle, turn it once in the lantern light so the new part catches the light, and lay it back down. One line fades in under it: "Long Barrel fitted".
7. **Leave:** tap "Back" and the camera returns behind the keeper (0.6 s).

- Every part is an upgrade over Standard: what it gives clearly outweighs its one downside, so coins are always worth earning (Nicholas, Dec 15, 2026). Each downside can be made up by a part in another slot, so players build combinations. Parts are bought with coins, never directly for Robux.
- The limits below the part table keep a fully upgraded rifle inside the night's balance: body damage never goes past 49, so a Crawler outside light always takes 3 body shots.
- Headshots stay 100 with every part, so a headshot always kills a Crawler.

**Wrap area and part slots (added Dec 15, 2026)** Every gun is split into two kinds of area that never overlap: - **The wrap area (the base gun):** the receiver (the metal frame in the middle, with its side plates and loading gate) and the trigger guard. A wrap restyles both at once and changes looks only. Changed Dec 15, 2026: the stock and the grip became part slots, so the wrap no longer covers them. - **The part slots:** on the Keeper's Rifle, the barrel, the magazine tube, the sights, the lever, the stock and the grip (the wooden forend under the barrel, where the front hand holds). Each keeps its own shape and look whatever wrap is on, and they are the only place stats change. The barrel is never wrapped. - **Wood stains:** the stock and grip are wood, so their color comes from a wood stain picked at the bench (looks only), never from the wrap.

So a rifle with the Drowned wrap, a Long Barrel and a Light Stock shows a barnacled receiver, a plain long barrel and a slim stock in its own stain.

**Keeper's Rifle part slots** (swap any time at the bench; every part you own stays owned; rewritten Dec 16, 2026: 16 parts, 5 of them new, with exact numbers and new prices)

Standard numbers the table changes: 35 body damage, 6 rounds, a shot every 0.5 s, a full reload in about 3.6 s, aims in over 0.20 s to a 55 degree view, a 0.10 degree sway while aiming, a 1.0 degree hip cone (+0.5 while moving), and a kick that settles in 0.25 s. Every part costs coins only, never Robux directly.

| Slot | Part | Gives | Downside | Made up by | Price |
| --- | --- | --- | --- | --- | --- |
| Barrel | Standard (24 inch round) | The default |  |  | Free |
| Barrel | Long Barrel (28 inch) | Body shots 40 (from 35), so 2 body shots kill inside light | Heavier: aims in 10% slower (0.22 s) | Light Stock or Ghost Ring | 105 |
| Barrel | Carbine Barrel (16 inch) | Aims in 30% faster (0.15 s), 25% less spread while moving | Kicks 15% harder (the dot takes 15% longer to settle) | Padded Stock or Hand Stop Grip | 75 |
| Barrel | Octagon Barrel (new, heavy eight-sided) | 25% less sway while aiming, and the dot settles 15% faster | Turns 15% slower while aiming | Light Stock or Checkered Grip | 75 |
| Magazine tube | Standard | 6 rounds |  |  | Free |
| Magazine tube | Long Tube | 8 rounds (from 6), 2 more shots before every reload | Front-heavy: 10% more sway while aiming | Rope Grip, Tang Peep or Octagon Barrel | 90 |
| Magazine tube | Quick-load Tube | Each round loads 25% faster (0.375 s): a full reload in about 2.5 s instead of 3.6 s | 5 rounds | Short-Throw Lever (full reload about 2.2 s) or reload upgrades | 70 |
| Sights | Iron sights (buckhorn) | The default |  |  | Free |
| Sights | Ghost Ring | Aims in 15% faster, and a wider view while aiming (62 degrees instead of 55), so close climbers stay in sight | Less zoom on far climbers | Rope Grip or Octagon Barrel, for steady long shots | 60 |
| Sights | Tang Peep | 20% more zoom (a 46 degree view) and 15% less sway while aiming, for steady long headshots | Narrower view: the climber beside your target is harder to see | Light Stock or Checkered Grip, to swing onto the next one faster | 60 |
| Sights | Brass Scope (new, a short brass hunting scope) | Far more zoom (a 36 degree view, heads look half again as big), and the fog looks 20% thinner while you aim through it (on your screen only) | Aims in 25% slower (0.25 s), and a narrow view | Carbine Barrel or Light Stock | 90 |
| Lever | Standard | A shot every 0.5 s |  |  | Free |
| Lever | Large Loop Lever | A shot every 0.45 s (11% faster) | Kicks 15% harder | Padded Stock or Hand Stop Grip | 105 |
| Lever | Short-Throw Lever (new) | A reload starts and finishes twice as fast (0.15 s and 0.18 s instead of 0.3 and 0.35): a full reload about 3.3 s, one round 0.83 s instead of 1.15. A shot cancels a reload in 0.08 s instead of 0.15 | Kicks 10% harder | Padded Stock or Hand Stop Grip | 70 |
| Stock | Standard (straight wrist) | The default |  |  | Free |
| Stock | Padded Stock (leather recoil pad) | The dot settles 30% faster after each shot | Aims in 5% slower | Ghost Ring or Carbine Barrel | 75 |
| Stock | Light Stock (slim, hollowed) | Aims in 25% faster, turns 15% faster while aiming, ready to fire 0.1 s sooner after a sprint (0.05 s instead of 0.15) | Much less stable: 40% more sway while aiming | Rope Grip, Tang Peep or Octagon Barrel | 75 |
| Stock | Pistol-Grip Stock (new, curved wrist) | Hip shots 30% tighter (a 0.7 degree cone), and moving adds 30% less (0.35 instead of 0.5), for shooting down the rail without aiming | Aims in 10% slower | Carbine Barrel or Ghost Ring | 75 |
| Grip | Standard forend | The default |  |  | Free |
| Grip | Rope Grip (tarred rope wrap) | 30% less sway while aiming | Aims in 5% slower | Light Stock or Ghost Ring | 60 |
| Grip | Hand Stop Grip | The dot settles 25% faster after each shot | Turns 10% slower while aiming | Light Stock | 60 |
| Grip | Checkered Grip (new, hand-cut checkering) | Turns 20% faster while aiming | Kicks 10% harder | Padded Stock or Octagon Barrel | 60 |

Each part's own downside is smaller than what it gives, so fitting any part beats Standard. The "Made up by" column is where builds come from: a part in another slot cancels the downside, so players mix parts instead of hunting one best part. Effects multiply (two 15% kicks and a 30% Padded Stock come out near even).

**Why the prices differ:** parts that change a breakpoint or damage over time cost the most: Long Barrel (2 body shots in light) and Large Loop Lever (11% more shots) are 105, Long Tube and Brass Scope 90. Parts that make the rifle easier to handle are 60 to 75. The cheapest part, 60, is under half a typical run, so a new player buys one after the first game. All 16 parts are 1,205 coins (cut from 8,000 on Dec 16, 2026).

**Four full builds** (worked out from the table, before upgrades; standard does about 32 damage a second over a full tube and its reload):

| Build | Parts | Coins | What it does | What it gives up | Damage a second |
| --- | --- | --- | --- | --- | --- |
| Marksman | Long Barrel, Long Tube, Tang Peep, Short-Throw Lever, Light Stock, Rope Grip | 460 | 40 body damage (2 body shots in light), 8 rounds, 20% more zoom. The Light Stock cancels the barrel's weight and the Rope Grip the stock's wobble, so it still aims in 0.19 s, sways 8% less and turns 15% faster than standard | Kicks 10% harder, and a full 8 round reload is about 4.3 s | about 38 |
| Railing Brawler | Carbine Barrel, Quick-load Tube, Ghost Ring, Large Loop Lever, Pistol-Grip Stock, Hand Stop Grip | 445 | A shot every 0.45 s, a 2.5 s reload, aims in 0.15 s with a wide view, hip cone 0.7 degrees and moving adds half as much. The Hand Stop Grip cancels both barrel and lever kicks | 5 rounds, turns 10% slower while aiming | about 37 |
| Long Haul | Octagon Barrel, Long Tube, Ghost Ring, Large Loop Lever, Padded Stock, Checkered Grip | 465 | 8 rounds at a shot every 0.45 s, 25% less kick and 17% less sway than standard, aims in 0.18 s | The slowest reload (about 4.7 s for 8 rounds) | about 34 |
| Fog Scout | Carbine Barrel, Quick-load Tube, Brass Scope, Short-Throw Lever, Light Stock, Rope Grip | 440 | The scope's 36 degree view and thinner fog, yet it aims in 0.17 s, faster than standard. Full reload about 2.2 s | 5 rounds, and it kicks 26% harder: the one build where a downside stays | about 37 |

**Limits after every part, salvage and upgrade** (so no mix breaks a night; updated Dec 16, 2026 with four new rows):

| Stat | Best it can get | Worst it can get |
| --- | --- | --- |
| Body damage | 49 (a hard cap) | 35 |
| Headshot | always 100 | always 100 |
| Rounds | 8 | 5 |
| Time between shots | 0.45 s | 0.5 s |
| Reload time | 0.55 of standard | standard |
| Sway while aiming | 0.5 of standard | 1.5 of standard |
| Aim-in speed | 1.6 times standard | 0.8 of standard |
| Time for the dot to settle | 0.5 of standard | 1.4 of standard |
| Turning while aiming | 1.4 times standard | 0.8 of standard |
| Hip cone and moving spread | 0.5 of standard | 1.2 of standard |
| View while aiming | 36 degrees (most zoom) | 62 degrees (least zoom) |

**Coin upgrades (rewritten Dec 16, 2026; prices cut the same day so the whole rifle takes about 20 games):** coins also tune the rifle itself at the bench, from the Upgrades button. Four tracks, five levels each, every level 4%. Every track uses the same prices, so a player learns one ladder.

| Track | Each level | At level 5 | Prices for levels 1 to 5 | Typical runs for each level |
| --- | --- | --- | --- | --- |
| Reload speed | Reloads 4% faster | 20% faster | 30 / 45 / 70 / 100 / 135 | 0.2 / 0.3 / 0.5 / 0.7 / 1 |
| Steadiness | 4% less sway while aiming and less spread while moving | 20% less | 30 / 45 / 70 / 100 / 135 | 0.2 / 0.3 / 0.5 / 0.7 / 1 |
| Aim-in speed | Aims in 4% faster | 20% faster | 30 / 45 / 70 / 100 / 135 | 0.2 / 0.3 / 0.5 / 0.7 / 1 |
| Recoil | The dot settles 4% faster | 20% faster | 30 / 45 / 70 / 100 / 135 | 0.2 / 0.3 / 0.5 / 0.7 / 1 |

Each track is 380 coins, all four 1,520. Level 1 of a track (30) is the cheapest thing on the bench, so even a run lost on night 2 buys something. Upgrades belong to the rifle, not a part, so they stay when you swap parts. They multiply with the parts, then the limits above apply. Upgrades never touch damage, headshots, rounds or the time between shots.

**A maxed rifle against the standard one** (maxed: the Marksman build with every track at level 5):

|  | Standard | Maxed Marksman |
| --- | --- | --- |
| Body shot / headshot | 35 / 100 | 40 / 100 |
| Rounds | 6 | 8 |
| Shot every | 0.5 s | 0.5 s |
| Full reload | about 3.6 s | about 3.5 s, for 8 rounds |
| Aim-in | 0.20 s | 0.16 s |
| Sway while aiming | standard | 27% less |
| Dot settle after a shot | standard | 12% faster |
| Turning while aiming | standard | 15% faster |
| View while aiming | 55 degrees | 46 degrees (20% more zoom) |
| Damage over time (a full tube and its reload) | about 32 a second | about 43 a second, 36% more |
| Crawler, outside light / in light | 3 / 3 body shots | 3 / 2 body shots |
| Crawler on the wall | 2 hits or 1 headshot | 2 hits or 1 headshot |
| Shade (70 health) | 2 body shots | 2 body shots |

The other maxed builds land close: Railing Brawler and Fog Scout about 41 a second, Long Haul about 38. Upgrades alone on a standard rifle give about 36.

**Does the night still hold?** Yes, without changing Crawler counts. The breakpoints that decide a night stay the same for everyone: a headshot kills, a Crawler outside light takes 3 body shots (the 49 cap holds even with stacked Heavy Rounds), and the wall still needs 2 hits. In light, the maxed rifle matches what one Heavy Rounds salvage piece already gives. What a maxed team gains is speed and comfort: about 36% more damage over a full tube, a steadier dot and faster aim. Playtest night 5 with four maxed keepers. If it is too easy, lower each track to 3% a level (15% at most) before touching Crawler counts, so a new player's night never gets harder.

**Wraps for the base gun** - **Bench wraps:** bought straight from the bench, no luck involved, all on the receiver and trigger guard: Blued Steel, Worn Brass and Salt-Rusted (150 each), and Anchor, Rope, Lighthouse and Waves Engraved (200 each). The Standard wrap is free. Set Dec 16, 2026 when the bench got cheaper: about 1 to 1.5 typical runs each, so looks stay something to save for after the rifle is maxed. - **Wood stains (changed Dec 15, 2026):** for the stock and grip, whatever parts are fitted. Worn Walnut is the free default; Oak, Driftwood Gray and Red Cedar are 100 each (set Dec 16, 2026). These were the wood Bench wraps before the stock became a part slot. - **Crate wraps:** only from Gunsmith's Crates, below.

**Gunsmith's Crates (gun wraps only)** - A crate holds one wrap and costs 150 coins at the workbench, about 1 typical run (set Dec 16, 2026). Bought with coins only, never directly for Robux. - Before opening, you pick which of your guns it rolls for. It only rolls for guns you own, and only wraps you don't already own for that gun, so there are **no duplicates**. A gun whose crate wraps you all own can't be picked. Once you own every crate wrap for every gun you own, the crate reads "You own every wrap" and can't be bought until you buy a new gun. - **Rarities:** the same names as salvage, so the game has one rarity language: Flotsam 60%, Cargo 28%, Treasure 10%, Relic 2%. If the rolled rarity has nothing left for that gun, it drops one rarity, or goes up if there is nothing lower. - **Odds are always shown** on the crate screen before buying. Once coins can be bought with Robux (Robux items, below), Roblox counts coin crates as paid random items, and its rules require showing every item's odds. Wraps are never stronger than the Standard look. - **Keeper's Rifle crate wraps (12):** Flotsam: Tar Black, Sailcloth, Bone White, Whaler's Red, Fog Gray. Cargo: Scrimshaw (carved bone panels), Ship's Brass, Rope Bound, Coal Iron. Treasure: Mother of Pearl, Fresnel Glass (thin prism inlays that catch the beam). Relic: Drowned (barnacle crust with a faint green glow in the cracks, the only wrap that glows, and kept dim). All muted to fit the storm look. - **The reveal (about 4 s, Skip shows the whole time):** at the workbench. A small crate sits on the bench, made to match its rarity like salvage (driftwood, a stamped crate, brass corners, barnacles). The hands pry the lid with a short crowbar (1 s), straw spills, and the glint shows the rarity: none for Flotsam, a warm glint for Cargo, gold for Treasure, a faint green glow for Relic (the same signals as salvage, Moments section 14). The hands lift out a cloth bundle and unroll it over the rifle's receiver and stock (1.5 s), and the wrap appears in the lantern light. One line fades in: "Mother of Pearl wrap". Labels: **Equip** and **Keep**.

**Later guns (drafts)** - **Salt Shotgun (500 coins, about 4 typical runs, set Dec 16, 2026 so a new gun costs about a full rifle build):** part slots Barrels (Standard double; Sawn-off: wider spread, 30% shorter reach; Long: tighter spread, turning while aiming 15% slower), Shells (Salt: the default; Rock Salt: more push back, 2 fewer pellets) and Sights (Bead: the default; Rib: steadier aim, aims in 15% slower). Wrap area: receiver and trigger guard. - **Harpoon Gun (650 coins, about 5 typical runs):** part slots Head (Barbed: the default; Splitting: goes through 3 creatures instead of 2, 20% less damage), Rope (Standard; Long Rope: reaches 25% farther, reels back 25% slower) and Sights (Iron: the default; Ring: wider view, less zoom). Wrap area: the body; the harpoon head and rope keep their own look. - Later gun parts follow the Keeper's Rifle rule when they are built: each one's gains outweigh its downside. Tune their numbers then. - Each later gun has its own Bench wraps and crate wraps, and crates only roll its wraps once you own it.

At these prices a player earns about a part every typical run, and everything for the rifle in about 20 runs. Before building any of this, run it through the three questions in the Core Loop note.

### Robux items (LATER, added Dec 15, 2026)

Add these with the shop, after players are staying. Get Up, New Salvage and Double Coins never make the rifle stronger. Coin packs buy coins, which buy capped rifle upgrades sooner (below). Nothing skips the oil run.

| Item | Kind | Price | What it does | Limits |
| --- | --- | --- | --- | --- |
| Get Up | Developer product | 49 Robux | A downed keeper (or one out until dawn) stands up where they fell with 30 health, like a teammate's revive | One per player per night. Only for yourself. Not once the light has gone out, so it can't undo a lost run |
| New Salvage | Developer product | 19 Robux | At the dawn vote, the three pieces sink back and three new ones wash up for the whole team, none of them the three just shown. The 15 s vote timer starts again | One per dawn for the whole team. Any player can buy it; it shows to everyone as "New Salvage" with no buyer's name |
| Double Coins | Game pass | 399 Robux (raised from 199 on Dec 16, 2026, Nicholas's call) | Doubles the coins this player earns from every wave, dawn and win | Only the owner's coins. Teammates' payouts don't change |
| Coin packs | Developer products | 200 coins for 49, 440 for 99, 950 for 199, 2,750 for 499 Robux (made bigger Dec 16, 2026, Nicholas's call) | Coins for parts, upgrades, wraps and crates | None |

**Left out on purpose:** an emergency oil drop. It would skip the oil run, the scariest part of the game, and free players would feel the game is built to make them pay.

**Keeping coin packs fair (rewritten Dec 15, 2026):** coins buy real upgrades, by Nicholas's call, so a coin pack gets a player there sooner. The caps keep a maxed rifle close to a standard one where it matters: - A headshot is always 100, so it always kills a Crawler. - Body damage from any mix of parts and salvage is capped at 49, so a Crawler outside light takes 3 body shots for everyone. - Every part has a downside, and every stat stays inside the limits under the part table. - Coin upgrades top out at 20% a stat and never touch damage. - Everything can be earned by playing; a pack only saves time.

**Coin packs against play (checked Dec 16, 2026, after Nicholas asked for bigger packs):**

| Pack | Coins per Robux | Play it saves (typical player) | What it buys |
| --- | --- | --- | --- |
| 49 Robux, 200 coins | 4.1 | about 25 minutes (1 or 2 games) | three cheap parts, or two of the best |
| 99 Robux, 440 coins | 4.4 (9% more) | about 1 hour (3 games) | a cheap full build |
| 199 Robux, 950 coins | 4.8 (17% more) | about 2 hours (7 games) | a full build and one upgrade track |
| 499 Robux, 2,750 coins | 5.5 (35% more) | about 6 hours (20 games) | the whole rifle: every part and upgrade |
| Double Coins, 399 Robux | doubles all play | about 3 hours (10 games) on the way to a maxed rifle, and keeps paying for wraps and later guns | nothing by itself; it only pays for playing |

The 499 Robux pack buys a maxed rifle outright, against about 20 games of play. The smallest pack is about 25 minutes of play, so paying saves time but never feels required. Double Coins is 399 Robux (raised from 199 on Dec 16, 2026, Nicholas's call), because at 199 two wins with it paid more than the 199 pack. Now a pack is the better buy for a player who wants coins right away, and the pass pays back what packs would give for the same Robux after about 14 typical games (about 8 wins), so it suits players who keep coming back for wraps and later guns. None of it changes a night: the caps above hold, and Crawler counts never scale with what a keeper owns.

**Crates once coins can be bought:** crates still cost coins only and are never sold directly for Robux. But once coins can be bought, Roblox counts coin crates as paid random items, so the odds must always show on the crate screen before buying (already planned) and the plan follows Roblox's current rules for paid random items. Check those rules again before launch.

## 9. A night, start to finish (about 4 minutes, changed Dec 16, 2026)

> Nicholas's call (Dec 16, 2026): a run is 5 nights of about 4 minutes, with a salvage vote at each of the 4 dawns between them, about 21 minutes in all. It was 3 nights of about 5 to 6 minutes. Waves are now about 50, 62 and 75 s with 15 s lulls (Balance tab). Check the length in the first playtest (build steps 5 and 6).

1. **Dusk (15 s):** calm. Look around, get to the balcony.
2. **Wave 1:** one landing zone, a few crawlers.
3. **Lull (15 s):** a good time to call the ship.
4. **Wave 2:** two zones, more crawlers. On night 1 the two zones open one after the other, never together (section 3).
5. **Lull.**
6. **Wave 3:** the biggest wave, the lamp is in danger.
7. **Dawn:** creatures sink back into the sea. Three pieces of salvage wash up and the team votes on one (section 8, Moments section 14). After night 5 there is no vote: the run is won. Each new night adds creatures, faster climbing and more zones. Each night still needs about one ship run (Balance tab, Lamp and oil).

## 10. What makes it fun with friends

- **Natural jobs without menus:** someone takes the spotlight, others hold the rail, one makes the oil run.
- **Combos:** the beam marks a Shade's outline for everyone, a friend shoots it. A flare lights a zone, the shotgun clears it.
- **Saving each other:** a creature can grab a player and drag them toward the edge; a friend shoots it to free them (LATER).
- **Scaling:** more players means more creatures, so friends are never bored.

## 11. What makes it replayable

- Random landing zones every wave.
- Different salvage every run, so builds differ.
- Four difficulties, night grades and a run report with personal bests (section 17, added Dec 16, 2026): Easy and Normal in version 1, Hard and Nightmare LATER.
- LATER: storm modifiers each night (thick fog, constant lightning, high tide brings creatures closer), new lighthouses with different layouts, leaderboards (section 17) and a weekly challenge storm.
- **LATER: the squall (added Dec 15, 2026).** A short storm burst once in night 3 and once in night 5 (changed Dec 16, 2026 for 5 nights), at a random point during a wave (never in the first 20 s of a wave, never in the last wave of night 5, never while the ship is docking). The first thing to try if playtesters say the nights start to feel the same.
  - **Warning (3 s):** the wind howls up, the foghorn sounds twice and the rain sound swells, so players hear it coming before it hits.
  - **The squall (about 20 s):** rain twice as heavy, the fog pulls in so the far rocks disappear, and gusts push the spotlight's aim sideways a little every few seconds, so the operator has to fight it. Lanterns flicker. Crawlers don't change, so the squall is harder to see through, not more enemies.
  - **The choice it forces:** hold the balcony through it, or use the cover of the noise to start an oil run with worse visibility on the harbor stairs.
  - **Lightning:** a strike or two, within the flash limits in the VFX tab (at least 2 s apart, no full screen flash with Reduce flashing on). Reduce motion turns the spotlight push into a slow drift.
  - **Ends:** the wind drops, the rain eases over 3 s and the fog slides back out. Numbers are in `BalanceLater.Squall`.

## 12. Playing solo

Same game, scaled down: fewer creatures, one landing zone longer, a faster ship. The hard choice is when to leave the tower for oil. While you carry a barrel, new creatures rise at half the rate (section 7).

## 13. Phones

Most players are on phones. Big shoot and lantern buttons, light aim assist, a clear oil gauge, and fog that still lets you see glowing eyes. Test on a phone at every build step.

## 14. Camera and screen (proposed Dec 13, not final until playtested)

- Third person, over the shoulder, with the camera always locked behind the player and a dot in the middle of the screen. No toggle: one camera is easier to learn and to balance.
- Aiming (right click, or the aim button on phones) zooms in closer over the shoulder and slows turning a little.
- Movement is slow and heavy: walk, sprint with a short stamina bar, crouch. No jumping at all, and no fast moves.
- Spotlight: the camera moves up behind the spotlight and looks along the beam while you run it, and tips over the rail when you aim down the wall. It goes back when you step off.
- Film grain: light, animated overlay, kept subtle so it never hides enemies. Settings has a switch to turn it off. Test that it doesn't slow phones. How to build it: VFX tab.
- **Loading screen warning (added Dec 15, 2026):** every join opens on a short flashing lights and motion warning with Reduce flashing and Reduce motion switches (UI tab). The game also stays under the flash limits in the VFX tab.
- **Lighting:** realistic, `Lighting.LightingStyle = Realistic` with lighting quality kept first on phones (Feel tab, Global lighting).

## 15. Lobby, tutorial and characters (proposed Dec 13)

- Lobby: party pads. Step on a pad to join that group (1 to 4 players). A countdown starts the match with whoever is on the pad. One pad can start alone, for solo. The first keeper in picks the difficulty on the boat's bow board (section 17, added Dec 16, 2026).
- **Wins and losses (added Dec 15, 2026):** every keeper shows a small tag over their head with a dawn icon and their wins, and a dark lantern icon and their losses, only in the lobby (look in the UI tab). A win is a run where the team sees the dawn after night 5. A loss is a run where the light goes out. Leaving during a run counts as a loss, so nobody quits to protect their record; a run you join and leave on the boat before night 1 counts as neither. Solo runs count the same as team runs.
- **Letters and Logs (added Dec 15, 2026, Nicholas):** the lore documents are found in the lobby, on Fish Street, never during a run. Two are there from a player's first join, then one more shows up after each run they play, and every letter found is kept in Logs, which a player opens at the reading desk inside the Seamen's Bethel (changed Dec 16, 2026: a place you walk up to, like the workbench, not a menu button). Story only: nothing in it changes a night. Spots and order: Lore tab, Where the letters are found. Screen: UI tab, Logs.
- Tutorial: no separate tutorial. Night 1 is the tutorial: only one landing zone open at a time (section 3) and slow Crawlers.
- **Tips (updated Dec 14, 2026):** a word or two near the bottom the first time each thing happens in a run (first climber, first low oil, first ship). They show in every run, not only a player's first, until the player turns off **Tips** in Settings (on by default).
- Characters: everyone plays as a lighthouse keeper on an R6-style rig, not their own Roblox avatar. That keeps the grounded look and makes skins worth buying. R6 has 6 parts, so it takes far less animation work.
- Daily shop with keeper skins: after launch, not version 1. Cosmetic only.

### Animations for version 1 (keep it to this list)

Player: idle, walk, sprint, crouch walk, fall, aim with lantern, aim and fire rifle, reload rifle, fire flare, fire signal gun, carry oil barrel (walk only), pour oil into generator, use spotlight, knocked down, revive. Crawler: climb, reach the top and climb over, walk, attack, stunned by light, knocked off the wall, death. The Shade uses the Crawler's animations. Proposed Dec 14, 2026 for feel, no new features (Feel tab, Animations tab): rifle low ready, rifle aim, hit react, step turn; Crawler wall join, side shift, lip hang, hit flinch, slip, lurk, press flat.

## 16. Getting downed (proposed Dec 14)

- When your health runs out you are downed, not dead. You can crawl slowly and still use your lantern weakly.
- A teammate holds interact for 3 seconds to revive you. You come back with low health.
- After 30 seconds downed with no revive, you're out until dawn and watch your teammates. At dawn everyone who is out comes back.
- Solo: one free self-revive per night (5 seconds, slow). A second down ends the run.
- Revive times, health coming back and downed time change by difficulty (section 17). On Nightmare health never comes back during a night.
- If everyone is downed at once, the light goes out and the run ends.
- Dragging a downed teammate: LATER. Add it only if players ask for it after version 1 is out.

## 17. Skill, grades and difficulty (added Dec 16, 2026)

> Nicholas's call (Dec 16, 2026): let players see themselves get better, and have four difficulties, Easy, Normal, Hard and Nightmare, each a lot harder than the last, with coin pay that scales. Version 1 gets Easy and Normal, the run report and the night grades, because they are cheap and show progress every game. Hard, Nightmare and the leaderboards come after version 1 has been playtested. Numbers: Balance tab, `Balance.Difficulty`, `Balance.Grade` and `Balance.Report`; Hard and Nightmare in `BalanceLater.Difficulty`. Rewritten the same day so each step scales much harder, like The Last of Us.

### Skill beats gear

- **Aim first:** a headshot kills a Crawler or a Shade on every difficulty, because creature health never changes with the night, the player count or the difficulty. Parts and upgrades are capped (section 8), so they make the rifle easier to use but never stand in for aim. A keeper with the standard rifle who lands half their hits on the head averages about 68 damage a hit (half at 100, half at 35). A keeper with a maxed Marksman who lands 1 in 10 averages about 46 (one at 100, nine at 40). The better shot wins with the worse rifle.
- **Oil care:** Focus burns almost four times the oil of Sweep (1.10 extra a second against 0.30). A spotlight keeper who finds and slows climbers with Sweep, and switches to Focus only to finish them, gets more kills from a tank, so the team needs fewer ship runs. The run report shows each keeper's oil per kill, and the night grade counts extra ships, so careful play gets seen.
- **Knock-off height:** in the top 15 studs of the wall (above 45 of the 60), one body hit knocks a climber off, where lower down it takes two. The fall still kills. Waiting until a climber nears the rail turns two shots into one, but it is that much closer to climbing over, so picking the moment is the skill. A headshot knocks off anywhere. Number: `Balance.Crawler.oneHitKnockOffAbove`.

### The run report (version 1)

The end screen gets a second tab, **You**, beside the keeper rows, which become the **Crew** tab (UI tab, Moments section 15). Four lines, each with this run's number, your best on this difficulty, and "New best" when you beat it:

| Line | What it counts | Your best is |
| --- | --- | --- |
| Headshot rate | your headshots out of your rifle hits on creatures | the highest, from runs with at least 20 hits |
| Oil per kill | oil you burned on the spotlight, divided by the creatures you killed with it | the lowest, from runs with at least 10 spotlight kills |
| Lamp damage | lamp health the team lost over the run | the lowest, from won runs only |
| Fastest carry | your quickest barrel, from lifting it at the dock to the end of the pour | the lowest |

A line with too little to count (no barrels carried, say) shows a dash and leaves the best alone. Bests are saved per player and per difficulty, so an Easy run never sets a Normal best.

### Night grades (version 1)

Each night gets a letter for how cleanly the team played it: **S, A, B or C**. It is for show only: no coins, no salvage, nothing in the run changes. The thresholds are the same on every difficulty, so an S on Nightmare means something. - The score starts at 90, then: - plus the team's headshot rate times 20, at most 10 - minus 1 for each point of lamp health lost that night - minus 25 times the keepers downed, divided by the keepers in the night (everyone going down once costs 25) - minus 5 for each ship called after the first - minus 15 if the oil ran out at any time - **S** at 90 or more, **A** at 75, **B** at 55, **C** below that. - **Where it shows:** at each dawn the letter fades in under "Dawn" for 2 s ("Night 2 · A"), and the end screen shows the five letters in a row under the title, with a dash for nights not reached.

### Four difficulties

> Rewritten Dec 16, 2026 (Nicholas): the steps scale much more, the way The Last of Us does it. Each step changes how the creatures think, how hard they hit, how little you get and which helpers the game gives you, not only how many creatures come. Each one should feel like a different game, and Nightmare should be brutal enough that 625 coins feels earned.

- **Picking:** the first keeper into a rowboat taps the small painted board on the bow post to choose from the difficulties they have unlocked, and the floating count shows it ("Hard · 2 / 4"). Anyone can step into a boat on any difficulty, so friends always play together.
- **Unlocks:** Easy and Normal are always open. Hard opens after a Normal win, Nightmare after a Hard win. A win opens the next one for every keeper who saw that dawn, including someone who joined a friend's boat. Locked ones show gray on the board with "Win Normal first" or "Win Hard first".

**What each one feels like** - **Easy, learn the tower:** fewer and slower creatures that climb straight up whatever lane is nearest, soft hits, health that comes back fast, and the game points at everything. For new players and younger kids. - **Normal, the night as built:** every number in the Balance tab. The 20 games pacing for the rifle is set here. - **Hard, they hunt:** creatures go where your light isn't, slip out of the beam, rush together when you look away and go for whoever is carrying a barrel or reviving. Three hits down a keeper, health only half comes back, oil and flares run short, and the game points at less. - **Nightmare, they know you:** twice the creatures, Shades from night 1, two hits down a keeper, no health back until dawn, the lamp carries its damage from night to night, a third of a tank at dawn and one flare. The game stops pointing: no zone glow, no Shade outline for the team, no marker on a downed friend and no hit cross. Keepers can still ping, so the team points for each other. It is learned like a hard level, and a win is meant to be rare.

**What changes.** Normal is the night as the Balance tab sets it. "As set" means that number.

|  | Easy | Normal | Hard (LATER) | Nightmare (LATER) |
| --- | --- | --- | --- | --- |
| **How many and how fast** |  |  |  |  |
| Creatures in each wave | x0.6 | as set | x1.5 | x2 |
| Shades | half as many, from night 3 | from night 2, wave 3 | x1.5, from night 2, wave 1 | x2, from night 1, wave 2 |
| Rise together from one zone | 1 fewer, at least 1 | as set | 1 more | 2 more |
| Climbing and running speed | x0.85 | as set | x1.15 | x1.3 |
| Most zones open at once | 1 fewer, at least 1 | as set | 1 more from night 2, at most 3 | 1 more from night 1, 2 more from night 4, at most 4 |
| Lull between waves | 20 s | 15 s | 10 s | 6 s |
| **How they think** |  |  |  |  |
| Picking a lane | the nearest with room | the nearest with room | half pick the darkest lane with room, the one farthest from the beam | 85% pick the darkest lane, and a group of 4 or more splits to opposite sides |
| In the Sweep beam | keeps climbing at half speed | keeps climbing at half speed | after 1.5 s side-shifts to an unlit column | after 0.5 s side-shifts, and Sweep slows it only to 0.7 |
| Waiting at the foot | goes up one at a time | goes up one at a time | when 4 wait on one side and the beam leaves it, all go up together | the same at 3, and they wait for the beam to leave |
| After climbing over | the lamp, unless a keeper is within 6 studs | the nearest keeper within 12 studs, else the lamp | within 18, and a keeper carrying, reviving or reloading first | within 24, the same order, and 1 in 8 leave the beach to chase a barrel carrier on the cliff path |
| A lit Shade | stays visible 2 s after the light leaves | 1 s | 0.5 s, and steps out of the light after 1 s | gone the moment the light leaves, and steps out after 0.3 s |
| Flinch from a flare | 0.8 s | 0.6 s | 0.3 s | none (the flare still lights, reveals and gives the light bonus) |
| Lantern push-back | 5 studs a second | 4 | 3 | 2 |
| **How hard they hit** |  |  |  |  |
| A Crawler's hit on a keeper | 12 | 20 | 34 (3 hits down you) | 50 (2 hits) |
| Time between lunges | 2.0 s | 1.6 s | 1.3 s | 1.0 s |
| Lamp damage per hit at the door | 5 | 8 | 12 | 16 |
| Health coming back | after 6 s, 8 a second | after 8 s, 5 a second | after 12 s, 3 a second, only up to 60 | never during a night, only at dawn |
| Revive | 2 s, back with 50 health | 3 s, back with 30 | 4 s, back with 25 | 5 s, back with 15 |
| Downed before out until dawn | 45 s | 30 s | 20 s | 15 s |
| Solo self-revives a night | 2 | 1 | 1, taking 8 s | 0 |
| Lamp at dawn | mended to full | mended to full | mended by 50 | mended by 25, so damage carries into the next night |
| **How much you get** |  |  |  |  |
| Oil burn (lamp and spotlight) | x0.8 | as set | x1.25 | x1.5 |
| Oil in the tank at dawn | full | full | 60% | 35% |
| One barrel fills the tank | to full | to full | by 80 | by 60 |
| Beam time to bring the ship in | x0.75 | as set | x1.3 | x1.6 |
| Ship waits at the dock | 75 s | 60 s | 40 s | 25 s |
| Flares each night | 3 | 2 | 1 | 1 |
| Salvage at dawn | 3 to pick from, at least one Cargo or better | 3 | 2 | 2, with Treasure and Relic half as likely |
| **Which helpers you get** |  |  |  |  |
| Landing zone | glows bright, 4 s warning, lightning always shows the next one | glows, 3 s warning | glows faintly, 2 s warning | no glow: the foghorn and wind tell you the side, 2 s warning |
| Shade outline for the whole team | 8 s | 5 s | 2 s | off: only seen inside light, rain splashes within 40 studs |
| Marker on a downed teammate | yes | yes | yes | off: only their voice calling |
| Pings placed by keepers | yes | yes | yes | yes, the only markers left |
| Hit cross on the dot | yes | yes | yes | off: the headshot sound stays |
| **Coins (LATER, section 8)** | a win pays 125 | a win pays 250 | a win pays 400 | a win pays 625 |
| Open | always | always | after a Normal win | after a Hard win |

- **What never changes:** creature health (a headshot always kills, on Nightmare too), the rifle and its caps, the knock-off rules, unlimited rifle rounds (aim is the test, so the gun is never the thing that runs short), the room limits on the wall (the dark side fills, then the rest spill to the next lanes), the 40 creatures alive cap that keeps phones smooth, the interact words, the accessibility settings, and the shape of a run (5 nights of 3 waves).
- **Win rates to aim for in playtests:** Easy about 7 in 10 for new players, Normal about 1 in 3 for a typical player, Hard about 1 in 5 for players who have won Normal, Nightmare about 1 in 20 for good teams and 1 in 5 for the best. Night 1 of Nightmare should be beatable by a team that has won Hard, so it is brutal, not hopeless. Solo Nightmare is for bragging rights.
- **Hard and Nightmare with 4 keepers:** night 5, wave 3 brings about 96 and 128 creatures. The 40 alive cap fills often, so new ones wait their turn and the pressure lasts longer instead of more arriving at once. Check phone frame rate in the first Hard playtest before raising the cap.
- **How the smarter creatures are built:** the lane picking, the side-shift out of the beam, the rush from the foot and the target order are small rules on the Crawler the server already runs (Feel tab, section 5; Tech tab). No new animations: they reuse the side-shift, Lurk and climb loops.
- **Records:** the wins and losses on the head tag count every difficulty. Grades, bests and leaderboards are kept per difficulty, and the grade bands are the same everywhere, so an S on Nightmare is rare.
- **Build order:** tune Normal first. Easy is then only numbers, so it is cheap. Hard and Nightmare wait until real players have won Normal and asked for more.

### Pings (version 1, added Dec 16, 2026)

> Nicholas's call (Dec 16, 2026): bring markers back as pings the keepers place themselves, kept simple. A ping puts a plain marker where you aim. Only the spotlight, an oil barrel and the generator get tagged as themselves. Pings work the same on every difficulty, Nightmare included, where they are the only markers left.

- **How:** press Ping and a marker goes on the spot under the center dot, up to 250 studs away: the wall, the beach, the sea, a landing zone, the cliff path. It never sticks to a creature or a keeper, it stays on the spot.
- **The three tagged objects:** if the dot is on the spotlight, an oil barrel or the generator (or within 3 degrees of one), the marker goes on that object with its own small icon instead: a beam for the spotlight, a barrel for a barrel, a gauge for the generator. A barrel marker moves with the barrel while someone carries it.

| Pinged | Marker | Lasts |
| --- | --- | --- |
| Anything else (a spot) | plain marker on the spot | 6 s |
| The spotlight | beam icon on the carriage | 8 s |
| An oil barrel | barrel icon, follows the barrel | 8 s, or until it is poured |
| The generator | gauge icon | 8 s |

- **Limits:** each keeper has 1 ping up at a time, and a new one replaces the old. Pinging the same spot or object again takes it down. 3 pings in 5 s is fine, then Ping rests for 4 s, so nobody can spam the screen.
- **Look:** a small off-white diamond with a thin outline, drawn over fog and rain at the same size at any distance, never through the tower or rock. The three objects show their icon inside the diamond. No words, names or distances.
- **Sound:** a soft brass ting from the ping's direction, heard only by the team. Creatures never hear pings, and pings change nothing in the game: they never reveal a Shade, light anything or slow anything.
- **Solo:** the Ping button hides, since there is nobody to tell.
- **On Nightmare:** the game's own markers are off (section 17, Four difficulties), so a keeper who spots a Shade or hears the foghorn pings the spot and the team turns to look.
- Numbers: `Balance.Ping`. Buttons: Controls tab. Look: UI tab.

### Leaderboards (LATER, after version 1)

- Two boards for each difficulty: **fastest win** and **least lamp damage in a win**, each split into solo and team (2 to 4), weekly and all time, top 10.
- They hang on a chalk board on the pier gate, beside the notice board (World and Art), with one page per difficulty.
- A team entry lists every keeper who saw the dawn.
- Only runs the match server ran go on a board, never a number a client sends (Tech tab).

# Daymark - Moments, shot by shot

Made Dec 14, 2026. Every big moment in a run, in order, with its camera, screen effects, VFX and sound. Builds on `Daymark - VFX and Sound` (the grab, bleed-out and ending basics are there).

## Rules for every moment

- **Short:** players should be in control again fast. Anything over 4 seconds lets players look around or is skippable.
- **Never take control in a fight.** Mid-night moments are shown through the world (light, sound, a small camera nudge), never a cutscene.
- **Same every time:** a moment plays the same way each run, so players learn what it means.
- **Camera moves are slow and heavy,** like a real camera on a boat or a crane, eased in and out. No fast spins or zooms.
- **Phones:** every shot works at phone size: one clear subject in the middle, nothing important in the corners.

---

## 1. Lobby: rowing out (about 12 seconds, skippable after 4)

**Before it starts:** players stand in one of the four rowboats tied along the pier. Each player who steps in lights a lantern on the bow (soft whoosh, warm glow grows). Above the boat a floating count shows the difficulty and the players ("Normal · 2 / 4", added Dec 16, 2026; the first keeper in picks it on the bow board, Design Doc section 17) and a countdown of 15 seconds, ending at 5 with a ship's bell ringing once per second.

**0.0 s, the rope:** the countdown ends. A deep bell rings once. Screen grain fades in a little. The music (only wind and water until now) drops a low drone note. Players are seated automatically on the boat's benches, one per seat, facing forward. Controls lock except looking around.

**0.3 s, camera to the boat:** each player's camera eases from over the shoulder to a seated view behind their own keeper, a little higher, over 1 s.

**1.0 s, casting off:** a keeper NPC on the pier (old man in an oilskin, lantern in hand) unties the rope and tosses it into the boat. Rope thump sound, creak of wood. The boat drifts out a meter.

**2.0 s, the oars:** two oars dip and pull. Water splash at each stroke, wood creak, oarlock clunk. Slow rhythm, one stroke every 2 s. The boat rocks gently with each stroke (camera rolls 1 to 2 degrees with it).

**3.0 s, wide shot:** camera cuts to a wide side shot from low on the water: the pier behind with its lanterns, the little boat with its bow light pulling away into the fog. Rain dimples the water. This is the shot for trailers and thumbnails.

**4.0 s, "Skip" appears** (small, bottom right). Skipping fades to black and goes to section 2 if everyone in the boat skips. Otherwise the scene goes on for that player.

**5.0 s, into the fog:** camera cuts back behind the keepers, looking forward. The pier lights shrink and blur behind them. Fog thickens until the bow lantern is the only light. Sound: the lobby sounds (gulls, pier creaks, the distant bell) fade out. Only oars, water and a rising wind.

**8.0 s, the lighthouse:** far ahead, the lighthouse beam sweeps across the fog: a soft band of light passes over the boat, lighting the rain. A foghorn sounds far off. Camera tilts up slightly toward it.

**10.0 s, something in the water:** a single faint pair of eye glints appears in the dark water to one side, then sinks. A deep bubbling sound. Nobody comments. (Only on the first run of each player, so it stays a surprise.)

**11.0 s, fade:** the beam passes over the boat again and the screen fades to white-gray with it (like the beam blinding you), then to the island. Sound carries across the fade so it feels like one moment.

**Loading:** while the island loads, the fade holds on fog with the faint sound of oars. If it takes longer, a single line shows: "Rowing to Venn Rock..."

## 2. Arrival at Venn Rock (about 6 seconds)

**0.0 s:** fade in from fog on a high shot from above the sea, looking at the island. The lighthouse beam turns overhead. The tower is small and alone. Rain, waves on rock.

**1.5 s, crane down:** the camera glides down and in toward the harbor: the rowboat bumps against the dock (thud, rope creak).

**3.0 s, up the cliff:** the camera rises up the harbor stairs (lamps on posts flicker past) and over the cliff edge to the yard. This shows new players the oil route once, without telling them.

**5.0 s, to the players:** players are standing in the yard by the tower door. Camera settles behind each keeper. Control returns. One faded line: "Night 1" (see section 3).

## 3. Dusk (30 seconds, player has control)

- **Screen:** "Night 1" fades in at the center in off-white letters in the game's one font (UI note, Style) for 3 s, with a soft bell. "Survive until dawn" under it in smaller letters, on night 1 only.
- **Light:** the sky is still faintly lit at the edge of the sea, fading to dark over the 30 seconds. The lamp in the tower is lit and the beam turns.
- **Sound:** wind and rain, calm. A gull or two (the last ones you hear until dawn).
- **Tips (every run while Tips is on in Settings):** a word or two near the bottom when relevant: "Climb to the balcony" (with an arrow-like light on the tower door), then "Watch the sea for green light".

## 4. A landing zone opens (mid-fight, no control taken)

- **3 s before:** a patch of sea starts glowing faint green-white from underneath. Bubbles rise and burst. A low surging boom from the sea, heard from any side of the tower and panned to its direction, so players know where to look.
- **Lightning (when it reveals the next zone):** the whole screen flashes pale for 0.1 s, a fork of lightning lights the fog, thunder rolls 1 to 3 s later.
- **Creatures rising:** heads and shoulders break the surface in the glow, water pouring off them. Their eye glints catch the light. They crawl up onto the beach, shaking off water.
- **Camera:** if a player is looking near that way, no change. Never forced to look.

## 5. The first Crawler (night 1 only, first run)

- When the very first Crawler reaches the bottom of the tower, any player who sees it hears a sharp, rising string note (the only music sting in the game).
- The camera does a tiny push in (field of view 70 to 66 over 0.5 s, then back).
- One line at the bottom: "Shoot them off the walls".

## 6. A wave starts and ends

- **Start:** the wind rises, rain gets heavier, and the low drone swells. All landing zones for the wave glow at once. The lighthouse's resting beam speeds up a little, as if nervous.
- **During:** drone holds, creature sounds layered over it.
- **End (lull):** the last creature dies. The drone fades out over 4 s. The wind drops. A short silence, then just rain. A faint line: "The sea is quiet... for now" on night 1 only. This is the moment to call the ship.

## 7. Creature climbs over the rail (near a player)

- Claw scrape on iron, loud and close. Rail shakes and rattles.
- Camera: a quick shake (0.2 s) for players within 10 studs.
- VFX: water splashes off it onto the balcony floor.
- No control taken.

## 8. Low oil

- **Under 30%:** the lamp flickers now and then with a sputter. The turning beam gets dimmer. The oil needle in the lamp room points into the red.
- **Under 15%:** the lamp room glass dims to a dull orange, the spotlight beam is shorter, and every 10 s the lamp crackles and nearly goes out for half a second. Creatures climb faster. The generator room's glass gauge shows a thin line of oil.
- **No screen effects:** the world tells you.

## 9. Calling the ship

- **Fire the signal gun (changed Dec 15, 2026):** at the harbor side of the balcony the keeper pulls the lanyard. A heavy thump, and a red signal rocket climbs high over the harbor and hangs, burning red, drifting down slowly for 8 s, lighting the fog red from inside.
- **Answer:** about 3 s later, a deep ship horn from far out. Then a cluster of warm lights appears in the fog, swaying.
- **Guiding it in:** the ship needs the spotlight on it. When the beam is on the ship, its lights brighten, the horn answers once, and a faint wake shows behind it. Off the beam, it drifts and stops. About 10 s of beam brings it to the harbor.
- **Docking:** a heavy wooden thud, ropes creaking, the harbor bell rings three times. A crane swings a barrel onto the dock (chain rattle, thump).

## 10. The oil run

- **Going down:** the harbor stairs are lit only by post lamps that flicker in the wind. Waves crash louder as you go down. Spray hits the camera (a few drops on the lens, then gone).
- **Picking up the barrel:** hold Use. The keeper heaves the barrel onto their shoulder: a strained grunt, oil sloshing. Camera sways to the barrel side and stays a little lower and slower.
- **Coming up:** heavy breathing, slow footsteps on wet stone. If creatures wander toward the stairs (from night 2), their wet slaps come from above. Teammates on the balcony can see you as a lantern light on the stairs.
- **Pouring:** at the generator, the keeper swings the barrel down and tips it into the funnel. Oil glugs. The level in the glass tube rises. The generator hum rises in pitch. Then the payoff:
- **Lamp back to full:** a deep whoosh from above. Every light in the tower brightens at once, the beam gets long and steady again, and players on the balcony see the lamp room flare gold. The best "we did it" moment of the night.

## 11. Downed and revived

- Grab and downed: see `Daymark - VFX and Sound`, section 2.
- **Reviving:** the reviver kneels and holds Use. A ring of light shrinks around the downed keeper's lantern as the 3 seconds pass. The downed player's screen slowly clears from heavy grain to normal and the ringing fades. On finish: a gasp, the keeper stands up holding their side, camera rises back to normal height over 0.5 s.

## 12. The last wave (night 5)

- Everything heavier: rain, wind, lightning every 20 s, all landing zones glowing in turn.
- The drone has a slow heartbeat under it.
- In the last 30 seconds, the fog at the horizon starts to turn faintly lighter. Players feel dawn coming.

## 13. Dawn (about 6 seconds, player keeps control)

- **0 s:** the last creature dies. The drone cuts out. Total silence for half a second.
- **0.5 s:** the creatures still in the fog sink back into the sea with soft splashes. Landing zones fade.
- **1 s:** the sky at the edge of the sea turns pale pink-gray and the light spreads. Fog thins and lifts a little. Light rays break through. Rain slows to drizzle, then stops.
- **2 s:** the film grain fades, colors warm up over 5 s. The lighthouse lamp switches to its slow day turn.
- **Sound:** gulls return, the wind drops to a breeze, one soft bell far away.
- **Screen:** "Dawn" fades in and out at the top, with the night's grade under it ("Night 2 · A", added Dec 16, 2026, Design Doc section 17).

## 14. Salvage washes up (between nights, about 25 seconds)

Updated Dec 14, 2026. The vote happens in a shared camera shot on the beach, not from the balcony. From 60 studs up the pieces would be too small to read, especially on phones.

**Where:** Salvage Cove, a small gray shingle beach on the east side, below the cliff. Same spot every time, so players learn it.

**0 s, leaving the tower:** dawn has just finished. Every player's camera eases off their keeper, rises over the rail and glides down the cliff to the cove (2.5 s, slow and smooth, like a crane). Control locks; players are safe because it's daytime.

**2.5 s, the beach shot:** the camera settles low, at about knee height, looking along the beach at three marked spots in a row in the shallows. Gentle waves, gulls, soft morning light through thin fog.

**3 s, the pieces come in:** one at a time, about 1 s apart, a bigger wave rolls in and leaves an object tumbling onto the shingle. Each lands with a splash and a thud, then the water pulls back around it. What it looks like tells you its rarity before you read anything:

| Rarity | What washes up | Glow and sound |
| --- | --- | --- |
| Flotsam | A broken crate or a bundle of driftwood tied with rope | No glow. Wooden knock. |
| Cargo | A whole stamped shipping crate with a stenciled word | Faint warm glint on the brass corners. A heavier thud. |
| Treasure | A brass-bound sea chest | Gold light leaks from the lid seam. A deep chime. |
| Relic | A barnacle-crusted strange object (an old bell, a lantern, a figurehead) | Cold green glow, the waves go still around it. A low hum. |
| Cursed | A black tarred chest | Black water drips from it and runs the wrong way, back toward the sea. A wet whisper. |

**5 s, the reveal:** each piece opens or turns to show what it is (lid creaks open, rope snaps, barnacles crack). Above each one, in small off-white letters on a dark strip in the air (UI note, screenshot 6): the name, and one line of what it does ("Prism Lens: the Focus beam splits").

**6 s, voting (15 s):** players tap a piece on screen (PC: click; controller: left and right to choose, A to vote). Each vote puts that player's small lantern flame floating above the piece, with their name under it. You can change your vote until time runs out. A thin bar along the bottom of the screen counts down. The camera slowly drifts toward whichever piece is winning, so everyone feels the vote moving. In the last 3 s a bell ticks each second.

**21 s, the winner:** a wave rolls in. It drags the two losing pieces back into the sea; the winner stays and glows brighter. Camera pushes in close on it (1 s). Its rarity sound plays bigger, and the name and line show once more.

**23 s, back up:** the camera rises from the beach, up the cliff and over the rail back onto each keeper (2 s). The light starts fading to dusk. "Night 2" fades in (section 3).

**Solo:** same shot, you just tap. **Ties:** decided at random among the tied pieces, shown by the wave choosing one.

## 15. Run won: the dawn cutscene (after night 5, rewritten Dec 15, 2026)

About 36 s the first time a player wins, then a 14 s short version on later wins. Control locks at the start. A small "Skip" label shows bottom right after 2 s and goes straight to the win screen. Each player skips only for themselves. Every beat comes from the Lore tab, so a player who has read the documents sees the story pay off.

**0 to 6 s, the sun on the wall.** The last Crawler dies and the dawn from section 13 plays, but the sun itself clears the horizon. Camera low on the gallery, looking down the wall. The first real sunlight crosses the sea and climbs the tower. Every Crawler still clinging there lets go as the light reaches it, slides, and melts into dark water before it hits the rocks; the mist that rises burns off to nothing in the sun. (Lore: warm light breaks the colony's cells, and the sun is the biggest warm light there is.) If the Crawler with the rusted lantern on its arm is on the wall, it is the last to let go, and it drops into the sea instead of melting. It will be back.

**6 to 12 s, extinguished.** Wide shot of the tower in morning light with every keeper on the gallery (their real avatars and wraps). The keeper who made the last kill reaches up and pulls the lamp's brass shutter chain. The lamp stops turning and goes dark for the day. The other keepers lower their lanterns and turn the wicks down: the one time in the game a lantern goes out safely. (Lore: "Never let your lantern go out" only holds in the dark; "Extinguished" is what a keeper wrote in the journal at dawn.)

**12 to 22 s, the daymark from the town.** Cut to the lobby pier in Harrowmouth at sunrise. Abel Venn in his oilskin stands at the end of the pier with a brass spyglass, a few townspeople behind him wrapped in blankets. View through the spyglass (round black edge, a little shake): fog thinning over the water, then the black and white stripes of Venn Rock standing in the sun. A child at the rail (Pip Doyle) points and shouts "THERE!" (subtitled). Abel lowers the spyglass, says nothing, nods once, and blows out the lantern hanging at the end of the pier. One harbor bell rings. (Lore: since the outbreak the town looks for the stripes at dawn; if they're there, the keepers made it. This is where the game's name comes from.)

**22 to 30 s, the Halcyon comes to fetch you.** Back at the island: the Halcyon rounds the point in clear morning light with smoke from its funnel and ties up at the landing, unhurried for once, because it is day. Its horn sounds once. Captain Calder's voice over the wireless telephone, subtitled: "Venn Rock, Halcyon. Saw your stripes from the harbor mouth. Coming to fetch you home, wickies." (Lore: Calder never ties up after dark longer than it takes to swing a barrel off; in daylight she can stay.)

**30 to 36 s, the journal.** The watch room desk in the sun, the keeper's journal open. A hand writes tonight's entry in the period style the Lore tab uses, ending with the crew's names: "Dec. 14th. Wind N.E., moderate, clearing. Lit up 4.52 p.m. Five nights kept. Extinguished 6.48 a.m. Keepers: Nicholas, harborkid, Mara_Keeper. Light kept." The date is today's day and month in 1924, the times stay the same, and the names are the players who were there at dawn (players who left are not written in). The win screen fades in over this page.

**Short version (14 s, every win after the first):** the sun on the wall (4 s), the lamp extinguished (4 s), the stripes through Abel's spyglass (3 s), the journal line (3 s). A setting, "Cutscenes: full / short", lets anyone choose; short is the default after the first win.

**Sound:** the drone and rain are gone. Wind, gulls and waves, and for the only time in the game a little music: one solo instrument (a low fiddle or a slow piano), starting quietly at the sunrise and ending on the journal page. The harbor bell, the Halcyon's horn and Calder's voice cut through it.

**New pieces this needs:** the Abel and townspeople set on the pier at sunrise (the lobby pier already exists), Pip Doyle's model, the Halcyon docking in daylight, the watch room desk with the journal, three animations (Animations tab, Win cutscene) and Calder's voice line (Lore tab, Voice notes).

### The win screen (added Dec 15, 2026)

Over the journal page from the cutscene, dimmed and slightly blurred, in the menu style (UI tab). Each player sees their own copy. - **Top left:** the gold dawn icon and "You saw the dawn" at title size. Under it in light gray: "Five nights · 21:08 · Normal", and under that the five night grades in a row ("S A A B A", added Dec 16, 2026). - **Left list, one row per keeper who saw the dawn:** name, then their night in four small numbers: Crawlers knocked off, headshots, revives, barrels poured. Your own row is the solid white bar. Players who left show in gray at the bottom with "left". This list is the **Crew** tab; the **You** tab beside it shows your run report against your bests (Design Doc section 17, added Dec 16, 2026). - **Right panel:** the salvage the crew took (four names, in rarity order), ships called, and the oil left in the tank at dawn as a thin bar. Under a 1 px rule, your record: the dawn icon with your wins counting up by one, the lantern icon with your losses, and "3 in a row" in gold when you're on a streak. LATER, with coins: "+250 coins" in gold, the one gold number (a win's pay from Design Doc section 8, Dec 16, 2026). - **Bottom right labels:** "Play again" (chosen by default) and "Back to lobby". After 45 s with no tap, back to the lobby. - Nothing pops, bounces or rains confetti: the screen stays quiet like the dawn.

## 16. Run lost

1. The last keeper's grab plays as normal.
2. Cut to a wide shot from the sea: the lamp flickers twice and goes out. Total darkness except the creatures' eye glints all over the tower.
3. Wind and waves only. 5 s.
4. Screen: "The light went out", the same layout as the win screen with the lantern icon in place of the dawn icon, the night the light went out, and the same rows and labels (coins earned LATER).

## 17. Back to the lobby

- Fade to fog with the sound of oars. Fade in on the pier, the rowboat bumping in. The old keeper on the pier nods.
- If a new letter has turned up for that player after the run (Lore tab, Where the letters are found), its small candle-lantern is already lit somewhere on Fish Street. Nothing on screen says so. Once it's picked up, the candle-lantern on the Logs desk in the Bethel lights too until it's read there.
- Play again with the same party: everyone appears back in the same rowboat with the countdown already running.

# Daymark - Controls (mobile first)

Made Dec 14, 2026. Moving, aiming and shooting are the game, so they must feel great on a phone. Picture: `fog-lighthouse/controls/index.html` (the Mobile Controls page).

## Rules

1. **Right thumb never leaves the fight.** Look, aim and fire all sit under the right thumb. The left thumb only moves.
2. **Few buttons, big buttons.** 6 buttons at most on screen at once (on foot: Fire, Aim, Lantern, Flare, Crouch, Sprint). Rare actions, like Use, show up only when they're usable. The menu, reload and ping icons are small and don't count. Epic's mobile guidance for Fortnite islands sets the same ceiling: no more than 5 or 6 controls visible at once.
3. **Buttons change with the moment** instead of adding more: carrying, on the spotlight and downed each have their own small set.
4. **Landscape only.** Keep everything inside the phone's safe area (away from the notch and the home bar).
5. **Faded:** 50% see-through, thin off-white outlines with a simple line icon, brighter while pressed. Round thumb buttons stay round, as in the layouts below, but no glow, shadow or gradient (UI note, Style). Labels outside a night, like the workbench's, use the menu style.
6. **Fade when quiet (added Dec 15, 2026):** after 3 s with no touch, shot or hit, the buttons fade almost out (about 94% see-through) so the dark and the fog fill the screen. Any touch, a shot, a hit or a Crawler within 20 studs brings them back at once. Setting: off for players who want them always shown.
7. **Walking never turns the view.** Only a drag that starts on the right half, or a drag on Fire, turns it (Feel tab, section 1).

## Default layout (on foot)

### Left side

- **No jumping in the game** (cut Dec 14, 2026). Set the keeper's JumpHeight (or JumpPower) to 0 so Roblox hides its built-in phone jump button, and make sure no jump button ever shows on mobile.
- **Roblox's Dynamic Thumbstick** is the move stick (StarterPlayer > DevTouchMovementMode = DynamicThumbstick).
- **Move stick:** appears wherever the left thumb lands in the left 40% of the screen (a floating stick).
- **Sprint (about 65 px, changed Dec 14, 2026: a button, replacing push-to-the-edge sprint):** on the left side, just above and to the right of where the stick usually sits, so the left thumb reaches it with a short hop and the right thumb never leaves the fight. Tap to sprint, tap again to stop (a toggle, so the left thumb goes straight back to the stick). Settings has hold-to-sprint instead. A thin ring around the button shows stamina while you sprint or it refills; the button dims when there isn't enough to start. Hidden while carrying a barrel, on the spotlight and downed. Full rules in the Feel tab, section 1.
- **Crouch (about 55 px):** small button above the stick area. Tap to crouch, tap again to stand (a toggle); it reads Stand while you're crouched. Settings has hold-to-crouch. Crouch is slower (8) with steadier shots; Sprint stands you up. Hidden while carrying, on the spotlight and downed. Full rules in the Feel tab, section 1.

### Right side

- **Look:** a drag that starts anywhere on the right half that isn't a button. A touch that starts on the left (the stick, Sprint, Crouch) never turns the view, even if the thumb slides across to the right.
- **Fire (biggest button, about 90 px, fires the rifle):** bottom right, where the thumb rests. Tap to fire, or **hold to keep firing** at the same one shot every 0.5 s (added Dec 15, 2026). **Hold and drag on it to keep aiming while you shoot**, so you never lift your thumb to look. **Holding Fire also zooms in to aim** (added Dec 15, 2026): the first shot still goes on touch down, the view eases into the aim zoom over 0.2 s while you hold, and eases back 0.4 s after you let go. Setting: Fire aims on/off (on by default). While the thumb is held on Fire, sliding over another button does not press it; the whole right side just turns the view.
- **Aim (about 70 px):** to the left of Fire. Tap to zoom in, tap again to zoom out (a toggle, so the thumb is free). Option in settings: hold to aim. It stays for looking through the fog without shooting, since a shot is loud.
- **Left Fire (optional, about 60 px, off by default):** a second, smaller Fire in the upper left, clear of the stick, so the left thumb can shoot while the right thumb aims. It fires and keeps firing while held but never turns the view. Off by default, so the default screen stays at 6 buttons; a player who turns it on has chosen the extra button.
- **Lantern (about 70 px):** above Fire. Hold to raise and burn.
- **Reload:** no button needed. The rifle reloads by itself when empty. A small round reload icon (about 24 px, doesn't count toward the 6) shows by Fire only when the tube isn't full; tap it to reload early.
- **Flare (about 55 px):** next to Lantern. Fires a flare where you aim to light an area. Calling the ship moved to the signal gun on the balcony (Dec 15, 2026), so Flare is only for light. Shows how many flares are left, and hides when you have none.
- **Use (about 80 px):** shows next to Fire only when there's something to use (Pour, Take lamp, Revive, Pick up, Signal). Large and easy to hit, labeled with one word.
- **Ping (44 px icon, added Dec 16, 2026):** small, at the top of the right side above Lantern. Tap to put a marker where the center dot is, for the team; on the spotlight, an oil barrel or the generator it tags that object (Design Doc section 17, Pings). Like the reload icon it doesn't count toward the 6. Hidden in solo and while Ping rests after 3 quick pings.
- **Menu:** small icon at the top left.

### Exact positions (redrawn Dec 15, 2026)

Measured on an 844 x 390 phone in landscape (an iPhone), centre of each button from the top left corner. The Mobile Controls picture and the phone buttons in the camera test script use these same numbers. Right side buttons keep their distance from the right edge on wider phones, left side buttons from the left edge.

| Button | Size | Centre (x, y) | Shown |
| --- | --- | --- | --- |
| Fire | 90 px | 735, 290 | always on foot |
| Aim | 70 px | 630, 305 | always on foot |
| Lantern | 70 px | 735, 170 | always on foot |
| Flare | 55 px | 640, 175 | while you have flares |
| Use | 80 px | 545, 250 | only when usable |
| Reload icon | 24 px | 690, 250 | only when the tube isn't full |
| Sprint | 65 px | 252, 195 | on foot, not carrying |
| Crouch | 55 px | 150, 160 | on foot, not carrying |
| Left Fire | 60 px | 300, 95 | only if the setting is on (off by default) |
| Ping | 44 px | 760, 90 | with teammates, on foot, carrying and on the spotlight |
| Menu | 32 px | 70, 40 | always |
| Move stick | floats | where the thumb lands, left 40% | always |

## Keeping the screen clean (research, Dec 15, 2026)

Checked against how popular mobile shooters handle it, and what fits a dark, quiet horror game on a phone:

| Pattern | Where it comes from | In Daymark |
| --- | --- | --- |
| 5 or 6 controls at most, a HUD that grows and shrinks with what you're doing, contextual buttons over extra buttons | Epic's "Designing for mobile in Fortnite" guidance | **Adopted.** Already the 6 button rule and the swap-in layouts; now also Use, Reload and Flare show only when they do something, and buttons fade when quiet (rule 6) |
| One press that aims and fires | Call of Duty: Mobile's advanced fire mode lets the Fire button aim first; Apex Legends Mobile copied it (TechRadar) | **Adopted** as Fire aims while held. Aim stays for looking without shooting |
| A second Fire button on the left | PUBG Mobile and Free Fire both offer a removable left hand Fire button | **Adopted as a setting**, off by default, so the default stays at 6 |
| A layout editor: move, resize and set the opacity of each button, save and share layouts | Call of Duty: Mobile's Custom Layout; PUBG Mobile's Customize with share codes | **Planned (LATER).** Version 1 keeps global size and transparency settings |
| Auto fire when the dot is on a target, or tap anywhere to fire | Fortnite mobile's Auto Fire and Tap Anywhere options; Modern Combat 5's auto shoot | **Not adopted.** Choosing when to shoot is the tension in Daymark, and a shot draws Crawlers. Aim help stays as the slowdown and soft pull above |

## Layouts that swap in

| Moment | Buttons |
| --- | --- |
| At the signal gun (balcony rail, harbor side) | Use reads **Signal**. While a ship is coming or docked it reads **Ship already coming**, and until the last ship's barrel is poured it reads **Pour the last barrel first**, both grayed out. Everything else stays as on foot. |
| Carrying a barrel | Fire, Aim, Lantern, Flare, Sprint, Crouch and the left Fire hide (Ping stays). Use becomes **Drop** (same spot), and **Pour** shows where Fire was when you stand at the generator. Stick and look stay. |
| On the spotlight (balcony rail) | The move stick rolls the carriage left or right around the balcony (half a lap in about 4 s, tuning value). Drag the right side to aim the light, from out to sea to straight down the wall. **Mode** button switches Sweep and Focus (where Fire was). When Focus overheats (6 s, Design Doc section 5) the beam drops to Sweep by itself and Mode grays out until it has cooled to 40% (about 2.4 s); a press while gray gives a dull click and does nothing. **Leave** button where Use was. |
| Downed | Stick crawls slowly. Lantern stays (weak). Everything else hides. |
| Dawn vote | Tap one of the three pieces of salvage on the beach (each is a big tap target), nothing else. |
| Workbench (LATER) | Stick and look hidden. Tap a slot tab along the top or the part of the rifle itself, tap a part in the list on the left, then the **Buy** or **Fit** label bottom right (where Fire sits). **Skip** takes the same spot while the hands work. **Back** top left. Taps only, no dragging. PC: click, Esc for Back, Space to skip. Controller: bumpers change slot, up and down pick a part, A to buy or fit and to skip, B for Back. |

## Aiming help (phones and controllers only)

- **Slowdown:** look speed drops a little while the dot passes over a creature.
- **Soft pull:** when you tap Aim, the view eases toward the nearest creature within a small circle in the middle of the screen. Never a full lock-on.
- **Lean over the rail:** happens automatically when you aim down at the railing. No button.
- **Bigger hit area:** creatures' hitboxes are about 15% bigger for touch players, on top of the generous head hitbox for everyone (Design Doc, section 5).

## Camera feel

- Look speed and aim speed are separate sliders. Defaults: look medium, aim at 60% of look.
- A little smoothing on touch look so the camera doesn't jitter, but no float or delay.
- Invert look option.
- Camera distances, field of view, the start and stop times for moving, the sprint and crouch rules, head bob and small camera motions, what turns the view, hold to keep firing, recoil and hit feedback: Feel tab (added Dec 14, 2026).

## Settings for controls (version 1)

- Look speed, aim speed, button size (small, medium, large), button transparency, aim as toggle or hold, sprint as toggle or hold, crouch as toggle or hold, hold to keep firing on/off (on by default), Fire aims on/off (on by default), left Fire button on/off (off by default), fade buttons when quiet on/off (on by default), head bob on, reduced or off (off also removes every small camera motion and the shot shake), film grain on/off. Added Dec 15, 2026: Reduce motion (sets head bob to off and keeps the field of view still when sprinting) and Reduce flashing, both also on the loading screen warning (UI tab).
- LATER: a layout editor like Call of Duty: Mobile's Custom Layout: drag each button where you want, set its size and opacity, save the layout and reset to default.

## Other devices

| Action | Keyboard and mouse | Controller |
| --- | --- | --- |
| Move | WASD | Left stick |
| Look | Mouse | Right stick |
| Fire rifle | Left click (hold to keep firing) | Right trigger (hold to keep firing) |
| Flare | G | D-pad up |
| Aim | Right click (hold) | Left trigger |
| Lantern | F (hold) | Right bumper |
| Use | E | X / Square |
| Sprint | Shift (toggle or hold, same setting) | Click left stick |
| Crouch | C (toggle or hold, same setting) | B / Circle |
| Reload | R | Y / Triangle |
| Ping (added Dec 16, 2026) | Q or middle click | D-pad down |
| Spotlight mode | Left click / right click | Triggers |
| Roll the spotlight | A and D | Left stick |

## Test (part of build step 2)

Hand a phone to someone who has never played. Within 60 seconds, without help, they should move, sprint, look, knock a climber off the wall and pour a barrel. Watch where their thumbs go and fix anything they miss.

## Mobile layout

## ON FOOT (DEFAULT: 6 BUTTONS)

Solid buttons are always there on foot. Dashed ones show only when they do something: Use when there's something to use, and the small reload icon by Fire when the tube isn't full. Flare hides when you have none left. The dotted left Fire is a setting and off by default. Holding FIRE also zooms in to aim; AIM stays for looking without shooting. The stick, Sprint and Crouch never turn the view.

## ON FOOT, AFTER 3 SECONDS WITH NO TOUCH

The buttons fade almost out (about 94% see-through) so the dark fills the screen. Any touch, a shot, a hit or a Crawler within 20 studs brings them straight back. Settings can turn fading off.

## CARRYING A BARREL

Fire, Aim, Lantern, Flare, Sprint and Crouch hide. Use becomes Drop, and Pour shows where Fire was when you stand at the generator.

## ON THE SPOTLIGHT (BALCONY RAIL)

The stick rolls the carriage left or right around the balcony. Mode takes Fire's place, Leave takes Use's place.

## DOWNED

Everything but the stick, the look drag and a weak Lantern hides.

# Daymark - Feel (movement, combat, animation, the beam, climbers)

Made Dec 14, 2026. This tab is how Daymark should feel in the hands: how keepers move, how the rifle and lantern hit, how R6 animations stack, how the spotlight beam is built so it lights things for real, and how Crawlers share the tower without piling on top of each other. It builds on the Controls, Animations, Balance, Tech, Performance and VFX tabs and does not change their numbers unless it says so. Every new number here is a starting value to tune on a phone.

> Checked against Roblox's own docs and announcements on Dec 14, 2026. Three things changed since older guides: lights can now reach **120 studs** (it was 60 until Sept 2025), `Lighting.Technology` is **replaced by `LightingStyle`** (Realistic or Soft) and `PrioritizeLightingQuality`, and Roblox's new Character Controller Library is **still in beta**, so version 1 keeps the Humanoid.

## The feel in one line each

- **Moving:** heavy and tired, never floaty. You build up speed and lose it; you never snap.
- **Shooting:** the shot happens the instant your thumb lands. The world answers in three ways every time: a sound, a flinch, a mark.
- **Animations:** arms and legs are separate layers, so you aim and reload while you walk, and nothing pops.
- **The beam:** it's a real light. It stops where it hits, the wall lights up where it lands, climbers throw shadows down the stone, and the shaft fades into the fog.
- **Climbers:** they move like a pack, spread across the tower in staggered rows, never a heap. Extra ones wait at the foot of the tower where you can shoot them.

---

## 1. Movement

### Speeds (from the Balance tab, unchanged)

Walk 16, sprint 24, crouch 8, carrying a barrel 10. Sprint has 6 s of stamina and refills in 8 s.

### Speeding up and slowing down (new)

Roblox's Humanoid changes speed instantly, which reads as weightless. Daymark eases the move input instead.

| Change | Time | Why |
| --- | --- | --- |
| Standing to walk | 0.18 s | A step to get going |
| Walk to sprint | 0.35 s | You lean in and push |
| Walk to standing | 0.12 s | Feet plant fast, so stopping still feels in control |
| Sprint to standing | 0.25 s | One heavy extra step |
| Any start while carrying | 0.40 s | The barrel's weight |
| Any stop while carrying | 0.35 s |  |
| Turning around (180 degrees) | carry 1.0 s, otherwise follows the camera | Only the barrel slows your turn |

**Sprint button (phones, changed Dec 14, 2026):** a button replaces push-the-stick-to-the-edge sprinting. Where it sits and how it looks are in the Controls tab. - **Toggle:** tap to sprint, tap again to stop. Settings has hold-to-sprint. Shift on keyboard and clicking the left stick on a controller follow the same setting. - **Speed and ramp (unchanged):** 24 studs a second, reached from walking in 0.35 s, and back to standing in 0.25 s. Sprint uses the walk-to-sprint blend from section 3, so the legs speed up smoothly. - **Stamina (Balance, unchanged):** 6 s of sprint, refills in 8 s after you stop. You need at least 25% to start (the button dims below that). When it runs out you drop to a walk over 0.35 s with heavy breathing, and the toggle turns off. - **Forward only:** sprint counts while the stick points within 60 degrees of where the camera faces. Turn wider or let go of the stick and you walk; after 0.5 s of not sprinting the toggle turns itself off, so you never start sprinting by surprise later. - **What it blocks:** no aiming, lantern burn or reloading while sprinting. Starting a sprint cancels a reload and keeps the rounds already loaded (Animations tab). - **Fire and Aim always win:** pressing Fire while sprinting ends the sprint, raises the rifle in 0.15 s and fires, and the tap is never lost. Aim and Lantern work the same way. Crouch, picking up a barrel, the spotlight and being downed also end it. - **Camera and look:** field of view 70 to 75 over 0.3 s, camera 7 studs back, a stronger head bob, the Sprint animation (0.7 s loop) at the speed you move, heavy breathing. All back to normal over 0.3 s when you stop.

**Crouch (added Dec 15, 2026, proposed):** the plan already listed crouch (speed 8, a Crouch button, C on keyboard, a crouch walk clip) but never said what it does. It fits the game: movement is slow and heavy, and crouch gives you a reason to slow down on the balcony. - **Toggle:** tap Crouch to go down, tap again to stand. Settings has hold-to-crouch, and C on keyboard and B on a controller follow it. - **Speed and ramp:** 8 studs a second. Going down or standing up takes 0.25 s, the same as the Crouch walk fade in section 3. - **Why crouch:** steadier shots. Recoil is 80% of standing, and hip spread drops from 1.0 to 0.6 degrees. That is all it changes, so it never becomes a must. - **What it costs and blocks:** half walking speed. Sprint, picking up a barrel, the spotlight and being downed all stand you up. You can aim, fire, burn the lantern and reload while crouched. - **Camera:** the camera sinks 1.4 studs and comes in a little (the Crouching column in the camera table below), over 0.25 s. Aiming while crouched keeps the sink. - **Phone button:** about 55 px, above the move stick (Controls tab), labelled Stand while you are crouched.

### How to build it (Humanoid, version 1)

Keep Roblox's own PlayerModule so the Dynamic Thumbstick and keyboard keep working. After it writes the move input each frame, write a smoothed one over it.

```lua
-- StarterPlayerScripts, part of InputController
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local controls = require(Players.LocalPlayer.PlayerScripts:WaitForChild("PlayerModule")):GetControls()
local smoothed = Vector3.zero

RunService:BindToRenderStep("DaymarkMove", Enum.RenderPriority.Input.Value + 1, function(dt)
    local humanoid = getHumanoid() -- your own helper
    if not humanoid then return end
    local wanted = controls:GetMoveVector() -- camera relative, length 0 to 1
    local t = (wanted.Magnitude > smoothed.Magnitude) and accelTime() or decelTime() -- from the table above
    local alpha = 1 - math.exp(-dt * 3 / t) -- about 95% of the way after t seconds
    smoothed = smoothed:Lerp(wanted, alpha)
    humanoid:Move(smoothed, true) -- runs after PlayerModule, so this one counts
    humanoid.WalkSpeed = currentSpeed() -- 16, 24, 8 or 10 from Balance
end)
```

Test in Studio that Roblox's own control script still binds at `Enum.RenderPriority.Input` in the current PlayerModule. If it ever changes, move "DaymarkMove" to run right after it.

**Later option:** Roblox's Character Controller Library has `GroundController.AccelerationTime` and `DecelerationTime` built in, but it is in beta and would mean rebuilding how the keeper moves. Look again when it leaves beta.

### Facing and leaning

- The camera is always locked behind the keeper (Design Doc 14), so turn `Humanoid.AutoRotate` off and turn the keeper's root to the camera's yaw yourself, eased over 0.06 s on foot and capped at 180 degrees a second while carrying.
- **Lean into speed:** the torso tips up to 4 degrees forward while speeding up and 3 degrees sideways into turns, through the `RootJoint` C0, eased over 0.15 s. Small, but it is most of what makes R6 feel like it has weight.
- **Turning on the spot:** if the camera swings more than 35 degrees while standing still, play the short step turn (new animation P4) so the feet don't slide.

### Feet and floors

- The walk and sprint animations play at the speed you actually move: `walkTrack:AdjustSpeed(speed / 16)` and `sprintTrack:AdjustSpeed(speed / 24)`. Between 16 and 24 blend their weights by speed. Feet never slide.
- Each `Step_L` and `Step_R` marker plays a footstep for the floor under you (a short raycast down reads its material: iron, stone, grass, wood). The head bob below puts the camera's lowest point on the same marker.
- **Stairs:** put one smooth, invisible ramp under the spiral stair and the harbor stairs and turn `CanCollide` off on the step meshes. The keeper glides up the ramp while the steps stay visible, so the camera never stutters step by step.
- Wet iron on the balcony: no sliding. The feel comes from sound and the rain, not from slipping.

### Camera (over the shoulder)

Build it in CameraController with the camera set to Scriptable, so every number below is yours.

|  | On foot | Aiming | Sprinting | Crouching | Stairwell | Carrying |
| --- | --- | --- | --- | --- | --- | --- |
| Distance behind | 6.5 | 4.0 | 7.0 | 5.5 | 4.5 | 7.0 |
| Shoulder offset right | 1.8 | 1.9 | 1.8 | 1.7 | 1.4 | 2.2 (away from the barrel) |
| Height above head | 1.6 | 1.4 | 1.5 | 1.6, and the whole camera sinks 1.4 | 1.0 | 1.6 |
| Field of view | 70 | 55 | 75 | 68 | 70 | 70 |
| Change time |  | 0.20 s in, 0.18 s out | 0.30 s | 0.25 s | 0.30 s | 0.40 s |

- **Walls:** a spherecast (radius 0.6) from the head to where the camera wants to be. If it hits, the camera moves in at once to just before the hit, and eases back out over 0.25 s. Moving in fast and out slow is what stops the camera clipping into the tower or popping on the stairs.
- **Lean over the rail (Controls tab):** when you look more than 35 degrees down within 2 studs of the railing, the camera slides 1.5 studs out past the rail and 1 down over 0.25 s, and the keeper leans 15 degrees over it. The tower's taper (32 studs at the base, 26 at the top) leans the wall away from the rail, and the head hitbox is generous (Design Doc, section 5), so steep shots down the wall land.
- **Look smoothing on touch:** a 0.03 s ease on the drag, no more, so it never feels late.
- The aim helpers (slowdown and soft pull) stay exactly as the Controls tab says.

### What turns the view, and what never does (added Dec 15, 2026)

The view turns only when you mean it to. Walking never moves where you look. - **Phones:** only a drag that **starts on the right half** of the screen turns the view, plus a drag on Fire (drag to aim). The move stick, Sprint, Crouch, the optional left Fire and any touch that starts on the left never turn it, even if the thumb slides across to the right half. Aim, Lantern, Flare, Use and the other right side buttons don't start a look drag either. - **PC:** only the mouse turns the view. WASD never does. **Controller:** only the right stick. - **Nothing else turns it:** the camera is Scriptable, so Roblox's own camera can't swing it behind you when you walk sideways. The keeper's body turns to follow the camera, never the other way round. Lean only tips the torso. - **Small motions sit on top:** bob, tilt, breathing, dips and aim sway (below) move the camera a little and then return to center. They never change where your aim rests, so after any of them the dot is back where you left it.

### Head bob (changed Dec 15, 2026: faster and smaller after a test)

The bob follows the feet, so it reads as weight instead of wobble. Each footstep is the camera's lowest point, it sways left and right once every two steps, and it tilts a little toward the foot that is down.

| State | One step every | Up and down | Sway left and right | Tilt |
| --- | --- | --- | --- | --- |
| Walk (16) | 0.38 s | 0.035 studs | 0.018 studs | 0.25 degrees |
| Sprint (24) | 0.25 s | 0.07 studs | 0.035 studs | 0.5 degrees |
| Crouch (8) | 0.45 s | 0.018 studs | 0.022 studs | 0.35 degrees, a slow side to side roll |
| Carrying (10) | 0.60 s | 0.05 studs | 0.06 studs | 0.7 degrees, the barrel's sway |

- **Match the feet:** in the game, drive the bob from the walk or sprint track's time so it can never drift from the footsteps. If these faster step times stay after playtests, the Walk, Sprint and Crouch walk loops get shorter to match (about 0.76 s, 0.5 s and 0.9 s for two steps). Moving slower slows the bob and shrinks it with your speed.
- **Blending:** changing state blends the numbers over 0.2 s, and starting or stopping fades the bob in or out over 0.2 s, so it never pops.
- **Aiming:** bob is 30% of normal, so the aim dot stays steady.
- **Turn tilt:** the camera tilts into left and right turns of the view, 0.012 degrees for every degree a second you turn, never more than 2.5 degrees, easing in and out over 0.12 s.

### Small camera motions (added Dec 15, 2026)

Each is small on its own. Together they make the keeper feel like a body, not a floating camera.

| Motion | When | How much |
| --- | --- | --- |
| Breathing | Standing still, in time with the 3 s Idle loop | 0.03 studs up and down and 0.12 degrees of nod. Easy to see when you stop, gone when you walk |
| Heavy breathing | Stamina under 30%, until it is back over 60% | Breathing twice as big and 1.8 times as fast, and half of it carries on while walking |
| Settle on stopping | The moment you stop | Dips 0.05 studs and nods forward 0.3 degrees after a walk; 0.10 studs and 0.7 degrees after a sprint |
| Push off | Starting a sprint | Dips 0.05 studs and nods 0.5 degrees |
| Crouch and stand | Going down or standing up | An extra 0.05 studs of give going down, 0.035 standing up |
| Landing | After falling off a ledge (no jumping in Daymark) | Dips 0.012 studs for each stud a second of fall speed, at most 0.35, plus a nod of up to 2 degrees. Falls slower than 8 studs a second do nothing |
| Strafe lean | Walking sideways | Tilts up to 0.6 degrees into the direction you walk, over 0.2 s |
| Aim sway | Aiming and standing still | A slow figure 8 of 0.10 degrees every 7 s, half while crouched |

- **Springs, not shakes:** every dip and nod springs back with no wobble (a critically damped spring, stiffness 160), so nothing rattles.
- **Setting:** head bob On, Reduced (40%) or Off covers every row here, the bob and the turn tilt. Off also removes the shot shake and the hit nudge. The recoil kick itself stays, because it tells you where the next shot goes.

---

## 2. Combat

### The rule: the shot is instant on your screen

Your phone shows the shot, the flash, the kick and the hit mark the moment your thumb lands on Fire (on touch down, not on release). The server checks it and decides the damage (Tech tab). If the server disagrees, the only thing that changes is that the Crawler doesn't die.

### The rifle's 0.5 seconds

| Time | What happens |
| --- | --- |
| 0.00 | Shot: flash, crack, camera kick, tracer, `FireRifle` sent |
| 0.04 | Kick at its peak |
| 0.18 to 0.32 | Lever worked (arm snaps down and back), metal clack at 0.24 |
| 0.45 | Rifle settled at the shoulder |
| 0.50 | Next shot allowed (Balance: one every 0.5 s) |

**Input buffer:** a tap in the last 0.15 s before the rifle is ready is kept and fires the moment it can. A tap earlier than that does nothing, so mashing can't shoot faster.

**Hold to keep firing (added Dec 15, 2026):** hold Fire, left mouse or the right trigger and the rifle keeps firing at the same rate, one shot every 0.5 s. - The first shot goes on touch down, as always, then one every 0.5 s while held. The rate doesn't change, so damage per second and the Balance tab don't change. - Drag on Fire while holding and you keep aiming, so you can track a climber while it fires. - The 6 round tube empties after 2.5 s of holding, then the rifle reloads by itself. Holding through the reload doesn't stop it, and if you're still holding when it finishes, firing starts again. A fresh tap during a reload still cancels it once a round is in (Animations tab). - Recoil climbs a little: 15% of each kick stays, so 6 held shots from the hip climb about 1.8 degrees (about 1.3 aiming). Drag down gently as you hold. - Holding stops when you lift your thumb, start a sprint, pick up a barrel or take the spotlight. - Setting: "Hold to keep firing" is on by default. Off means one shot per tap, with the input buffer above. - The server still checks each `FireRifle` against the 0.5 s limit, so holding can't shoot faster than tapping.

**Fire aims while held (added Dec 15, 2026):** on phones, holding Fire also zooms in to aim, the way Call of Duty: Mobile's advanced fire mode works. The first shot still leaves from the hip on touch down, so it's never slowed. The camera then eases into the aim zoom with the aiming spread and kick, and eases back out 0.4 s after you let go. The Aim button still toggles aim for looking through the fog without shooting. The optional left Fire button (Controls tab) does the same but never turns the view. Settings: "Fire aims while held" (on) and "Left Fire button" (off).

### Spread

|  | Spread |
| --- | --- |
| Aiming, standing or walking | 0 (dead on) |
| From the hip | 1.0 degree cone (0.6 while crouched) |
| Moving from the hip | +0.5 degree |

The dot grows a little with spread so the player feels why a hip shot missed.

### Recoil

- The camera kicks up 2.0 degrees from the hip and 1.4 while aiming, plus a random 0.35 degrees left or right.
- It reaches the peak in 0.04 s and comes back 85% of the way over 0.25 s on a spring with no wobble. The other 15% stays, so the player corrects a little after each shot, the way a real rifle feels.
- A short shake (0.08 s, small) on top. Off when head bob is set to Off, for motion-sick players.
- Crouched, every kick is 80% as big.

### Hit feedback, in order

Each shot that lands gives the same three answers: a sound, a flinch and a mark.

| Time after the shot | Body hit | Headshot | Kill |
| --- | --- | --- | --- |
| 0.00 | Dot turns to a cross for 0.15 s (Design Doc) | Brighter cross | Cross, then the dot shrinks for 0.2 s |
| 0.00 | Wet thud on the Crawler (3D sound) | Sharper crack, eye glint goes out | Heavier thud, deep hiss |
| 0.00 | **Hitstop:** the Crawler's animation freezes for 0.04 s | Freeze 0.07 s | Freeze 0.09 s |
| 0.04 | Flinch away from the hit side (0.25 s) | Head snaps back (0.2 s) | Death or knock-off starts |
| 0.00 to 0.3 | Dark water bursts from the hit spot | Same, from the head |  |
| 0.40 | The shot's echo rolls back off the sea |  |  |

**Hitstop is for the Crawler only, and only on your screen.** Freeze just that Crawler's tracks (`track:AdjustSpeed(0)`, then back). Never freeze the whole game: it's co-op, and three other people are playing. Add a tiny camera nudge (0.05 s) on headshots and kills only.

### On the wall

- One body hit: the Crawler slips 3 studs down over 0.3 s (Balance) with the Slip animation (new, C12).
- Second body hit or a headshot: knocked off. In the top 15 studs of the wall the first body hit knocks it off (Design Doc section 17, added Dec 16, 2026). The fall is played by each phone on a fixed arc, not physics, so it looks the same for everyone: it pushes out from the wall at 6 studs a second, spins about 90 degrees a second, and falls with a gravity of 120 studs a second squared, so a fall from the top takes about 1 second, the length of the Knocked off animation. Impact burst and slam sound on landing.
- Climbers below in the same column it falls past press flat against the stone for a moment (Press flat, new C14). A small touch that makes the wall feel alive.

### Lantern

Hold to raise in 0.2 s. The server burns its cone 10 times a second (2 damage a tick for 20 a second, Balance). On your screen the light flares at once, steam rises from what it touches, and a Crawler held in it for 0.4 s shrieks. Push back 4 studs a second.

### Spotlight Focus

40 damage a second, 50 with the light bonus, so a held Crawler burns away in about 2 s. While held: steam that grows, skin that darkens to black over those 2 s, the Stunned loop, and a rising buzz. The operator should feel the kill coming.

**Focus heat (added Dec 15, 2026, Design Doc section 5):** 6 s of Focus from cold overheats it, enough for two or three kills. The operator should feel it coming, not be surprised by it: - **Building (0 to 50%):** nothing but the buzz. - **Warm (50%, about 3 s in):** the vent on the back of the drum, which sits low in the operator's view, starts to glow orange, and the buzz gets a crackle. - **Hot (80%, about 4.8 s in):** the glow turns red, steam hisses off the lens, and a warning tick starts, about 3 a second. - **Overheated (100%):** a sharp hiss and a puff of steam from the vent, a short camera nudge (Reduce motion turns it off), and the beam widens back to Sweep over the usual 0.3 s. The Mode button grays out and a press gives a dull click. Focus comes back at 40% heat, about 2.4 s later, with a soft click and the button lit again. - Heat cools whenever the beam is on Sweep or off, so short bursts of Focus never lock you out. Numbers: `Balance.Spotlight`.

### Being attacked (keepers)

- Every Crawler attack is readable: it rears back for 0.45 s with a hiss, pauses 0.15 s, then lunges. Damage lands at the `Hit` marker (0.9 s, Animations tab).
- The server checks you are still within 5 studs (plus 1 of slack) at the moment of the hit, so stepping back at the last moment saves you.
- Getting hit: a quick flinch on the arms (Hit react, new P3), the camera jolt and darker edges from the VFX tab. You can keep shooting through it.

### Hits that feel fair at 10 updates a second

The server moves Crawlers 10 times a second and your phone shows them about 0.1 s behind, smoothed (see section 5). So the server looks back in time when it checks a shot: - The server keeps each Crawler's last 1 second of positions. - `FireRifle` also sends the time your screen showed (`workspace:GetServerTimeNow()` minus the 0.1 s smoothing delay). - The server tests the shot against where the Crawler was at that time, never more than 0.3 s back. - A climber moves 2.5 to 3.5 studs a second, so even without this it would be close. On the ground (8 to 11 a second) it matters.

---

## 3. Animation layers (R6)

### Priorities

Roblox plays higher priorities over lower ones, per joint. Order from low to high: Idle, Movement, Action, Action2, Action3, Action4 (Core sits under everything and is for Roblox's defaults).

| Priority | Keeper tracks | What it moves |
| --- | --- | --- |
| Idle | Idle | Whole body, the base |
| Movement | Walk, Sprint, Crouch walk, Fall | Legs and torso (arms too, but Action covers them) |
| Action | Rifle low ready, Rifle aim, Lantern raise | Arms only, posed and held |
| Action2 | Fire, Lever, Reload (start, insert, end, cancel), Fire flare | Arms only, one-shots |
| Action3 | Hit react | Arms and head, short |
| Action4 | Carry barrel, Pour, Use spotlight, Knocked down, Revive, Step turn | Whole body; stops everything under it |

**Rule:** only one Action4 track plays at a time. Starting one stops the others with a 0.15 s fade.

**Animate only the joints you mean to.** An arms-only clip must have no keys on the legs or torso, or it will freeze the walk under it.

### Aiming up and down without new animations

The arms point where the camera points by turning the joints' C0 in script, after the animation runs. Animations never touch C0, so the two stack cleanly.

| Joint | Share of the camera's up and down tilt |
| --- | --- |
| Right and Left Shoulder | 100% while the rifle or lantern is up, 30% otherwise |
| Neck | 40% |
| RootJoint (torso) | 20%, kept within 60 degrees |

Eased over 0.05 s. Each keeper sends their tilt to the others 10 times a second on an `UnreliableRemoteEvent` (late or lost updates don't matter here), and everyone eases toward the newest one.

### Fade times

| From | To | Fade |
| --- | --- | --- |
| Idle | Walk | 0.20 s |
| Walk | Sprint | blended by speed, not faded |
| Any | Crouch walk | 0.25 s |
| Low ready | Aim | 0.12 s |
| Aim | Low ready | 0.18 s |
| Any | Fire | 0.02 s in, 0.10 s out |
| Any | Reload start | 0.08 s |
| Reload | Reload cancel | 0.05 s |
| Any | Lantern raise | 0.15 s |
| Any | Hit react | 0.03 s in, 0.15 s out |
| Any | Knocked down | 0.05 s |
| Any | Use spotlight | 0.30 s |

`track:Play(fadeTime, weight, speed)` takes the fade, so these go straight into code.

### New animations this tab needs (proposed, added to the Animations tab)

Short clips that the feel above depends on. Each one supports something already in the game, so none adds a new feature.

| # | Name | Length | Loops | Priority | Notes | Markers |
| --- | --- | --- | --- | --- | --- | --- |
| P1 | Rifle low ready | pose | Holds | Action (arms) | Rifle across the body, muzzle down 30 degrees, both arms straight. What the arms do while walking. The list had no hold pose. | none |
| P2 | Rifle aim | pose | Holds | Action (arms) | Stock at the shoulder, both arms forward. Fire (#7) plays over it. | none |
| P3 | Keeper hit react | 0.25 s | No | Action3 | Shoulders jerk back from the hit side, head turns away. | none |
| P4 | Step turn | 0.4 s | No | Action4 | Two short shuffling steps to turn on the spot. | Step_L, Step_R |
| C8 | Crawler wall join | 0.6 s | No |  | From all fours on the ground, front arms slap onto the wall, body swings up flat. | Grip_L |
| C9 | Crawler side shift | 0.8 s | No |  | Moves one column sideways on the wall: reaches across with one arm, drags the body over. | Grip_L, Grip_R |
| C10 | Crawler lip hang | 1.6 s | Yes |  | Waiting under the balcony lip: hanging, head turning, one arm reaching up and back. | none |
| C11 | Crawler hit flinch | 0.25 s | No |  | Twists away from the hit side. Wall and ground versions. | none |
| C12 | Crawler slip | 0.35 s | No |  | One body hit on the wall: grip lost, slides 3 studs, grabs again. | Grip_L |
| C13 | Crawler lurk | 2.2 s | Yes |  | Waiting at the tower's foot: low, swaying, head tracking the balcony, a jaw click. | none |
| C14 | Crawler press flat | 0.4 s | No |  | Flattens against the wall as something falls past. | none |

### Crawler animation rules

- **Feet match the wall:** make the Climb loop (1.2 s) move the body 3 studs a cycle, which is 2.5 studs a second. That is night 1's climb speed, so nights 1 to 5 play it at speed 1.0, 1.1, 1.2, 1.3 and 1.4, and in the Sweep beam at half. Set `track:AdjustSpeed(climbSpeed / 2.5)`.
- **Never in step:** every Crawler starts its Climb and Walk loops at a random point (`track.TimePosition = math.random() * track.Length`) and gets its own speed between 93% and 107%. Twenty Crawlers moving in step is the single biggest thing that makes a horde look fake.
- Distance rules from the Performance tab stay: the nearest 12 animate at full rate, the rest lower, none past 120 studs.

---

## 4. The spotlight beam

The beam is four things working together: a real light that casts shadows, a second light for far away, a visible shaft in the fog, and lit rain inside it. Each phone builds the beam itself from the carriage position and aim it already gets (Tech tab).

### Global lighting

- `Lighting.LightingStyle = Realistic` (this replaced the old Technology choice between Future and ShadowMap).
- `Lighting.PrioritizeLightingQuality = true`. When a phone has to scale down, Roblox keeps lighting and shadows and gives up view distance first. The fog hides distance anyway, so this is the right trade for Daymark.
- Night: dark `Ambient`, cool `OutdoorAmbient` (about 40, 45, 55), low `Brightness`. The beam and the lamps are the only warm light.
- `Atmosphere` for the fog (Density about 0.45, Haze about 2.5, Glare 0, blue-gray Color), tuned so the view thins at 80 studs and is gone past 180 (World and Art).
- A `BloomEffect` (low intensity) so the lens, lamp and lanterns glow. Off on Low.

### Part 1: the key light (the one shadow light)

A `SpotLight` in the drum, pointing out of the lens, `Shadows = true`. It is the one shadow light in the game (Performance tab).

|  | Sweep | Focus |
| --- | --- | --- |
| Angle | 30 (Balance) | 8 (Balance) |
| Brightness | 6 | 14 |
| Color | warm white, about 255, 240, 215 | a little whiter |
| Switching | Angle and Brightness ease over 0.3 s (Balance) |  |
| Overheated (added Dec 15, 2026) |  | Eases back to the Sweep values over the same 0.3 s on its own |

**Range follows the hit.** Every frame, raycast from the lens along the aim (world and Crawlers only, up to 150 studs). Set `Range = math.clamp(hitDistance + 10, 20, 120)`. Lights can now reach 120 studs, but Roblox says a light's cost rises steeply with its range, so the light only reaches as far as it needs. Aimed down the wall, that is about 30 to 65 studs; aimed at the beach, near the 120 cap.

This is what makes it look right: climbers on the wall cast long shadows down the stone below them, the railing throws bars of shadow when you aim along the balcony, and wet stone catches bright highlights where the beam lands.

### Part 2: the far spot (no shadows)

Past about 100 studs the key light runs out. A second `SpotLight` with `Shadows = false` sits on an invisible anchored part on the beam's line, 25 studs short of the hit, pointing at it. Its angle is worked out so its pool is the same size as the main beam's would be:

```lua
local spotRadius = hitDistance * math.tan(math.rad(coneAngle / 2))
farLight.Angle = 2 * math.deg(math.atan(spotRadius / 25))
farLight.Range = 40
farLight.Enabled = hitDistance > 100
```

So the landing zones at 150 studs and the supply ship get a correctly sized pool of light. It counts as one of the "other lights" in the Performance budget.

### Part 3: the shaft (what makes it look volumetric)

Layered `Beam` objects from an attachment at the lens to an attachment at the hit point. Because the end sits on the hit, the shaft stops on the wall, the rock or the Crawler in the way, instead of passing through.

| Setting | Value |
| --- | --- |
| Layers | Low 2, Medium 4, High 6 (Performance tab) |
| FaceCamera | true on every layer, so it reads from every side |
| LightEmission | 1 (adds light, glows in the dark) |
| LightInfluence | 0 (the scene's light doesn't dim it) |
| Segments | 1 (it is straight, so more segments cost for nothing) |
| Texture | one soft gradient: clear edges, bright middle. TextureMode Stretch |
| Width0 | 2.6 (the lens) |
| Width1 | `2 * length * tan(angle / 2)` times the layer's size: 0.35, 0.6, 0.8, 1.0, 1.1, 1.25 |
| Transparency | a NumberSequence that starts at about 0.55 (inner) to 0.85 (outer) at the lens and reaches 1 at the end |
| High only | one extra layer with a faint noise texture and a slow `TextureSpeed`, so fog seems to drift through the light |

**Fading in the fog:** make the end of the Transparency curve depend on the length. A short beam onto the wall stays visible right to where it lands, so you see it hit. A long beam out to sea fades to nothing by about 120 studs, the way a real searchlight dies in fog. Rebuild the NumberSequence 10 times a second, not every frame. Roblox's docs don't say whether the Atmosphere fogs Beams, so set the curve so it looks right either way, and check it in Studio.

**The operator's view:** looking straight along a beam makes face-the-camera layers thin out to a line. The spotlight camera sits above and behind the drum (VFX tab), so it always looks down along the shaft at an angle. On top of that, a short extra layer covers the first 25 studs for the operator only.

### Part 4: rain and dust in the light

A `ParticleEmitter` on an invisible part that runs along the first 40 studs of the beam (cylinder shape, volume), with thin streaks that point along their motion, angled with the wind, `LightEmission` 1 and warm color. Rate: Low 0, Medium 40, High 90. Life 0.6 s. Now rain shows only where the light is, which is how it looks in real life, and the camera's own rain can stay dim.

### What the beam does to things

- **Crawler eyes:** each phone checks whether a Crawler's head is inside the beam cone (a cheap angle check, no raycast) and brightens its eye glints when it is. Eyes flare as the beam passes over them.
- **Wet skin:** give the Crawler's wet patches a low roughness in its SurfaceAppearance so the beam draws a bright highlight across them.
- **Silhouettes:** Crawlers are dark, so in front of the bright shaft they read as black shapes, with no extra effect. Skip `Highlight` outlines: the first one costs up to 1 ms on a phone's graphics chip and they would look like a video game, not a storm.
- **Focus hit spot:** a small bright glow and steam where the Focus beam lands (VFX tab).
- **Far glow in the fog:** when the hit is past 120 studs, a short, wide face-the-camera Beam at the hit point gives a soft glow, so you see where the light lands through the fog. Being a Beam, rocks in front of it still hide it.
- **Looking into the beam:** when another keeper's camera is inside the cone and facing the lens, the lens gets a bright glare. Being lit up by a friend should feel blinding for a moment.

### What it costs

| Piece | Cost | Kept cheap by |
| --- | --- | --- |
| Key light shadows | The most expensive thing in the scene | One only; range follows the hit, so it is short when aimed down the wall, where most of the fight is |
| Far spot | Small (no shadows) | Only on past 100 studs |
| Shaft layers | Cheap, but see-through layers covering much of the screen are slow on phones | 2 layers on Low; the operator's camera looks along it at an angle, so it rarely fills the screen |
| Rain in the beam | Small | Off on Low, 40 particles on Medium |
| Raycast | Tiny | One a frame, filtered to world and Crawlers |
| Bloom | Small | Off on Low |

If the old test phone drops under 30 with everything on, turn the key light's shadows off on Low first. That is the single biggest saving.

### The big lamp's beam

Unchanged: `Beam` objects with no shadows, turning on its own. Its brightness stays lower than the spotlight's so the player's own light always reads as the important one.

---

## 5. Climbers that don't look crowded

### The tower in numbers

- 60 studs from the yard to the balcony. 32 studs across at the base and 26 at the top, so the radius at height h is `16 - h / 20`.
- 8 lanes (Design Doc). Each lane is split into **2 columns**, so there are **16 columns**, one every 22.5 degrees. Columns sit about 6.3 studs apart at the base and 5.1 at the top.
- A climbing Crawler is about 6 studs long and about 4.5 across with its limbs spread.

### The spacing rules

| Rule | Value | What it prevents |
| --- | --- | --- |
| Gap in the same column | at least 8 studs between bodies (center to center) | One Crawler's head in another's back |
| Next-door columns | at least 3 studs higher or lower than each other | Two side by side at the same height, limbs crossing |
| Climbing in one column | 2 at most | Ladders of Crawlers |
| Climbing in one lane | 4 at most (2 per column) |  |
| Any two lanes side by side (a quarter of the tower) | 6 at most | A whole side buried |
| Whole tower | 24 at most (of the 40 alive) | A wall that is more Crawler than stone |
| Joining the same lane | 0.6 s apart at least | A group hitting the wall as one blob |
| Start delay when a group reaches the tower | random 0 to 0.4 s each | Lock-step starts |
| Speed per Crawler | random 93% to 107% | Rows that stay perfectly level |
| Under the spotlight carriage | the column it covers is closed above 54 studs | Crawlers climbing through the carriage |

The result looks like a loose, staggered pack: a few climbers spread across one side, offset in height, never touching.

### Where they go, step by step

1. **Reaching the tower:** pick the lane nearest to where it reaches the yard that has room. On Hard and Nightmare (LATER, Design Doc section 17) some pick the lane with room farthest from the spotlight instead, side-shift out of the beam, and rush together from the wait ring when the beam looks away. If none of the 3 nearest lanes has room, go to the **wait ring**.
2. **Wait ring:** 24 spots around the foot of the tower, 4 studs out from the wall, one every 15 degrees. The Crawler takes the free spot nearest its lane and plays Lurk (C13), low and swaying, looking up at the balcony. When room opens, the one that has waited longest goes first. Waiting Crawlers are fair targets, so the overflow turns into a reward for the shooters instead of a heap on the wall.
3. **Joining:** plays Wall join (C8), then takes its column's lowest slot.
4. **Climbing:** goes up at its climb speed (Balance) times its personal speed and any beam or oil effect.
5. **Catching up:** if the Crawler above it in the column is slower (held in the beam, say), it closes to 8 studs and matches its speed.
6. **Going around:** if it has been held up for 1.5 s and the other column of its lane, or the nearest column of the next lane, has room at its height, it side-shifts over (C9, 0.8 s). At most once every 4 s, so they don't dance.
7. **The lip:** the last 4 studs below the balcony. Only one Crawler at a time climbs over at each column; the next waits in Lip hang (C10) 3 studs lower. The lip is the scariest place on the tower and the easiest place to shoot it off (World and Art), so a short wait there is good.
8. **On the balcony:** Crawlers keep 3 studs apart. At most 3 attack one keeper at once (in front, behind, and from the rail side). The rest hang back 5 studs and sway, ready to step in.
9. **On the ground:** same 3-stud spacing in the yard and on the cliff paths, so a group coming up the beach spreads out instead of merging.

### Pseudo-code (CrawlerService, server)

```lua
-- WallSlots: a ModuleScript in ServerScriptService/Services
local Wall = require(ReplicatedStorage.Shared.Balance).Wall
local COLUMNS = 16

local lastJoin = {} -- lastJoin[lane] = time the last Crawler joined that lane
local columns = {} -- columns[c] = list of climbing Crawlers, sorted low to high
for c = 1, COLUMNS do columns[c] = {} end

local function laneOf(c) return math.ceil(c / 2) end
local function neighbours(c) return { (c - 2) % COLUMNS + 1, c % COLUMNS + 1 } end

local function countLane(lane)
    return #columns[lane * 2 - 1] + #columns[lane * 2]
end

local function lowestHeight(c)
    local list = columns[c]
    return list[1] and list[1].height or math.huge
end

local function canJoin(c, now)
    local lane = laneOf(c)
    local nextLane = lane % 8 + 1
    local prevLane = (lane - 2) % 8 + 1
    if #columns[c] >= Wall.perColumn then return false end
    if countLane(lane) >= Wall.perLane then return false end
    if countLane(lane) + math.max(countLane(nextLane), countLane(prevLane)) >= Wall.perQuarter then return false end
    if totalOnWall() >= Wall.perTower then return false end
    if lowestHeight(c) < Wall.sameColumnGap then return false end -- last one hasn't climbed far enough yet
    for _, n in neighbours(c) do
        if lowestHeight(n) < Wall.neighbourStagger then return false end -- next door is right at the bottom too
    end
    if now - (lastJoin[lane] or 0) < Wall.laneJoinGap then return false end
    return true -- the carriage only closes the top of a column, checked while climbing
end

local function pickColumn(crawler, now)
    -- try the columns of the 3 nearest lanes, nearest first
    for _, c in columnsNearest(crawler.position, 6) do
        if canJoin(c, now) then
            lastJoin[laneOf(c)] = now
            return c
        end
    end
    return nil -- go to the wait ring
end

-- Each server step (10 a second), for every climbing Crawler, highest first:
local function stepClimber(cr, dt)
    local speed = cr.climbSpeed * cr.personalSpeed * lightFactor(cr) * oilFactor()
    local above = cr.above -- the next Crawler up in the same column, or nil
    local limit = Wall.topHeight
    if above then limit = above.height - Wall.sameColumnGap end
    if carriageBlocks(cr.column) then limit = math.min(limit, Wall.carriageCloseHeight) end
    if lipBusy(cr.column) then limit = math.min(limit, Wall.topHeight - Wall.lipWait) end

    local wanted = cr.height + speed * dt
    if wanted > limit then
        wanted = limit
        cr.heldFor += dt
    else
        cr.heldFor = 0
    end
    cr.height = wanted

    if cr.heldFor > Wall.shiftAfter and time() - cr.lastShift > Wall.shiftCooldown then
        local side = freeSideColumn(cr) -- other column of the lane, or nearest of the next lane, with room at cr.height
        if side then startSideShift(cr, side) end
    end
    if cr.height >= Wall.topHeight then startClimbOver(cr) end
end
```

Helpers like `totalOnWall`, `columnsNearest`, `freeSideColumn`, `lipBusy` and `carriageBlocks` are small loops over the 16 columns. With at most 24 climbers, the whole wall update is a few hundred checks a step, nothing for the server.

### How Crawlers reach your screen (changed from the Tech tab)

The Tech tab moved Crawler models with `PivotTo` on the server and smoothed them on the client. Parts the server moves arrive in jumps, and a phone can't smooth them in between. So instead: - **The server** keeps each Crawler as data (state, column, height, sideways offset, or a ground position) and one invisible, anchored hitbox model (head and body parts) that it moves 10 times a second with one `workspace:BulkMoveTo` call for all of them. Shots and the lantern are checked against these. - **It sends** the data 10 times a second on an `UnreliableRemoteEvent` (a lost update is replaced 0.1 s later anyway). On the wall that is three numbers per Crawler. - **Each phone** draws its own Crawler models from a pool and places them 0.1 s behind the newest update, moving them smoothly between the last two. On the wall it moves them along the column (height and angle), so they slide up the stone instead of cutting through the curve of the tower. Wall placement: `CFrame` from the column's angle, the height, and the tower's radius at that height, facing the wall with the belly pressed flat. - Big events (died, knocked off, climbed over, started attacking) go on a normal reliable `RemoteEvent` so they never get lost. - **Shades (from night 2, added Dec 15, 2026)** use the same columns, caps and spacing as Crawlers and count toward every limit above.

### Finding Shades (added Dec 16, 2026, Nicholas)

Flares alone made Shades too hard to find in fog. Two things help, and both should feel like the storm giving it away, not a game marker: - **Marked outline:** once any light touches a Shade, every keeper sees it for 5 s as a faint pale gray shape through the fog and rain, about 75% see-through, with its eye glints dim. Build it as the Shade's own fog mesh switched to a pale Neon look while `MarkedUntil` hasn't passed, not a `Highlight` (section 4 skips those: up to 1 ms on a phone and a video game look). It holds for 4 s and fades over the last 1 s; light on it again restarts it. The tower and rocks still hide it. - **Rain on it:** in the dark, rain splashes in small gray specks off its head and shoulders, about 12 a second, so a moving shape shows against the wall if you look for it. Drawn only within 80 studs of your camera. Lightning does not light Shades up. - **Order on screen:** in light, the full fog body (as before). Light gone: the body fades over 1 s and the outline carries on to 5 s. No light yet: only the rain and the wet slaps.

---

## 6. Test it

Part of build steps 2 and 3, on the real phones from the Performance tab. 1. **Feel test:** hand the phone to someone new. After 2 minutes ask: "Did it feel heavy or floaty? Did shots feel like they landed?" Any "floaty" means the start and stop times are too short. 2. **Crowd test:** 4 players, night 5, wave 3, everything on. Record the tower from the yard and from the balcony. Pause the video every 5 s: no two Crawlers should touch, no column should hold more than 2, and the wait ring should empty within a few seconds of room opening. 3. **Beam test:** aim the beam straight down the wall, along the balcony, at the beach, and out at a landing zone. Each time the shaft should end on what it hits, the lit pool should sit where the shaft ends, and climbers should cast shadows down the wall. 4. **Hold and bob test (Dec 15):** walk, strafe and sprint on a phone with your right thumb off the screen: the view must not turn at all. Hold Fire for 6 shots on a phone and check the climb is easy to pull down. Walk, sprint, crouch and carry past a pole: the bob should match the feet, and Reduced and Off should feel calm to someone who gets motion sick. 5. **Shade test (Dec 16):** night 2, wave 3, in the darkest fog setting. One keeper sweeps, another stays on the rail with the rifle. The rifle keeper should see each Shade's outline as soon as the beam touches it, and a third player should spot at least one by its rain splashes before any light finds it. 6. **Frame test:** the worst case from the Performance tab, with the spotlight on Focus aimed down the wall. Log the lowest frame rate with the key light's shadows on and off on Low.

## Assumed here (not in any note yet)

The start and stop times, the camera numbers, the head bob and small motion numbers, crouch's 80% recoil and 0.6 degree spread, spread and recoil, hitstop lengths, the 3-stud and 8-stud spacing, the wall caps (2, 4, 6, 24), the wait ring, the climb clip moving 3 studs a cycle, fall gravity 120, beam brightness and layer sizes, and the Crawler sizes on the wall. All are starting values for playtests.

# Daymark - Salvage (the dawn upgrades)

Made Dec 14, 2026. **Salvage** is the name for the dawn upgrades. At dawn, the sea washes things up on the rocks: crates, wreckage, strange objects. The team votes on 1 of 3 pieces of salvage. It replaced the 8 dawn cards, and since Dec 15, 2026 every note uses it (Design Doc section 8, Game Plan, Core Loop, Tech).

## Rarity

| Rarity | Chance per slot | What it does | Look on the vote screen |
| --- | --- | --- | --- |
| Flotsam (common) | 60% | Small number boost | Plain driftwood and rope |
| Cargo (uncommon) | 27% | Bigger boost, or a small new trick | Stamped wooden crate |
| Treasure (rare) | 10% | Changes how something works | Brass and glass, faint gold glint |
| Relic (legendary) | 3% | Changes the night | Old, strange, barnacle-covered, faint green glow |
| Cursed (special) | 1 slot in 5 may be cursed | Very strong, with a real downside | Black water dripping off it |

Rules: - The same piece can't show twice in one vote. Flotsam pieces can stack across nights (two Brighter Lamps = brighter again). Treasure and Relics can't stack. - Common pieces only change numbers. Anything rarer adds something new. That keeps commons quick to build and rare ones exciting. - Every piece needs a name, one line of description and one clear icon. If it needs two lines to explain, cut it. - Phones and new players: no piece may need a new button.

## Flotsam (common)

| Name | Effect |
| --- | --- |
| Polished Lens | Spotlight beam reaches 15% farther |
| Wide Reflector | Sweep beam 20% wider |
| Hotter Wick | Focus beam burns 15% faster |
| Spare Tank | Oil gauge holds 15% more |
| Tight Seals | Lamp uses 10% less oil |
| Dry Matches | Lantern recharges 20% faster |
| Long Chimney | Lantern reaches 20% farther |
| Oiled Lever | Rifle reloads 20% faster |
| Heavy Rounds | Rifle body shots do 15% more damage |
| Good Boots | Walk 10% faster |
| Strong Back | Carry the barrel 15% faster |
| Wool Coat | Take 10% less damage |
| Strong Coffee | Revive 25% faster |

## Cargo (uncommon)

| Name | Effect |
| --- | --- |
| Signal Rockets | Ship arrives 30% faster after you call it |
| Second Barrel | Each ship drops 2 barrels instead of 1 |
| Iron Shutters | Creatures climb 15% slower on all lanes |
| Shell Belt | Carry 3 flares instead of 2 (flares only light areas since Dec 15, 2026) |
| Long Fuse | Flares burn and light the area for 15 seconds instead of 10 |
| Cold Lens | Focus beam heats up 30% slower |
| Rope Line | A rope from the balcony to the yard lets you slide down fast (carry trip only one way) |
| Smelling Salts | Downed keepers can wait 45 seconds instead of 30 |
| Night Eyes | Eye glints show farther in the fog |

## Treasure (rare)

| Name | Effect |
| --- | --- |
| Prism Lens | The Focus beam splits and also hits creatures right beside the target |
| Burning Oil | The lantern leaves a patch of burning ground for 3 seconds |
| Piercing Rounds | Every 5th rifle shot goes through and hits the creature behind it (renamed from Long Barrel on Dec 15, 2026, so it isn't confused with the workbench barrel) |
| Hand Pump | Pour oil twice as fast, and the generator refills a little by itself |
| Keeper's Whistle | Revive from 3 times farther away by holding the button |
| Salt Rounds | A rifle headshot knocks off every creature on that lane, not just one |
| Second Wind | Once per night, when downed, you get back up by yourself after 5 seconds |

## Relic (legendary)

| Name | Effect |
| --- | --- |
| The Old Keeper's Log | Shows the next 2 landing zones before the wave starts |
| Drowned Bell | Ring it once per night (at the generator): every creature on the walls falls off |
| Lightning Rod | Every lightning strike burns the creatures on the lane it lands near |
| The Second Lamp | A smaller spotlight turns on by itself on the balcony and sweeps slowly |

## Cursed (special)

| Name | Good | Bad |
| --- | --- | --- |
| Black Oil | Lamp beam 40% stronger | Oil drains 40% faster |
| Drowned Man's Coat | Take 30% less damage | Can't sprint |
| Siren Shell | Creatures die 25% faster | Twice as many creatures on the next night |
| Broken Compass | Ship arrives instantly | It docks at a random spot on the shore, not the harbor |
| Hungry Lantern | Lantern burns twice as hard | It drains your health a little while raised |

## For version 1

Build only: all 13 Flotsam, 4 Cargo (Second Barrel, Iron Shutters, Shell Belt, Long Fuse), 2 Treasure (Prism Lens, Salt Rounds) and 1 Relic (Drowned Bell). That's 20, enough to feel varied. Add Cursed and the rest after the first playtests, a few at a time.

# Daymark - Balance

Made Dec 14, 2026. Every gameplay number for version 1 in one place, built on the Design Doc, Salvage, World and Art, Animations and Tech notes. Where those notes already give a number, it is kept here unchanged. Everything new is a starting value to tune in playtests. The same numbers sit in `Balance.lua` (bottom of this tab), a ModuleScript that goes in `ReplicatedStorage/Shared` beside `Config.lua`.

> If a number here and the Design Doc disagree, the Design Doc wins. Change it there first, then here.

## The main levers

Change one at a time, in steps of 10 to 20%, and play it on a phone after each change.

1. **Crawler count per wave and the player multiplier:** the biggest difficulty knob. Too easy: raise counts. Too hard with friends but fine solo: lower the 3 and 4 player multipliers.
2. **Climb speed:** how many seconds the team has to knock a climber off. 60 studs of tower takes 24 s on night 1 and 17 s on night 5.
3. **Focus oil burn and Focus heat:** decides how many ship runs a night needs. Target: one run most nights, two if the team leans on Focus.
4. **Ship guide time and lull length:** how tense the oil run is. Longer guide time pulls the spotlight away from the fight for longer.
5. **Rifle body damage (35) and the light bonus (x1.25):** the breakpoint lever. Under 40 body damage, a Crawler takes 3 body shots even in light. At 40 or more it takes 2 in light. Keep the standard rifle under 40 so Heavy Rounds and the Long Barrel part feel different.
6. **Coins payouts against part prices:** how many runs a part takes.
7. **Difficulty (added Dec 16, 2026):** tune Normal first, then Easy. Hard and Nightmare change Normal's numbers and add smarter creature rules, so they follow it. If Nightmare night 1 is lost by teams that won Hard, ease the hit damage (50) or the barrel (60) before the counts.

## A night (about 4 minutes, changed Dec 16, 2026)

Nicholas's call (Dec 16, 2026): a run is **5 nights of about 4 minutes**, with a salvage vote at each of the 4 dawns between them. It was 3 nights of about 5 to 6 minutes with 2 votes.

| Part | Seconds | From |
| --- | --- | --- |
| Dusk | 15 | was 20 |
| Wave 1 | about 50 (40 s of spawning, then the last climbers) | was about 65 |
| Lull | 15 | was 20 |
| Wave 2 | about 62 (50 s of spawning) | was about 85 |
| Lull | 15 | was 20 |
| Wave 3 | about 75 (60 s of spawning) | was about 105 |
| Dawn moment | 6 | Moments |
| Salvage vote | 15 (whole shot about 25) | Design Doc, Moments |

That is about 3.9 minutes of dusk, waves and lulls, and about 4.3 with the salvage shot. The last night has no vote. A run of 5 nights is about 21 minutes. **Check it in the first playtest (build steps 5 and 6):** if nights feel long, shorten spawn windows first; if they feel rushed, lengthen the lulls.

A wave ends when its last Crawler dies, so these lengths are targets, not timers. Win after 5 nights.

**At dawn (assumed):** oil, lamp health, flares and keeper health all go back to full, and anyone out comes back. That keeps each night its own fight. If nights should carry over, change `dawnRefills` in the config.

## Waves by night (1 player numbers, changed Dec 16, 2026 for 5 nights)

| Night | Wave | Creatures | Of them Shades | Zones in wave | Most open at once | Rise together | One group every |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 5 | 0 | 1 | 1 | 1 | 8.0 s |
| 1 | 2 | 7 | 0 | 2 | 1 (one after the other) | 1 | 7.1 s |
| 1 | 3 | 10 | 0 | 2 | 1 (one after the other) | 2 | 12.0 s |
| 2 | 1 | 7 | 0 | 1 | 1 | 2 | 11.4 s |
| 2 | 2 | 10 | 0 | 2 | 2 | 2 | 10.0 s |
| 2 | 3 | 13 | 2 | 3 | 2, a third opens half way | 2 | 9.2 s |
| 3 | 1 | 8 | 0 | 2 | 2 | 2 | 10.0 s |
| 3 | 2 | 12 | 2 | 2 | 2 | 2 | 8.3 s |
| 3 | 3 | 16 | 3 | 3 | 2, a third opens half way | 2 | 7.5 s |
| 4 | 1 | 9 | 0 | 2 | 2 | 2 | 8.9 s |
| 4 | 2 | 14 | 3 | 3 | 2, a third opens half way | 3 | 10.7 s |
| 4 | 3 | 19 | 4 | 3 | 3 | 3 | 9.5 s |
| 5 | 1 | 10 | 0 | 2 | 2 | 3 | 12.0 s |
| 5 | 2 | 16 | 4 | 3 | 3 | 3 | 9.4 s |
| 5 | 3 | 22 | 6 | 3 | 3 | 3 | 8.2 s |

Night totals for 1 player: 22, 30, 36, 42 and 48 creatures, 178 a run (was 28, 44 and 60 over 3 nights). Night 1 is as busy as before while it lasts. Night 5's last wave is about 18% busier than the old night 3's, because a team has 4 pieces of salvage by then instead of 2. Shades rise in their own groups from the same zones and count toward the wave total.

**Spawning rules (from the Design Doc, unchanged):** every zone glows and bubbles for 3 s before anything rises. Two zones in one wave are never next to each other, and never more than 3 open at once. At most 40 Crawlers alive; spawning pauses at the cap.

**South (harbor) side chance per zone:** night 1: 1 in 8 (Design Doc). Then 18%, 22% and 26% on nights 2 to 4, and 3 in 10 on night 5.

## Scaling for 1 to 4 players

|  | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Crawler count | x1.0 | x1.7 | x2.3 | x2.9 |
| Spawn window | x1.15 (longer waves) | x1.0 | x1.0 | x1.0 |
| Open zones (from night 2) | 1 fewer, at least 1 | as listed | as listed | 1 more, at most 3 |
| Ship answers the signal gun | 2 s | 3 s | 3 s | 3 s |
| Beam time to bring the ship in | 6 s | 10 s | 10 s | 10 s |
| New creatures while a keeper carries a barrel | x0.5 rate | x1.0 | x1.0 | x1.0 |

**Solo safety net (added Dec 15, 2026):** from the moment a solo keeper picks up a barrel until it is poured or dropped, the time between new groups doubles (`soloCarrySpawnRate = 0.5`). Spawning never pauses, and creatures already out move at full speed, so the trip stays tense but can't end the run on its own. The wave still has the same count, so it simply lasts a little longer.

Crawler health never scales, so a headshot always kills. Each extra keeper adds a little less than a full share, because friends also cover the spotlight and the oil run.

**Night 5, wave 3 by player count:** 22, 37, 51 and 64 creatures. That is one kill about every 3.1 s solo and about every 3.8 s per keeper with four.

## Crawler

| Stat | Value | Notes |
| --- | --- | --- |
| Health | 100 | Design Doc. Same every night. |
| Speed on the ground | 8 / 9 / 10 / 10.5 / 11 | Nights 1 to 5 |
| Climb speed | 2.5 / 2.75 / 3.0 / 3.25 / 3.5 | 24 / 22 / 20 / 18 / 17 s up the 60 stud tower |
| In the Sweep beam | x0.5 speed |  |
| In the Focus beam | x0.2 speed | plays the stunned loop |
| Oil under 15% / oil at 0 | climbs x1.2 / x1.3 | Moments: low oil makes them faster |
| Knocked off the wall | 2 body hits or 1 headshot; 1 body hit above 45 studs | Design Doc (top 15 studs added Dec 16, 2026, section 17). The fall always kills. |
| Head hitbox | 1.6 wide, 1.5 deep, 2.1 long | About 1.5 times the head model each way, so steep shots from the balcony land (Design Doc, Dec 15, 2026) |
| Body hitbox | 2.0 wide, 1.4 deep, 4.5 long | Arms and legs don't count. Touch players: both x1.15 |
| One body hit on the wall | slides 3 studs down |  |
| Attack on a keeper | 20 damage, every 1.6 s, reach 5 | lunge lands 0.9 s in (Animations) |
| Attack on the lamp | 8 lamp health, every 1.5 s | one Crawler alone puts out a full lamp in about 19 s |
| After climbing over | goes for the nearest keeper within 12 studs, otherwise the lamp |  |
| Lantern push back | 4 studs a second |  |

Time from rising to the rail: about 37 s on night 1 and 26 s on night 5, plus the 3 s warning.

### Room on the tower (added Dec 14, 2026)

So climbers never pile up, the tower has limits on how many climb at once. Rules and pseudo-code are in the Feel tab, section 5.

| Limit | Value |
| --- | --- |
| Columns | 16 (2 per lane) |
| In one column | 2, at least 8 studs apart |
| In one lane | 4 |
| On any quarter of the tower | 6 |
| On the whole tower | 24 (of the 40 alive) |
| Next-door columns | at least 3 studs higher or lower |
| Joining one lane | 0.6 s apart |
| Waiting at the foot | 24 spots, first come first up |

**Effect on difficulty:** solo and 2 players rarely reach these caps. With 4 players on night 5, wave 3 (64 creatures in 60 s), about 18 climb at once on average and more when groups land, so some wait at the foot. That slows how fast they reach the rail a little, but the waiting ones are easy shots, so it should feel fair. If the hardest night gets easier than wanted, raise `perTower` before raising counts.

### Shade (version 1 from night 2, added Dec 15, 2026)

| Stat | Value |
| --- | --- |
| Health | 70: 2 body shots or 1 headshot |
| Speed on the ground / climbing | same as a Crawler that night |
| Hitboxes, attacks, wall slots | same as a Crawler |
| Shows | only inside the spotlight beam, a flare's light or a lantern cone; fades in over 0.2 s, stays 1 s after the light leaves |
| Marked (added Dec 16, 2026) | once any light touches it, every keeper sees a faint outline of it through the fog for 5 s; light again restarts the 5 s. Not through the tower or rock |
| Rain (added Dec 16, 2026) | rain splashes off its head and shoulders even in the dark, drawn within 80 studs of the camera. Lightning does not reveal it |
| When (changed Dec 16, 2026) | night 2 wave 3: 2. Night 3 waves 2 and 3: 2 and 3. Night 4: 3 and 4. Night 5: 4 and 6. 24 a run (solo numbers, scaled like Crawlers) |

**LATER enemies (drafts, do not build yet):** Leaper 80 health, jumps lanes every 4 s. Smasher 400 health, 5 body hits to knock off, double lamp damage. Spitter 120 health, stays 90 studs out, dims a light 30% for 5 s. Tide Beast: 4 weak spots of 300 health, plus 150 each per extra keeper.

## Keepers

| Stat | Value |
| --- | --- |
| Health | 100, heals 5 a second after 8 s without a hit |
| Walk / sprint / crouch | 16 / 24 / 8 (World and Art: 260 studs to the dock is 16 s walking, 11 s sprinting) |
| Carrying a barrel | 10 (World and Art) |
| Sprint | 6 s of stamina, refills in 8 s |
| Downed | 30 s to be revived (Design Doc), crawls at 3, lantern at half strength |
| Revive | 3 s hold (Design Doc), back with 30 health |
| Solo | one self-revive a night, 5 s (Design Doc) |

## Lamp and oil

| Number | Value |
| --- | --- |
| Lamp health | 100. Zero ends the run. |
| Oil tank | 100 |
| Lamp burn, always | 0.23 a second (raised Dec 16, 2026 for 4 minute nights) |
| Spotlight on Sweep | 0.30 a second more |
| Spotlight on Focus | 1.10 a second more |
| Under 30% | lamp flickers, beam reaches 85% as far (Moments) |
| Under 15% | beam reaches 65% as far, Crawlers climb 20% faster (Moments) |
| At 0 | lamp dark, no spotlight, lamp loses 1 health a second, Crawlers climb 30% faster |
| One barrel | fills the tank back to full (Moments: "Lamp back to full") |
| Pouring | 2.5 s (Animations) |

**How long a full tank lasts:** lamp only, about 7 minutes. Sweep on the whole time, about 3.1 minutes. Focus held the whole time (if heat allowed it), about 1.3 minutes. A team that sweeps 40% of the night and focuses 15% burns about 120 oil in the 3.9 minutes of dusk, waves and lulls, so each night still needs one ship run, usually in wave 2 or 3. The burn rates went up by about 35% on Dec 16, 2026 so the 4 minute nights keep the oil run.

## Spotlight

| Number | Value |
| --- | --- |
| Rolling half way round the rail | 4 s (Design Doc) |
| Reach | 150 studs, out to the landing zones (World and Art) |
| Sweep beam | 30 degree cone, slows, reveals |
| Focus beam | 8 degree cone, 40 damage a second (Design Doc) |
| Switching mode | 0.3 s |
| Focus heat | 6 s of Focus overheats it; cools from hot to cold in 4 s; Focus unlocks again at 40% heat |
| Light bonus | everything does 25% more damage inside the beam or a flare's light (Design Doc) |

## Weapons

|  | Body | Head | Other |
| --- | --- | --- | --- |
| Keeper's Rifle | 35 | 100 | 6 rounds, one shot every 0.5 s (also when Fire is held), reach 250, ammo unlimited |
| Lantern | 20 a second | same | 12 studs, 50 degree cone, 4 s of burn, recharges in 6 s |
| Spotlight Focus | 40 a second | same | see above |
| Flare (direct hit) | 15 | 15 | lights 20 studs around it for 10 s, 2 per keeper, only for light (it no longer calls the ship) |

**Rifle reload (Animations):** 0.3 s to start, 0.5 s a round, 0.35 s to finish. From empty about 3.6 s, one round about 1.15 s. Firing cancels it in 0.15 s.

**Shots to kill a Crawler on the balcony or the ground:**

| Rifle | Out of light | In light |
| --- | --- | --- |
| Standard (35) | 3 | 3 |
| With Heavy Rounds (40) | 3 | 2 |
| Long Barrel part (40) | 3 | 2 |
| Carbine Barrel part (35 now) | 3 | 3 |
| Any mix at the cap (49) | 3 | 2 |

On the wall it is always 2 body hits or 1 headshot, because the fall kills. Body damage from any mix of parts and salvage is capped at 49 (Dec 15, 2026), so no rifle drops below 3 body shots outside light. A maxed rifle (Design Doc section 8, the Marksman build with every upgrade) does about 43 damage a second over a full tube and its reload, against about 32 for the standard rifle.

## The supply ship

| Step | Seconds |
| --- | --- |
| Fire the signal gun on the balcony rail, harbor side | 1 |
| Horn answers | 3 (Moments), solo 2 |
| Beam on the ship until it docks | 10 (Design Doc), solo 6. Progress is kept if the beam leaves it. |
| Waits at the dock | 60, horn 15 s before it leaves |
| Down to the dock, sprinting | 11 (World and Art) |
| Pick up | about 1 |
| Back up, carrying | 26 (World and Art) |
| Pour | 2.5 |

One ship at a time, one barrel each. **Signal gun (changed Dec 15, 2026):** any keeper can fire it, but not while carrying a barrel or downed. It is locked while a ship is coming or docked (its button reads "Ship already coming"), and until every barrel from the last ship has been poured or left with the ship ("Pour the last barrel first", `lockUntilBarrelsPoured`), so barrels can't be stacked at the generator. No cooldown. Handheld flares are only for light and stack. A dropped barrel stays where it fell until dawn. A whole run from signal gun to full lamp is about 55 s, so a run started in a 15 s lull always spills into the next wave. That is on purpose. If solo feels unfair, the lever is the solo lull or the solo guide time.

## Salvage at dawn

- 3 pieces per vote, 4 votes per winning run (after nights 1 to 4, changed Dec 16, 2026).
- Chance per piece (Salvage note): Flotsam 60%, Cargo 27%, Treasure 10%, Relic 3%. Pick the rarity, then a piece of that rarity not already in this vote and not a Treasure or Relic the team owns. If none is left, drop one rarity.
- About 1 vote in 3 shows a Treasure or Relic. About 4 winning runs in 5 see at least one (was 4 in 7 with 2 votes).
- Flotsam adds up: two Polished Lens is +30%.
- Cursed pieces: LATER, at about 1 vote in 5.
- The 20 version 1 pieces and their numbers are in the config below, exactly as the Salvage note gives them.
- Shell Belt and Long Fuse keep their numbers. Since Dec 15, 2026 flares only light areas, so both are now light pieces and never decide whether the team can call the ship.

## Difficulty, grades and the run report (added Dec 16, 2026)

Design Doc section 17 (Nicholas's call, rewritten Dec 16, 2026 so each step scales much harder, like The Last of Us). Normal is every number in this tab. Easy (version 1) and Hard and Nightmare (LATER) change it as below.

|  | Easy | Normal | Hard (LATER) | Nightmare (LATER) |
| --- | --- | --- | --- | --- |
| Creature count | x0.6 | x1 | x1.5 | x2 |
| Shades | x0.5, from night 3 | as listed | x1.5, from night 2 wave 1 | x2, from night 1 wave 2 |
| Group size from one zone | -1, at least 1 | as listed | +1 | +2 |
| Climb and ground speed | x0.85 | x1 | x1.15 | x1.3 |
| Open zones | 1 fewer, at least 1 | as listed | 1 more from night 2, at most 3 | 1 more from night 1, 2 more from night 4, at most 4 |
| Lull between waves | 20 s | 15 s | 10 s | 6 s |
| Picks the darkest lane | never | never | 50% | 85%, groups of 4+ split |
| Side-shifts out of Sweep after | never | never | 1.5 s | 0.5 s |
| Sweep slow | 0.5 | 0.5 | 0.5 | 0.7 |
| Rush from the foot when the beam leaves | never | never | 4 waiting | 3 waiting |
| Goes for a keeper within | 6 studs | 12 | 18, carrying, reviving or reloading first | 24, the same, and 1 in 8 chase a barrel carrier |
| Shade stays visible after light | 2 s | 1 s | 0.5 s | 0 s |
| Shade steps out of light after | never | never | 1 s | 0.3 s |
| Shade outline for the team | 8 s | 5 s | 2 s | off |
| Shade rain splashes drawn within | 80 studs | 80 | 60 | 40 |
| Flare flinch | 0.8 s | 0.6 s | 0.3 s | 0 |
| Lantern push-back | 5 | 4 | 3 | 2 |
| Crawler hit on a keeper | 12 | 20 | 34 | 50 |
| Attack cooldown | 2.0 s | 1.6 s | 1.3 s | 1.0 s |
| Lamp damage per hit | 5 | 8 | 12 | 16 |
| Health regen | after 6 s, 8/s | after 8 s, 5/s | after 12 s, 3/s, up to 60 | none until dawn |
| Revive time, health after | 2 s, 50 | 3 s, 30 | 4 s, 25 | 5 s, 15 |
| Downed time | 45 s | 30 s | 20 s | 15 s |
| Solo self-revives a night | 2 | 1 | 1 (8 s) | 0 |
| Lamp mended at dawn | to full | to full | +50 | +25 |
| Oil burn, lamp and spotlight | x0.8 | x1 | x1.25 | x1.5 |
| Oil at dawn | 100% | 100% | 60% | 35% |
| One barrel adds | full tank | full tank | 80 | 60 |
| Ship guide time | x0.75 | x1 | x1.3 | x1.6 |
| Ship dock wait | 75 s | 60 s | 40 s | 25 s |
| Flares a night | 3 | 2 | 1 | 1 |
| Salvage pieces to pick from | 3, one Cargo or better | 3 | 2 | 2, Treasure and Relic half as likely |
| Zone glow and warning | bright, 4 s, lightning always | 3 s | faint, 2 s | none (sound only), 2 s |
| Downed marker, hit cross | on | on | on | off |
| Win pays (LATER) | 125 | 250 | 400 | 625 |

They stack with the player scaling above (counts multiply). Creature health, the rifle, knock-off rules, unlimited rounds, the wall limits and `maxAliveCrawlers` (40) never change.

**Night 5, wave 3 with 4 keepers:** about 38 creatures on Easy, 64 on Normal, about 96 on Hard and about 128 on Nightmare. Above 40 alive, spawning waits, so on Hard and Nightmare the wave lasts longer rather than putting more on the tower at once.

**Why these numbers:** on Normal a keeper takes 5 hits to go down and gets health back between fights. On Hard it is 3 hits and only back to 60, so one mistake carries. On Nightmare 2 hits down you and nothing comes back until dawn, so the team has to keep creatures off the balcony, not fight them there. A barrel that adds only 60 on Nightmare, with a third of a tank at dawn, means two or three ships a night instead of about one, and every ship pulls the beam off the wall for 16 s.

**Pings (version 1, every difficulty):** range 250 studs. A plain marker on the spot for 6 s; the spotlight, an oil barrel or the generator (within 3 degrees) get tagged for 8 s, a barrel until poured. One up per keeper. 3 in 5 s, then a 4 s rest. Hidden in solo.

**Night grade:** start at 90, plus the team headshot rate x20 (at most 10), minus 1 a point of lamp health lost, minus 25 x keepers downed / keepers in the night, minus 5 a ship after the first, minus 15 if the oil hit 0. S 90 and up, A 75, B 55, C below. Same on every difficulty.

**Run report bests:** headshot rate needs at least 20 rifle hits in the run, oil per kill at least 10 spotlight kills, lamp damage counts won runs only. Kept per difficulty.

**Knock-off height:** above 45 studs (the top 15 of the wall), one body hit knocks a climber off. Below, two.

## Coins and the workbench (LATER)

Rewritten Dec 16, 2026 (Design Doc section 8): payouts worked out from the part and upgrade prices, for the run of 5 nights of about 4 minutes.

| Coins | Amount | Notes |
| --- | --- | --- |
| Each wave cleared, every night | 5 | Team pay, 75 in a full run |
| Dawn after nights 1 to 5 | 10 / 15 / 20 / 25 / 30 | Team pay, 100 in a full run. Replaces the flat 15 a dawn (the 15 or 25 question) |
| Seeing the dawn after night 5 | 75 | Team pay. Raised from 50 on Dec 16, 2026 when personal bonuses were dropped |
| Difficulty | Easy: waves 3, dawns 5 / 8 / 10 / 12 / 15, win 30. Hard: waves 6, dawns 15 / 20 / 30 / 40 / 45, win 160. Nightmare: waves 7, dawns 20 / 30 / 40 / 50 / 60, win 320 | A win pays 125 / 250 / 400 / 625. Most of the extra is in the dawns and the win, so early losses on Hard or Nightmare never pay better than winning Normal (changed Dec 16, 2026) |
| A night where the keeper did nothing | no wave or dawn pay that night | No shot, spotlight, barrel or revive all night |
| Full winning run | 250 | Nicholas's call. No personal bonuses for headshots, barrels or revives (Nicholas, Dec 16, 2026) |
| Losing on night 2 after 2 waves | 35 |  |
| Losing on night 4 after 2 waves | 100 |  |

**Per run:** a typical player wins about 1 run in 3 and earns about 134 coins a run, about 470 an hour, counting shorter lost runs and 2 minutes in the lobby between runs. A regular who wins 3 in 5 earns about 187 a run, about 555 an hour. The mix assumed for a typical player: 33% wins, then 15%, 17%, 15%, 12% and 8% of runs lost on nights 5, 4, 3, 2 and 1.

| Item | Price | Winning runs | Typical runs |
| --- | --- | --- | --- |
| Long Barrel or Large Loop Lever | 105 | 0.4 | 0.8 |
| Long Tube or Brass Scope | 90 | 0.4 | 0.7 |
| Carbine Barrel, Octagon Barrel, any stock | 75 | 0.3 | 0.6 |
| Quick-load Tube or Short-Throw Lever | 70 | 0.3 | 0.5 |
| Ghost Ring, Tang Peep or any grip | 60 | 0.2 | 0.4 |
| Coin upgrade, levels 1 to 5 (each of 4 tracks) | 30 / 45 / 70 / 100 / 135 | 0.1 / 0.2 / 0.3 / 0.4 / 0.5 | 0.2 / 0.3 / 0.5 / 0.7 / 1 |
| Wood stain | 100 | 0.4 | 0.7 |
| Bench wrap: metal / engraved | 150 / 200 | 0.6 / 0.8 | 1.1 / 1.5 |
| Gunsmith's Crate (one wrap, no duplicates) | 150 | 0.6 | 1.1 |
| Salt Shotgun / Harpoon Gun (LATER drafts) | 500 / 650 | 2 / 2.6 | 3.7 / 4.9 |

**Totals for the Keeper's Rifle (updated Dec 16, 2026: Nicholas's call, every part and upgrade in about 20 games):**

| Goal | Coins | Free player (typical) | Every game a win | With Double Coins |
| --- | --- | --- | --- | --- |
| First part | 60 | the first game | the first game | the first game |
| A full build (a part in every slot) | 410 to 525 | about 3 to 4 runs, 1 hour | 2 to 3 runs | about 2 runs, 30 minutes |
| Every part (16) | 1,205 | about 9 runs, 2.5 hours | 5 runs | about 5 runs, 1.3 hours |
| Every upgrade (4 tracks at level 5) | 1,520 | about 11 runs, 3 hours | 7 runs | about 6 runs, 1.5 hours |
| Every part and upgrade | 2,725 | about 20 runs, 6 hours | 11 runs, 4 hours | about 10 runs, 3 hours |

Cosmetics are separate and are the longer goal: every Bench wrap and stain bought with no luck is 1,550 coins (about 12 typical runs), and all 12 crate wraps 1,800 (about 13). They were cut less than the rifle on Dec 16, 2026, so coins still have a use once the rifle is maxed. Parts come first and give the biggest jump; the upgrade tracks are the long goal.

## Robux items (LATER, added Dec 15, 2026)

| Item | Price | Notes |
| --- | --- | --- |
| Get Up (paid revive) | 49 Robux | One per player per night, back with 30 health |
| New Salvage (team reroll) | 19 Robux | One per dawn, 3 new pieces for everyone |
| Double Coins pass | 399 Robux | Raised from 199 on Dec 16, 2026 (Nicholas's call). That player's coins x2: about 270 a run instead of 134 |
| 200 / 440 / 950 / 2,750 coins | 49 / 99 / 199 / 499 Robux | Made bigger Dec 16, 2026 (Nicholas's call). Bigger packs give up to 35% more per Robux |

At the smallest pack, 200 coins is about 1.5 typical runs (about 25 minutes) of play and buys three cheap parts. The 499 pack (2,750) buys a maxed rifle outright, about 20 games of play. Double Coins saves about 3 hours (10 games) on the way to a maxed rifle and catches up with the same Robux spent on packs after about 14 typical games, so packs suit players who want coins now and the pass suits players who keep coming back. Parts and coin upgrades are real upgrades (Design Doc section 8, changed Dec 15, 2026), so a pack gets a player to a stronger rifle sooner, but the caps hold for everyone: headshots 100, body damage at most 49, upgrades at most 20% a stat. Every part's numbers and counters are in the Design Doc part table.

## Notes that disagree

1. **Night 1 zones:** the Design Doc said night 1 has one zone at a time (section 3) but wave 2 has two zones (section 9). Here night 1 waves 2 and 3 use two zones, opened one after the other, never at the same time. Fixed Dec 15, 2026: Design Doc sections 3, 9 and 15 now say the same.
2. **Flares:** the Design Doc says a flare does only small damage. World and Art says a flare "knocks climbers off". This tab follows the Design Doc (15 damage, no knock off). Fixed Dec 15, 2026: World and Art now says flares make climbers flinch.
3. **Two things called Long Barrel:** fixed Dec 15, 2026. The Treasure salvage piece is now **Piercing Rounds**; Long Barrel is only the workbench barrel.
4. **Dawn cards in Tech:** Tech's `Cards.lua` said 8 dawn cards. Salvage replaced them with 20 pieces for version 1. The config uses the 20. Fixed Dec 15, 2026: Tech now has `Salvage.lua`, `SalvageService` and `VoteSalvage`, and the Design Doc, Game Plan, Core Loop and Controls say Salvage instead of dawn cards.
5. **Focus heat:** the Salvage piece Cold Lens says Focus "heats up", but no note had Focus heat. This tab adds it (6 s to overheat). Fixed Dec 15, 2026: the Design Doc (section 5) now has it, and Feel, Controls, UI, VFX and Tech say how it looks, sounds and is checked.

## Assumed here (not in any note yet)

Dawn refills everything. Lamp health 100. Keeper health 100 and Crawler hits of 20. The player multipliers. "Solo: one landing zone longer" read as longer spawn windows and one fewer open zone. The ship waits 60 s. The Focus heat numbers (6 s, 4 s, 40%) and the warning steps at 50% and 80% heat (Feel tab). Every LATER enemy number. From Dec 16, 2026 (LATER): the coin payouts, the win bonus of 75, the 5 new parts and every part and upgrade price, the run outcome mix behind "a typical player". The room-on-the-tower limits. From Dec 15, 2026: the solo carry spawn rate, the hitbox sizes and the signal gun rules. From Dec 16, 2026: every difficulty multiplier, the night grade score and bands, the run report minimums, the 45 stud one-hit knock-off height, the 4 minute night and wave lengths, the 5 night wave counts and speeds, the oil burn rates, the Shade counts, the 5 s Shade outline and the 80 stud rain splash range.

## The config

`Balance.lua` below holds every version 1 number above. Put it in `ReplicatedStorage/Shared` and read it from the services in the Tech tab. Only the server uses it to decide anything.

`BalanceLater.lua` (split out Dec 15, 2026) holds the drafts for after version 1: later enemies, coins, rifle parts, upgrades, stains, wraps, crates, Robux items and later guns. It is printed after `Balance.lua` for reference only. Don't add it to the place or wire anything to it until version 1 has been tested with real players.

### Balance.lua (version 1)

```
-- Balance.lua (ModuleScript in ReplicatedStorage/Shared, next to Config.lua)
-- Every gameplay number for Daymark version 1 in one table, and nothing else:
-- coins, parts, wraps, crates, Robux items and later enemies
-- live in BalanceLater.lua (split out Dec 15, 2026) and are not built yet.
-- All are starting
-- values to tune in playtests. Distances are studs, times are seconds,
-- speeds are studs per second, oil is units out of the tank size.
-- Only the server reads these to decide anything. The client may read them for
-- looks (animation speed, beam width), never to decide a hit or a value.

local Balance = {}

-- A night, start to finish (about 4 minutes). Changed Dec 16, 2026 (Nicholas):
-- a run is 5 nights of about 4 minutes with 4 salvage votes, about 21 minutes.
Balance.Night = {
	nightsToWin = 5,
	duskTime = 15,
	lullTime = 15,
	dawnTime = 6,          -- dawn moment before salvage washes up
	salvageVoteTime = 15,
	zoneWarningTime = 3,   -- zone glows and bubbles before anything rises
	maxAliveCrawlers = 40, -- spawning pauses at this cap (Tech tab)
	southZoneChance = { 0.125, 0.18, 0.22, 0.26, 0.30 }, -- per zone, by night
	-- At dawn everything below goes back to full (assumed, see Balance tab)
	dawnRefills = { oil = true, lampHealth = true, flares = true, playerHealth = true },
}

-- Waves (changed Dec 16, 2026 for 5 nights of about 4 minutes). count is for 1 player
-- before Players.countMultiplier, Shades included. shades = how many of count
-- are Shades. openZones = most zones open at the same time. extraZoneAt = a
-- fraction of the spawn window when one more zone opens (nil = never).
-- groupSize = creatures that rise together from one zone.
Balance.Waves = {
	[1] = {
		{ count = 5,  shades = 0, spawnWindow = 40, openZones = 1, zonesInWave = 1, groupSize = 1 },
		{ count = 7,  shades = 0, spawnWindow = 50, openZones = 1, zonesInWave = 2, groupSize = 1 },
		{ count = 10, shades = 0, spawnWindow = 60, openZones = 1, zonesInWave = 2, groupSize = 2 },
	},
	[2] = {
		{ count = 7,  shades = 0, spawnWindow = 40, openZones = 1, zonesInWave = 1, groupSize = 2 },
		{ count = 10, shades = 0, spawnWindow = 50, openZones = 2, zonesInWave = 2, groupSize = 2 },
		{ count = 13, shades = 2, spawnWindow = 60, openZones = 2, zonesInWave = 3, groupSize = 2, extraZoneAt = 0.5 },
	},
	[3] = {
		{ count = 8,  shades = 0, spawnWindow = 40, openZones = 2, zonesInWave = 2, groupSize = 2 },
		{ count = 12, shades = 2, spawnWindow = 50, openZones = 2, zonesInWave = 2, groupSize = 2 },
		{ count = 16, shades = 3, spawnWindow = 60, openZones = 2, zonesInWave = 3, groupSize = 2, extraZoneAt = 0.5 },
	},
	[4] = {
		{ count = 9,  shades = 0, spawnWindow = 40, openZones = 2, zonesInWave = 2, groupSize = 2 },
		{ count = 14, shades = 3, spawnWindow = 50, openZones = 2, zonesInWave = 3, groupSize = 3, extraZoneAt = 0.5 },
		{ count = 19, shades = 4, spawnWindow = 60, openZones = 3, zonesInWave = 3, groupSize = 3 },
	},
	[5] = {
		{ count = 10, shades = 0, spawnWindow = 40, openZones = 2, zonesInWave = 2, groupSize = 3 },
		{ count = 16, shades = 4, spawnWindow = 50, openZones = 3, zonesInWave = 3, groupSize = 3 },
		{ count = 22, shades = 6, spawnWindow = 60, openZones = 3, zonesInWave = 3, groupSize = 3 },
	},
}

-- Scaling by how many keepers started the night (index = player count)
Balance.Players = {
	countMultiplier = { 1.0, 1.7, 2.3, 2.9 },
	spawnWindowMultiplier = { 1.15, 1.0, 1.0, 1.0 }, -- solo gets longer waves
	openZonesBonus = { -1, 0, 0, 1 },  -- added to openZones, kept between 1 and 3
	openZonesBonusFromNight = 2,       -- night 1 is always one zone at a time
	shipHornDelay = { 2, 3, 3, 3 },
	shipGuideTime = { 6, 10, 10, 10 }, -- seconds of beam to bring the ship in
	soloCarrySpawnRate = 0.5,          -- solo: new groups come at this rate while the keeper carries a barrel (never paused)
}

-- Crawler (the only enemy in version 1). Health never scales, so one
-- headshot always kills.
Balance.Crawler = {
	health = 100,
	groundSpeed = { 8, 9, 10, 10.5, 11 },        -- by night
	climbSpeed = { 2.5, 2.75, 3.0, 3.25, 3.5 },  -- by night; the tower is 60 studs
	sweepSlow = 0.5,                 -- speed multiplier inside the Sweep beam
	focusSlow = 0.2,                 -- inside the Focus beam
	flareFlinch = 0.6,               -- seconds it stops when a flare lands near
	lowOilClimb = 1.2,               -- oil under 15%
	lampDarkClimb = 1.3,             -- oil at 0
	knockOffBodyHits = 2,            -- or 1 headshot; the fall always kills
	oneHitKnockOffAbove = 45,        -- studs up the 60 stud wall: here 1 body hit knocks off (added Dec 16, 2026)
	slipOnHit = 3,                   -- studs it slides down on one body hit
	attackDamage = 20,               -- to a keeper
	attackRange = 5,
	attackCooldown = 1.6,            -- lunge lands 0.9 s into the attack
	lampDamage = 8,                  -- per hit at the lamp room door
	lampHitCooldown = 1.5,
	targetPlayerRange = 12,          -- after climbing over: nearest keeper this close, else the lamp
	lanternPushBack = 4,             -- studs per second while in the lantern cone
	-- Hitbox sizes in studs: width, depth (off the wall), length (up the wall)
	hitbox = {
		head = { 1.6, 1.5, 2.1 },       -- about 1.5x the head model each way, centered on the eyes
		body = { 2.0, 1.4, 4.5 },       -- arms and legs don't count
		touchScale = 1.15,             -- touch players' shots use hitboxes this much bigger
	},
}

-- Shade (version 1 from night 2, added Dec 15, 2026). Uses the Crawler's
-- speeds, attacks, hitboxes and wall slots unless set here.
Balance.Shade = {
	health = 70,              -- 2 body shots or 1 headshot
	visibleOnlyInLight = true, -- spotlight beam, flare light or lantern cone
	fadeInTime = 0.2,
	stayVisibleTime = 1,       -- after the light leaves it
	-- Added Dec 16, 2026 (Nicholas): finding Shades
	markedTime = 5,            -- any light on it shows its outline to every keeper this long; light again restarts it
	markedThroughFog = true,   -- seen through fog and rain, never through the tower or rock
	rainSplashRange = 80,      -- rain splashes off it in the dark; drawn only this close to the camera (looks only)
	lightningReveals = false,
}

Balance.Lamp = {
	health = 100,
	darkDrain = 1, -- lamp health lost per second while oil is 0
}

Balance.Oil = {
	tankSize = 100,
	lampBurn = 0.23,         -- per second, always (raised Dec 16, 2026 for 4 minute nights)
	sweepBurn = 0.30,        -- extra per second while the spotlight is on Sweep
	focusBurn = 1.10,        -- extra per second while on Focus
	flickerAt = 0.30,        -- fraction of tank: lamp flickers, beam range x0.85
	flickerBeamRange = 0.85,
	lowAt = 0.15,            -- beam range x0.65, Crawlers climb faster
	lowBeamRange = 0.65,
	barrelRefillsToFull = true, -- one barrel brings the tank back to full
	pourTime = 2.5,
}

Balance.Ship = {
	-- horn delay and guide time are in Balance.Players
	guideSpeed = 15,        -- studs per second while the beam is on it
	keepsProgressOffBeam = true,
	dockWait = 60,          -- leaves after this if nobody takes the barrel
	leaveWarning = 15,      -- horn this long before it leaves
	barrelsPerShip = 1,
	oneShipAtATime = true,
}

-- The signal gun on the balcony rail, harbor side, calls the ship (changed
-- Dec 15, 2026; handheld flares no longer call it).
Balance.SignalGun = {
	useTime = 1,                  -- pulling the lanyard
	useRange = 6,                 -- studs from the gun
	cooldown = 0,                 -- none: the one ship rule and the barrel lock pace it
	anyKeeper = true,             -- not while carrying a barrel or downed
	lockUntilBarrelsPoured = true, -- stays locked until the last ship's barrels are poured or left with it; dawn clears it
	lockedNoteShip = "Ship already coming",
	lockedNoteBarrel = "Pour the last barrel first",
}

Balance.Spotlight = {
	halfLapTime = 4,        -- rolling the carriage half way round the rail
	range = 150,
	sweepAngle = 30,        -- degrees, full cone
	focusAngle = 8,
	focusDamage = 40,       -- per second
	modeSwitchTime = 0.3,
	focusHeatTime = 6,      -- seconds of Focus from cold to overheated
	coolTime = 4,           -- seconds from overheated to cold
	overheatUnlockAt = 0.4, -- Focus is locked until heat drops below this
}

Balance.Damage = {
	lightBonus = 1.25,      -- inside the spotlight beam or a flare's light
}

Balance.Rifle = {
	bodyDamage = 35,
	headDamage = 100,       -- fixed with every part and every salvage
	magazine = 6,
	fireInterval = 0.5,     -- shot plus working the lever
	reloadStart = 0.3,
	reloadPerRound = 0.5,
	reloadEnd = 0.35,
	reloadCancel = 0.15,
	range = 250,
	ammoUnlimited = true,
}

Balance.Lantern = {
	damage = 20,            -- per second
	range = 12,
	angle = 50,
	burnTime = 4,           -- seconds of burn on a full charge
	rechargeTime = 6,       -- empty to full
	rechargeDelay = 0.5,
	downedStrength = 0.5,
}

Balance.Flare = {
	perKeeper = 2,
	directDamage = 15,      -- does not knock climbers off
	lightRadius = 20,
	lightTime = 10,
	speed = 120,
	cooldown = 0,           -- none: flares only light areas now, and each keeper has 2
	lightStacks = true,     -- several lit areas at once are fine
}

Balance.Keeper = {
	health = 100,
	regenDelay = 8,
	regenRate = 5,          -- health per second
	walkSpeed = 16,
	sprintSpeed = 24,
	crouchSpeed = 8,
	carrySpeed = 10,
	downedCrawlSpeed = 3,
	sprintStamina = 6,      -- seconds of sprint
	staminaRefill = 8,      -- empty to full, starts 1 s after sprinting stops
	reviveTime = 3,
	reviveHealth = 30,
	downedTime = 30,
	soloSelfReviveTime = 5,
	soloSelfRevivesPerNight = 1,
}

-- Salvage (dawn vote, after nights 1 to 4: 4 votes in a winning run). Version 1 pool only: 13 Flotsam, 4 Cargo, 2 Treasure, 1 Relic.
Balance.Salvage = {
	slots = 3,
	rarityChance = { Flotsam = 0.60, Cargo = 0.27, Treasure = 0.10, Relic = 0.03 },
	cursedChancePerVote = 0, -- LATER: 0.2, one slot swapped for a Cursed piece
	flotsamStacks = true,    -- adds up: two Polished Lens = +30%
	pieces = {
		PolishedLens  = { rarity = "Flotsam", spotlightRange = 0.15 },
		WideReflector = { rarity = "Flotsam", sweepAngle = 0.20 },
		HotterWick    = { rarity = "Flotsam", focusDamage = 0.15 },
		SpareTank     = { rarity = "Flotsam", tankSize = 0.15 },
		TightSeals    = { rarity = "Flotsam", lampBurn = -0.10 },
		DryMatches    = { rarity = "Flotsam", lanternRecharge = 0.20 },
		LongChimney   = { rarity = "Flotsam", lanternRange = 0.20 },
		OiledLever    = { rarity = "Flotsam", reloadSpeed = 0.20 },
		HeavyRounds   = { rarity = "Flotsam", rifleBodyDamage = 0.15 },
		GoodBoots     = { rarity = "Flotsam", walkSpeed = 0.10 },
		StrongBack    = { rarity = "Flotsam", carrySpeed = 0.15 },
		WoolCoat      = { rarity = "Flotsam", damageTaken = -0.10 },
		StrongCoffee  = { rarity = "Flotsam", reviveSpeed = 0.25 },
		SecondBarrel  = { rarity = "Cargo", barrelsPerShip = 2 },
		IronShutters  = { rarity = "Cargo", climbSpeed = -0.15 },
		ShellBelt     = { rarity = "Cargo", flaresPerKeeper = 3 },
		LongFuse      = { rarity = "Cargo", flareLightTime = 15 },
		PrismLens     = { rarity = "Treasure", splashRadius = 4, splashDamage = 0.5 },
		SaltRounds    = { rarity = "Treasure", headshotClearsLane = true },
		DrownedBell   = { rarity = "Relic", usesPerNight = 1 },
	},
}

-- Room on the tower (added Dec 14, 2026, Feel tab section 5). Starting values.
Balance.Wall = {
	columns = 16,              -- 2 per lane, one every 22.5 degrees
	topHeight = 60,            -- studs from the yard to the balcony
	perColumn = 2,             -- climbing at once in one column
	perLane = 4,
	perQuarter = 6,            -- any two lanes side by side
	perTower = 24,             -- of the 40 alive
	sameColumnGap = 8,         -- studs between bodies in one column
	neighbourStagger = 3,      -- studs of height difference between next-door columns
	laneJoinGap = 0.6,         -- seconds between two Crawlers joining one lane
	startDelay = { 0, 0.4 },   -- random wait when a group reaches the tower
	personalSpeed = { 0.93, 1.07 },
	shiftAfter = 1.5,          -- held up this long, it moves one column over
	shiftCooldown = 4,
	shiftTime = 0.8,
	lipWait = 3,               -- the next one waits this far under the lip
	carriageCloseHeight = 54,  -- the column under the spotlight carriage closes above this
	waitRingSpots = 24,        -- around the foot of the tower, 4 studs out
	balconySpacing = 3,        -- also on the ground
	attackersPerKeeper = 3,
	climbClipStuds = 3,        -- the Climb loop moves 3 studs a cycle (1.2 s), so speed = climbSpeed / 2.5
	fallGravity = 120,         -- knocked off: about 1 s from the top
}

-- Difficulty (added Dec 16, 2026, Design Doc section 17; rewritten the same day so
-- each step scales much harder, like The Last of Us: how creatures think, how hard
-- they hit, how little you get and which helpers show). Normal is every number in
-- this file. Others change it, on top of Balance.Players. Never changes: creature
-- health (a headshot always kills), the rifle, knock-off rules, unlimited rounds,
-- Balance.Wall, maxAliveCrawlers. Hard and Nightmare are in BalanceLater.Difficulty.
Balance.Difficulty = {
	default = "Normal",
	versionOne = { "Easy", "Normal" },
	Easy = {
		alwaysOpen = true,
		-- how many and how fast
		countMult = 0.6, shadeMult = 0.5, shadesFromNight = 3,
		groupSizeBonus = -1,              -- kept at least 1
		speedMult = 0.85,                 -- ground and climb
		openZonesBonus = -1,              -- kept at least 1
		lullTime = 20,
		-- how they think
		darkLaneChance = 0,               -- chance to pick the lane farthest from the beam
		leaveBeamAfter = nil,             -- nil = never side-shifts out of Sweep
		sweepSlow = 0.5,
		rushWhenWaiting = nil,            -- nil = never rushes from the wait ring
		targetPlayerRange = 6,
		shadeStayVisible = 2, shadeLeaveLightAfter = nil,
		flareFlinch = 0.8, lanternPushBack = 5,
		-- how hard they hit
		attackDamage = 12, attackCooldown = 2.0, lampDamage = 5,
		regenDelay = 6, regenRate = 8, regenCap = 100,
		reviveTime = 2, reviveHealth = 50,
		downedTime = 45, soloSelfRevivesPerNight = 2, soloSelfReviveTime = 5,
		dawnLampRepair = 100,
		-- how much you get
		oilBurnMult = 0.8, dawnOil = 1.0, barrelAdds = 100,
		shipGuideMult = 0.75, dockWait = 75,
		flaresPerKeeper = 3,
		salvageSlots = 3, salvageCargoOrBetter = true, salvageRareMult = 1,
		-- which helpers show
		zoneWarningTime = 4, zoneGlow = "Bright", lightningShowsNextZone = true,
		shadeMarkedTime = 8, shadeRainSplashRange = 80,
		downedMarker = true, hitCross = true,
	},
	Normal = {
		alwaysOpen = true,
		countMult = 1, shadeMult = 1, groupSizeBonus = 0,
		speedMult = 1, openZonesBonus = 0, lullTime = 15,
		darkLaneChance = 0, leaveBeamAfter = nil, sweepSlow = 0.5, rushWhenWaiting = nil,
		targetPlayerRange = 12,
		shadeStayVisible = 1, shadeLeaveLightAfter = nil,
		flareFlinch = 0.6, lanternPushBack = 4,
		attackDamage = 20, attackCooldown = 1.6, lampDamage = 8,
		regenDelay = 8, regenRate = 5, regenCap = 100,
		reviveTime = 3, reviveHealth = 30,
		downedTime = 30, soloSelfRevivesPerNight = 1, soloSelfReviveTime = 5,
		dawnLampRepair = 100,
		oilBurnMult = 1, dawnOil = 1.0, barrelAdds = 100,
		shipGuideMult = 1, dockWait = 60,
		flaresPerKeeper = 2,
		salvageSlots = 3, salvageCargoOrBetter = false, salvageRareMult = 1,
		zoneWarningTime = 3, zoneGlow = "Normal", lightningShowsNextZone = false,
		shadeMarkedTime = 5, shadeRainSplashRange = 80,
		downedMarker = true, hitCross = true,
	},
}

-- Pings (version 1, every difficulty; added Dec 16, 2026, Nicholas). A plain marker
-- on the spot aimed at; only the spotlight, an oil barrel and the generator get tagged
-- as themselves. Never a creature or keeper. Show only. Design Doc section 17.
Balance.Ping = {
	range = 250,
	tagAngle = 3,              -- degrees from the dot that still tags the spotlight, a barrel or the generator
	taggable = { "Spotlight", "Barrel", "Generator" },
	spotLasts = 6,
	objectLasts = 8,           -- a carried barrel's marker follows it until it is poured
	activePerKeeper = 1,       -- a new ping replaces the old; the same spot or object again takes it down
	burst = 3, burstWindow = 5, restAfterBurst = 4,
	hiddenSolo = true,
}

-- Night grade (S, A, B, C), shown at each dawn and on the end screen. Show only.
Balance.Grade = {
	start = 90,
	headshotRateWeight = 20, headshotMax = 10, -- plus team headshot rate x20, at most 10
	perLampHealthLost = 1,
	downedTeamCost = 25,      -- minus 25 x downs / keepers in the night
	perExtraShip = 5,         -- each ship after the first that night
	oilOutCost = 15,          -- oil hit 0 at any time
	bands = { S = 90, A = 75, B = 55 }, -- below 55 is C; same on every difficulty
	dawnShowTime = 2,
}

-- Run report on the end screen (You tab). Bests saved per player per difficulty.
Balance.Report = {
	headshotRateMinHits = 20,
	oilPerKillMinKills = 10,
	lampDamageWinsOnly = true,
	-- fastest carry: lifting a barrel at the dock to the end of the pour
}

return Balance
```

### BalanceLater.lua (after version 1, not built yet)

```
-- BalanceLater.lua (ModuleScript in ReplicatedStorage/Shared, split out of
-- Balance.lua Dec 15, 2026). Drafts for everything AFTER version 1: later
-- enemies, coins, the workbench (parts, upgrades, stains), wraps, crates,
-- Robux items and later guns. Version 1 never requires this
-- module. Don't add it to the place until version 1 has been tested with
-- real players. All numbers are starting values.

local BalanceLater = {}

-- LATER enemy types. Drafts only; do not build until version 1 is tested.
BalanceLater.LaterEnemies = {
	Leaper  = { health = 80,  climbSpeed = 4.0, laneJumpEvery = 4, attackDamage = 25 },
	Smasher = { health = 400, climbSpeed = 1.5, lampDamage = 16, headshotDamage = 100, knockOffBodyHits = 5 },
	Spitter = { health = 120, standOff = 90, spitEvery = 6, dimLight = 0.3, dimTime = 5 },
	TideBeast = { weakSpots = 4, weakSpotHealth = 300, weakSpotHealthPerExtraPlayer = 150 },
}

-- Coins and the workbench (LATER, built together after version 1)
-- Rewritten Dec 16, 2026 from the part and upgrade prices below (Design Doc section 8).
BalanceLater.Coins = {
	perWaveCleared = 5,                    -- every night, team pay
	perDawn = { 10, 15, 20, 25, 30 },      -- after nights 1 to 5, team pay (replaces the flat 15)
	winBonus = 75,                         -- dawn after night 5; a win pays 250 in all (Nicholas, Dec 16, 2026)
	sameForEveryKeeper = true,             -- team pay only: no bonuses for headshots, barrels or revives (Nicholas)
	-- By difficulty (changed Dec 16, 2026): Normal uses the three rows above. The extra on
	-- Hard and Nightmare sits in dawns and the win, so early losses never beat a Normal win.
	byDifficulty = {
		Easy      = { perWaveCleared = 3, perDawn = { 5, 8, 10, 12, 15 },  winBonus = 30 },  -- win 125
		Hard      = { perWaveCleared = 6, perDawn = { 15, 20, 30, 40, 45 }, winBonus = 160 }, -- win 400
		Nightmare = { perWaveCleared = 7, perDawn = { 20, 30, 40, 50, 60 }, winBonus = 320 }, -- win 625
	},
	idleNightPaysNothing = true,           -- no shot, spotlight, barrel or revive all night: no wave or dawn pay that night
	-- A win pays 250. Typical player about 134 a run, 470 an hour. Every part and upgrade: about 20 typical runs.
}

-- Rifle part slots (barrel, tube, sights, lever, stock, grip). Only these change stats.
-- Every part is a net upgrade with one smaller downside. 16 parts, 1,205 coins (cut Dec 16, 2026 so the whole rifle takes about 20 games).
-- The wrap area (receiver, trigger guard) is looks only. Mults multiply, then BalanceLater.StatLimits apply.
-- Standard: bodyDamage 35, magazine 6, fireInterval 0.5, reload 0.3 + 0.5 a round + 0.35,
-- aim in 0.20 s, aim field of view 55, aim sway 0.10 deg, hip cone 1.0 deg (+0.5 moving), settle 0.25 s.
BalanceLater.Parts = {
	Barrel_Standard   = { price = 0 },
	Barrel_Long       = { price = 105, bodyDamage = 40, aimInSpeedMult = 0.9 },
	Barrel_Carbine    = { price = 75, aimInSpeedMult = 1.30, moveSpreadMult = 0.75, settleTimeMult = 1.15 },
	Barrel_Octagon    = { price = 75, aimSwayMult = 0.75, settleTimeMult = 0.85, aimTurnSpeedMult = 0.85 },
	Tube_Standard     = { price = 0 },
	Tube_Long         = { price = 90, magazine = 8, aimSwayMult = 1.1 },
	Tube_QuickLoad    = { price = 70, magazine = 5, reloadPerRoundMult = 0.75 },
	Sights_Iron       = { price = 0 },
	Sights_GhostRing  = { price = 60, aimFieldOfView = 62, aimInSpeedMult = 1.15 },
	Sights_TangPeep   = { price = 60, aimFieldOfView = 46, aimSwayMult = 0.85 },
	Sights_BrassScope = { price = 90, aimFieldOfView = 36, aimInSpeedMult = 0.75, aimFogEndMult = 1.2 }, -- fog thinning on the aiming client only
	Lever_Standard    = { price = 0 },
	Lever_LargeLoop   = { price = 105, fireInterval = 0.45, settleTimeMult = 1.15 },
	Lever_ShortThrow  = { price = 70, reloadStart = 0.15, reloadEnd = 0.18, reloadCancel = 0.08, settleTimeMult = 1.1 },
	Stock_Standard    = { price = 0 },
	Stock_Padded      = { price = 75, settleTimeMult = 0.7, aimInSpeedMult = 0.95 },
	Stock_Light       = { price = 75, aimInSpeedMult = 1.25, aimTurnSpeedMult = 1.15, sprintToFireBonus = 0.1, aimSwayMult = 1.4 },
	Stock_PistolGrip  = { price = 75, hipSpreadMult = 0.7, moveSpreadMult = 0.7, aimInSpeedMult = 0.9 },
	Grip_Standard     = { price = 0 },
	Grip_Rope         = { price = 60, aimSwayMult = 0.7, aimInSpeedMult = 0.95 },
	Grip_HandStop     = { price = 60, settleTimeMult = 0.75, aimTurnSpeedMult = 0.9 },
	Grip_Checkered    = { price = 60, aimTurnSpeedMult = 1.2, settleTimeMult = 1.1 },
}

-- Coin upgrades for the rifle itself. They stay when parts are swapped.
BalanceLater.Upgrades = {
	perLevel = 0.04,            -- 4% a level; drop to 0.03 if a maxed team finds night 5 too easy
	maxLevel = 5,
	prices = { 30, 45, 70, 100, 135 },     -- every track, 380 a track, 1,520 for all four (Dec 16, 2026)
	tracks = { "ReloadSpeed", "Steadiness", "AimInSpeed", "Recoil" }, -- Steadiness covers aim sway and moving spread
	neverTouches = { "bodyDamage", "headDamage", "magazine", "fireInterval" },
}

-- Applied after parts, salvage and upgrades
BalanceLater.StatLimits = {
	bodyDamageCap = 49,         -- keeps 3 body shots on a Crawler outside light for any mix
	magazine = { min = 5, max = 8 },
	minFireInterval = 0.45,
	reloadTimeMult = { min = 0.55, max = 1.0 },
	aimSwayMult = { min = 0.5, max = 1.5 },
	aimInSpeedMult = { min = 0.8, max = 1.6 },
	settleTimeMult = { min = 0.5, max = 1.4 },
	aimTurnSpeedMult = { min = 0.8, max = 1.4 },
	spreadMult = { min = 0.5, max = 1.2 },      -- hip cone and moving spread
	aimFieldOfView = { min = 36, max = 62 },
}

-- Wood stains for the stock and grip (looks only)
BalanceLater.Stains = { WornWalnut = 0, Oak = 100, DriftwoodGray = 100, RedCedar = 100 } -- Dec 16, 2026

-- Wraps: one per gun, covers the receiver and trigger guard.
-- Never the barrel or any other part slot.
BalanceLater.Wraps = {
	Rifle = {
		bench = { -- bought straight from the bench
			Standard = 0,
			BluedSteel = 150, WornBrass = 150, SaltRusted = 150, -- Dec 16, 2026
			AnchorEngraved = 200, RopeEngraved = 200, LighthouseEngraved = 200, WavesEngraved = 200,
		},
		crate = { -- only from Gunsmith's Crates
			Flotsam  = { "TarBlack", "Sailcloth", "BoneWhite", "WhalersRed", "FogGray" },
			Cargo    = { "Scrimshaw", "ShipsBrass", "RopeBound", "CoalIron" },
			Treasure = { "MotherOfPearl", "FresnelGlass" },
			Relic    = { "Drowned" },
		},
	},
}

BalanceLater.Crates = {
	price = 150,                 -- Dec 16, 2026, about 1 typical run; coins only, never Robux directly; odds always shown (paid random items once coins are buyable)
	rarityChance = { Flotsam = 0.60, Cargo = 0.28, Treasure = 0.10, Relic = 0.02 },
	onlyOwnedGuns = true,        -- the player picks one of their guns first
	noDuplicates = true,         -- only wraps not yet owned for that gun
	emptyRarityFallback = "down then up",
	showOdds = true,             -- always on the crate screen
	revealTime = 4,              -- skippable
}

-- Robux items (LATER, added Dec 15, 2026). Prices in Robux.
BalanceLater.Robux = {
	getUp = { price = 49, perPlayerPerNight = 1, health = 30, selfOnly = true, notAfterLightOut = true },
	newSalvage = { price = 19, perDawn = 1, restartsVoteTimer = true },
	doubleCoinsPass = { price = 399, coinMultiplier = 2 },  -- raised from 199 Dec 16, 2026 (Nicholas) so it doesn't beat the 199 pack after 2 wins
	coinPacks = {
		{ coins = 200, price = 49 },   -- made bigger Dec 16, 2026 (Nicholas); 499 pack maxes the rifle
		{ coins = 440, price = 99 },
		{ coins = 950, price = 199 },
		{ coins = 2750, price = 499 },
	},
	-- No paid oil or supply drop: it would skip the oil run.
}

-- LATER guns (drafts)
BalanceLater.LaterGuns = {
	SaltShotgun = { price = 75, slots = { "Barrels", "Shells", "Sights" } },
	HarpoonGun  = { price = 650, slots = { "Head", "Rope", "Sights" } },
}

-- The squall (LATER, added Dec 15, 2026, Design Doc section 11). A short storm
-- burst once in nights 3 and 5 (changed Dec 16, 2026 for 5 nights). Starting values.
BalanceLater.Squall = {
	nights = { 3, 5 },          -- one squall in each of these nights
	notFirstSeconds = 20,       -- never this early in a wave
	notLastWaveOfNight = 5,     -- never during the last wave of this night
	warning = 3,                -- seconds of wind and foghorn before it hits
	length = 20,
	easeOut = 3,
	rainMultiplier = 2,
	fogEndMultiplier = 0.6,     -- the fog's end distance shrinks to this
	gustEvery = { 3, 5 },       -- seconds between gusts on the spotlight
	gustAimPush = 4,            -- degrees the aim is pushed sideways per gust
	gustAimPushReducedMotion = 1.5, -- spread over 1 s as a slow drift
	lightningStrikes = { 1, 2 },
}

-- Hard and Nightmare (LATER, added Dec 16, 2026, Design Doc section 17).
-- Same fields as Balance.Difficulty. Build after real players have won Normal.
BalanceLater.Difficulty = {
	-- Rewritten Dec 16, 2026 (Nicholas): each step a different game, like The Last of Us.
	-- Same keys as Balance.Difficulty.Normal.
	Hard = {
		unlockAfterWinOn = "Normal",
		-- how many and how fast
		countMult = 1.5, shadeMult = 1.5, shadesFrom = { night = 2, wave = 1 },
		groupSizeBonus = 1,
		speedMult = 1.15,
		openZonesBonus = 1, openZonesBonusFromNight = 2, maxOpenZones = 3,
		lullTime = 10,
		-- how they think
		darkLaneChance = 0.5,            -- picks the lane with room farthest from the beam
		leaveBeamAfter = 1.5,            -- seconds in Sweep, then side-shifts to an unlit column
		sweepSlow = 0.5,
		rushWhenWaiting = 4,             -- this many waiting on one side, beam leaves: all go up
		targetPlayerRange = 18,
		targetFirst = { "Carrying", "Reviving", "Reloading" },
		shadeStayVisible = 0.5, shadeLeaveLightAfter = 1,
		flareFlinch = 0.3, lanternPushBack = 3,
		-- how hard they hit
		attackDamage = 34, attackCooldown = 1.3, lampDamage = 12,   -- 3 hits down a keeper
		regenDelay = 12, regenRate = 3, regenCap = 60,
		reviveTime = 4, reviveHealth = 25,
		downedTime = 20, soloSelfRevivesPerNight = 1, soloSelfReviveTime = 8,
		dawnLampRepair = 50,
		-- how much you get
		oilBurnMult = 1.25, dawnOil = 0.6, barrelAdds = 80,
		shipGuideMult = 1.3, dockWait = 40,
		flaresPerKeeper = 1,
		salvageSlots = 2, salvageCargoOrBetter = false, salvageRareMult = 1,
		-- which helpers show
		zoneWarningTime = 2, zoneGlow = "Faint", lightningShowsNextZone = false,
		shadeMarkedTime = 2, shadeRainSplashRange = 60,
		downedMarker = true, hitCross = true,
	},
	Nightmare = {
		unlockAfterWinOn = "Hard",
		countMult = 2, shadeMult = 2, shadesFrom = { night = 1, wave = 2 },
		groupSizeBonus = 2,
		speedMult = 1.3,
		openZonesBonus = 1, openZonesBonusFromNight = 1,
		openZonesBonusLate = 2, openZonesBonusLateFromNight = 4, maxOpenZones = 4,
		lullTime = 6,
		darkLaneChance = 0.85,
		splitGroupsFrom = 4,             -- a group this big splits to opposite sides of the tower
		leaveBeamAfter = 0.5,
		sweepSlow = 0.7,                 -- the beam slows them less
		rushWhenWaiting = 3, rushWaitsForBeamToLeave = true,
		targetPlayerRange = 24,
		targetFirst = { "Carrying", "Reviving", "Reloading" },
		chaseCarrierChance = 0.125,      -- leaves the beach to chase a barrel carrier on the cliff path
		shadeStayVisible = 0, shadeLeaveLightAfter = 0.3,
		flareFlinch = 0, lanternPushBack = 2,
		attackDamage = 50, attackCooldown = 1.0, lampDamage = 16,   -- 2 hits down a keeper
		regenDelay = nil, regenRate = 0, regenCap = 0,              -- no health back until dawn
		reviveTime = 5, reviveHealth = 15,
		downedTime = 15, soloSelfRevivesPerNight = 0,
		dawnLampRepair = 25,             -- lamp damage carries into the next night
		oilBurnMult = 1.5, dawnOil = 0.35, barrelAdds = 60,
		shipGuideMult = 1.6, dockWait = 25,
		flaresPerKeeper = 1,
		salvageSlots = 2, salvageCargoOrBetter = false, salvageRareMult = 0.5, -- Treasure and Relic half as likely
		zoneWarningTime = 2, zoneGlow = "None", lightningShowsNextZone = false, -- foghorn and wind give the side
		shadeMarkedTime = 0, shadeRainSplashRange = 40,
		downedMarker = false, hitCross = false,                     -- headshot sound stays
	},
}

-- Leaderboards (LATER, Design Doc section 17). Written only by the match server.
BalanceLater.Leaderboards = {
	boards = { "FastestWin", "LeastLampDamageWin" },
	perDifficulty = true,
	split = { "Solo", "Team" },
	periods = { "Weekly", "AllTime" },
	showTop = 10,
}

return BalanceLater
```

## Map blueprint

*The blueprint and the sizes in this tab decide. The pictures below are for the look.*

## Island survey map

![Old survey chart of the island](img/map.jpg)

*Follow: island shape, coves and gullies on every side, harbor stairs with switchbacks on the south, dock with crane and bell. Ignore: the yard wall is drawn far too big and as a 7-sided shape; it is a round 25 m wall. The Yard and Cliffs labels are in the wrong places.*

## Lighthouse cutaway

![Cutaway of the stone lighthouse](img/cutaway.jpg)

*Follow: the taper, spiral stair around a center column, oil tank with gauge by the door on the ground floor, corbel ring, red dome, Fresnel lens on its turning mount. Ignore: the 7.3 m label is the top width, not a height. The gallery should stick out only 0.6 m, less than drawn. Floor heights are rough.*

## Night storm mood

![Lighthouse on a cliff in a storm at night](img/mood.jpg)

*Follow: the light, fog, rain, beam, sea and the pale eyes in the water. Ignore: the cottage on the tower and the tower sitting on the cliff edge; the tower stands in the middle of the island.*

## Lobby pier

![Foggy wooden pier with four rowboats](img/pier.jpg)

*Follow almost all of it: four rowboats with bow lanterns, the bell post, tackle shop, wet planks, lighthouse blinking in the fog.*

# Daymark - World and Art (version 1)

Made Dec 14, 2026. Sizes are in Roblox studs (a character is about 5 studs tall). The blueprint picture `Daymark - Map Blueprint.svg` shows the same layout from above and from the side.

## 1. The match map: Venn Rock lighthouse

A rocky island point about 400 x 400 studs, with open sea all around. Fog starts thinning the view at about 80 studs and hides everything past about 180, so the island always feels small and the sea feels endless.

### Pieces, from top to bottom

| Piece | Size | What happens there |
| --- | --- | --- |
| Lamp room | 18 studs across, glass walls | The big lamp and lens in the middle, turning by itself all night. Oil needle on the wall. One door out to the balcony. Players don't aim anything in here. |
| Balcony ring | Walkway from the lamp room wall out to 2 studs past the tower edge (about 6 wide), railing 3.5 tall, at 60 studs up | Where most of the fighting happens. You can walk all the way around. The spotlight rides a ring rail on the outside of the railing (see below). Because it sticks out only 2 studs and the tower gets wider toward the bottom, the whole wall below is visible from the rail. |
| Tower | 26 studs across at the top, 32 at the base, 4 floors | A spiral stair inside with small windows. Fast to climb (about 8 seconds top to bottom). |
| Generator room | Ground floor of the tower | The generator and oil tank with its glass gauge. One heavy door faces south, toward the harbor stairs. |
| Yard | Fenced rocky ground around the tower base | Oil shed (empty barrels as props), keeper's cottage (closed in version 1), flagpole. |
| Cliff edges | 40 studs drop to the sea | Creatures come up three cliff paths: north, east and west. |
| Harbor stairs | Zigzag stair cut into the south cliff | 4 switchbacks down to the dock. |
| Harbor | Small wooden dock with a crane and a bell | The supply ship ties up here. The barrel waits on the dock. |

### The spotlight rail (added Dec 14, 2026)

- An iron track runs all the way around the outside of the balcony railing, about 2.5 studs up, on brackets bolted to the railing posts. The spotlight's carriage rides on it, so the carriage and the lamp sit outside the railing and take up none of the walkway.
- The operator stands at the railing behind it, with the two handles coming back over the top rail. That takes about 1.5 studs of the 6-stud walkway, leaving about 4.5 to walk past behind them. A keeper is about 2 wide, so others pass easily. Players on the walkway pass through the operator, so nobody can block the carriage.
- The drum is about 3 studs across and hangs out past the rail, so it can tip straight down the wall.
- A Crawler climbing up under the carriage climbs around it to the rail beside it. The track is low enough that Crawlers climb over it like the rail.

### Shooting down the wall

- The balcony sticks out only 2 studs past the tower, and the tower is wider at the bottom (32 studs) than the top (26), so the wall slopes outward. From the rail you look down the whole wall, nothing hidden under you.
- When you aim down at the rail, your keeper leans over it and the camera moves out past the edge, so you can see straight down the climb lanes.
- The last few studs under the balcony are the creature's most dangerous moment: it has to reach around the lip to grab the rail, upside down. Shots there knock it off.

### Distances that matter

- Tower door to the dock: about 260 studs of path. That's about 16 seconds at a walk and 11 at a sprint going down.
- Coming back carrying a barrel is slower (walk speed about 10), so about 26 seconds up. That long, exposed walk is the scary part on purpose.
- Balcony to the beach: about 70 studs, rifle range; the lantern is close range only. The spotlight reaches the landing zones at about 150.

### Where creatures come from

- Updated Dec 14, 2026: landing zones are random spots in the sea all around the island, a new set each wave (rules in the Design Doc, section 3). The zones on the blueprint are only examples.
- Creatures come ashore at the nearest cove or rock gully. Build small coves and gullies all the way around, including two on the south side near the harbor stairs.
- From the yard they take the nearest of the 8 climb lanes on the tower.

### Light and mood

- Night: deep blue-gray fog, no moon. The big lighthouse beam turns slowly overhead all night.
- Warm orange light only from the lamp room, lanterns and windows. Everything else is cold.
- Rain and wind sound all the time, foghorn now and then, waves louder near the cliffs.
- Dawn: fog turns pale pink-gray and lifts a little, and the creatures sink back into the sea.

## 2. The lobby: Harrowmouth's fish pier and Fish Street quay (expanded Dec 15, 2026)

The pier isn't floating on its own. It runs out from **Fish Street**, the one short stretch of Harrowmouth's waterfront that still has its lamps lit. Everything around it went dark on the Black Night, so the lobby is a small lit island of street with the dead town on three sides and the sea on the fourth. It is always dusk here, the moment the lamps come on. The top-down map shows the layout.

### What it is in the story

After the Black Night, the Harbor Board pulled back to the few buildings around the old fish pier and barricaded both ends of the street. It is where the town's last lamplighter works, where Abel rows the crews out from, and where the Halcyon ties up. Players should feel it is lived in and holding on, not abandoned: smoke from one chimney, a lit window, a kettle on the Bethel stove.

### Layout (sizes are starting values)

- **Fish Street quay:** wet cobbles, about 150 studs long and 16 wide, running east to west along the harbor wall. A low stone edge with iron bollards on the water side. Puddles that catch the lamp light.
- **The lamp line:** six gas lamps along the water side of the street, the only warm light besides the windows. Past each barricade the lamps carry on, but dead and dark, so the edge of the lit area is obvious from anywhere.
- **The pier:** runs south from the middle of the street, about 9 studs wide and 64 long, with the four rowboats tied two each side (the party pads, unchanged). Each boat's bow post carries a small painted board that shows the difficulty (added Dec 16, 2026, Design Doc section 17). The bell post stands at the far end, where Abel waits and where he stands in the win cutscene.
- **Pier letters:** the locker under the stern seat of Abel's rowboat, the first on the left (document 15), reached from the pier planks so picking it up never puts a player on the party pad, and an oilskin pouch on the hook under the bell at the end of the pier (16, the last letter).
- **The lamplighter:** an old man with a ladder and a long brass lighting pole who walks the lamp line and relights any lamp the wind puts out. Just walking scenery, no talking. He is the man who took over Tanner Row's lamps after Pip's father was lost, and he keeps the last lit street lit the way the keepers keep the light.
- **Pier gate:** a wooden arch where the pier meets the street, with the notice board nailed to it (how to play in 3 lines, update notes, Harbor Board notices, the "KEEPERS WANTED" poster). LATER: a chalk board beside it for the leaderboards (Design Doc section 17). Letters: the Board's notices (document 8) and, later, Dr. Hale's letter pinned under them (document 7).

### Buildings on the north side of the street (west to east)

- **Harbor Board office:** two floors of dark brick, the Board's sign over the door, one lit window upstairs and blinds half down. Locked in version 1. It is where Superintendent Marsh works; a player who stands under the window can sometimes see a shadow pass. Later it can hold the leaderboard plaque in its front window. Letters, all outside the locked door: a split crate of Company papers on the porch (document 4), a brass tube in the wire mail basket on the windowsill (5) and a half-burned letter in the ash can by the side door (10).
- **Seamen's Bethel:** the sailors' mission, a white wooden building with a small bell tower. **Players spawn on its front steps.** Inside: a stove, benches, a coffee urn, and a wall where each Daymark crew's names are chalked after a win (LATER). Letters: the "Any news of" board just inside the door, covered in letters families pinned up asking about missing men (document 1, the first letter a new player finds, a few steps from spawn), and a black doctor's bag under a back bench (6). **The reading desk (Logs, added Dec 16, 2026, Nicholas):** a slant-top writing desk against the side wall by the stove, with a chair, a green-shaded oil lamp and a wooden letter rack of 16 pigeonholes above it. Each player sees the letters they have found filed in their pigeonholes (client side), and the empty slots stay dark, so the rack fills up as the story does. Walk up and the interact word reads Logs (UI tab). Warm light spills out of the open door onto the street, so it is the brightest spot in the lobby and an easy place for a party to meet.
- **Doyle's Tackle:** the tackle shop (shutters closed in version 1). Suggested lore: run by Pip's mother since the family had to leave Tanner Row, with Pip sitting on the steps with a lantern most evenings. Pip can say one line when a player walks past. Letter: Pip's copybook on the step beside Pip's lantern (document 9).
- **Gunsmith lean-to (LATER):** the workbench, against the east wall of the tackle shop, one hanging lantern, the rifle on the bench and tools on the wall (Design Doc section 8).

### On the water side

- **Abel's boathouse:** a small shed on piles just west of the pier gate, doors open, a half-mended boat inside, oilskins on a hook. Abel walks between it and the pier. Letters: Silas's keeper's journal open on the workbench (document 11), and an oilskin bundle on the shelf, still tied, with Silas's diary (12) and later his unsent letter in its back cover (13). The boyhood signal lamp can hang over the door as set dressing.
- **Coal wharf and the Halcyon:** east of the pier, a short wharf where the Halcyon is tied up, its deck lamps lit and a thin line of smoke from its funnel. The crew carries barrels aboard now and then. In the win cutscene it is shown leaving from here. Letters: a seaman's chest stenciled CALLOWAY on the wharf (Edwin's diary, document 2, then his last letter, 3) and a log book on a barrel at the foot of the Halcyon's gangway (Captain Calder's log, 14).

### The edges: the dark harbor district

- **West barricade into Tanner Row:** carts, crates and a fishing net across the street, a Harbor Board sign: "HARBOR DISTRICT CLOSED. BY ORDER." Past it the street keeps going into fog: dead lamps, boarded windows, a door hanging open.
- **East barricade into the Old Fish Market:** an iron gate chained shut. Behind it the market lane is flooded ankle deep and the stalls are rotting.
- **Rare moment:** once in a while, two pale eyes show far down one of the dark streets and slowly sink away. Never close, never a fight, no sound but a drip. It reminds players what the light is for.
- Both barricades are walls a player can't climb, with an invisible wall behind to be sure.

### Letters on Fish Street (added Dec 15, 2026)

The lore documents are found here, never in a run (Nicholas). The numbered spots on the lobby map match the document numbers in the Lore tab, and the Lore tab's "Where the letters are found" table says when each one shows up for a player. - Each letter is a small prop: a folded paper, a book, a bundle, a tube. It shows only for players who can pick it up now, so build them as client-side props, hidden once found. - Beside each letter a player can pick up, a small candle-lantern burns, only for that player. Keep the flame warm and small so it reads as the lamplighter's doing, not a game marker. - Keep the spots inside the lit street and pier, never past the barricades, and at least 6 studs from the spawn steps. The one by a rowboat (document 15) is picked up from the pier planks beside the boat, so reading it never puts a player on the party pad or starts a countdown. - Every letter found is reread at the reading desk inside the Seamen's Bethel (changed Dec 16, 2026). While a player has something new in Logs, a candle-lantern burns on the desk for them, like the ones beside the letters. - The pouch under the bell (document 16) sits where the win cutscene films Abel at sunrise, so hide it for that shot.

### What you see beyond (backdrop only, never walkable)

- **The town on the hill:** dark rooftops climbing up behind the street, only a few lit windows. St. Peter's steeple with one lamp. The Cottage Hospital on the rise, every window dark.
- **Out to sea:** straight off the end of the pier, Venn Rock's light blinking through the fog. This is the one thing to see from everywhere in the lobby, because it is where you're going.

### Building it

- Spawn on the Bethel steps; the walk to the nearest boat is about 4 s and the farthest about 6 s at walking speed.
- The lobby has more render budget than the match (Performance tab), but keep the backdrop low detail: the town and the hospital are flat cutouts and simple blocks, with lit windows as glowing parts, not lights. Only the six street lamps, the Bethel door and the lanterns are real lights.
- Lobby lighting is a dusk version of the match lighting: same fog color, a little lighter, so the brightness check (UI tab) set in the lobby also looks right at night.
- **Locker / mirror:** LATER, for trying skins on, inside the Bethel.

## 3. Weapons and tools

Style: old maritime gear from about 1900. Brass, iron, worn wood, rope, glass. Nothing shiny or modern, no lasers or bright colors.

| Item | Version | Look | How it works |
| --- | --- | --- | --- |
| Spotlight | 1 | Brass drum with a thick glass lens on a small iron carriage that rides the rail around the outside of the balcony, two worn wooden handles over the rail | Rolls around the balcony. Sweep: wide beam, slows and reveals. Focus: narrow beam, burns. Uses oil. One player at a time. |
| Storm lantern | 1 | Brass and glass, wire guard, warm flame | Always held. Raise it to burn and push back anything close. Recharges by itself. |
| Keeper's Rifle | 1 | Old lever-action rifle, dark worn wood, blued steel gone gray, a leather sling | The main gun. 6 rounds, one-at-a-time reload, headshots |
| Flare pistol | 1 | Short wide brass barrel that breaks open, wooden grip | A tool, 2 flares refilled at dawn. Lights an area for 10 seconds and makes climbers flinch. Only for light; the ship is called with the signal gun. |
| Signal gun | 1 | Short brass signal cannon on an iron bracket bolted to the balcony rail on the harbor (south) side, a pull lanyard with a wooden toggle, a small rack of red rockets beside it | Calls the supply ship. Any keeper, one ship at a time (added Dec 15, 2026). |
| Salt shotgun | LATER | Double barrel, wood stock wrapped in rope, salt shells | Wide and short. Best at the railing. |
| Harpoon gun | LATER | Long iron gun with a rope coil | Long range, pierces a line of climbers. Slow reload. |

## 4. Monsters

### Shared look

- They are drowned things from the deep: wet, pale and wrong, not cartoon monsters.
- Realistic, like the rest of the game (Model References decides): real proportions, PBR textures with wet skin and barnacle crust, no flat shading. No big eyes, no smiles, no bright colors.
- Colors: gray-green skin, darker wet patches, barnacle and shell crust in off-white, dark seaweed. The only bright parts are faint cold-white eye glints, so you see them in the fog before you see the body.
- Always dripping water (a small particle effect).
- They hate light: they flinch, cover their faces and hiss in the beam.

### Crawler (version 1)

- About the size of a person (6 studs long), but thin, with arms longer than its legs.
- Bent spine, ribs showing, head with no real face: two eye glints and a jaw that hangs open.
- Moves low on all fours. Climbs flat against the tower like a lizard.
- Sound: wet slaps on stone while climbing, clicking breath, a shriek when burned.
- Death: curls up and dissolves into dark water and mist.

### Later monsters (look only, build one at a time)

- **Leaper:** smaller and lean, frog-like back legs, fin ridges on its back. Jumps between lanes.
- **Shade (version 1 from night 2, added Dec 15, 2026):** a tall, thin outline made of fog with no solid body, built on the Crawler's rig and mesh so it climbs the same way. Only visible inside light. **Added Dec 16, 2026:** after light touches it, a faint pale outline of it stays for every keeper for 5 s, and in the dark rain splashes off its head and shoulders, so a careful eye can pick out the shape (VFX tab).
- **Smasher:** big and hunched, covered in thick shell plates like a crab, one huge arm.
- **Spitter:** sits on the cliff, swollen throat sac that glows dim green before it spits.
- **Tide Beast (boss):** a huge shape in the fog with long arms that wrap the tower. Glowing weak spots on its arms.

## 5. Reference list to gather

For your vault, before modeling: - Real lighthouses: Fresnel lens lamp rooms, iron balconies, spiral stairs (Pigeon Point, Peggy's Cove, Fastnet). - Foggy rocky coasts at night, stormy harbors, old wooden docks with cranes. - 1900s brass ship lanterns, old flare guns. - For monsters: deep sea creatures (anglerfish, frilled shark, isopods) and barnacle-covered shipwreck photos. - Realistic Roblox horror games with PBR textures and heavy fog, for how far the look can go on Roblox (Model References has the style rules).

## Crawler: model sheet

![Crawler orthographic model sheet: front, side, back and top views](img/crawler-sheet.jpg)

## Crawler: concept sketch

![Crawler concept sketch: side view, open jaw, climbing a stone wall](img/crawler-sketch.jpg)

*Use the side and top views of the model sheet for shape and proportions. Follow the notes in section 7 below where the pictures disagree.*

# Daymark - Model References (realistic)

Made Dec 14, 2026. **Read this before modeling anything for Daymark.** The style is now realistic, not low poly. This note replaces the look and color parts of `Daymark - World and Art`; that note still holds for layout, distances and gameplay.

## 0. Rules for every model

- **Real first:** every model starts from real photos of the real thing. Use the photo references in the vault. If a part isn't covered, ask Nicholas for a photo instead of inventing it.
- **Real size:** model in real meters, then convert. Roblox: 1 stud = 0.28 m, so 1 m = about 3.57 studs. A 1.75 m keeper is about 6.25 studs.
- **Materials:** PBR SurfaceAppearance (color, normal, roughness, metalness maps) on every hero model. Plain Roblox materials only for far-away rock and sea.
- **Wear:** nothing is new. Every surface shows salt stains, rust runs, chipped paint, moss or grime where water collects. Wear goes where weather would actually put it: rust under bolts and drips, moss on the north side, salt white near the sea.
- **Detail where players look:** the balcony, lamp room, rail and Crawler are seen up close all game, so they get the most detail. The cliffs and sea are seen through fog, so keep them simple.
- **Phones:** keep the whole map under about 150k triangles. That counts the world only, not characters (Performance tab has the character budget). The lamp room can be the heaviest piece (about 15k). The Crawler is about 5,000 to 8,000 triangles (lowered Dec 16, 2026 from about 15k, since up to 24 climb at once), and the Shade uses the same mesh. Use 1024 textures for hero models, 512 for props. Reuse one trim sheet for railings, stairs and metal parts.
- **Avoid:** cartoon proportions, clean plastic surfaces, bright saturated colors, smooth bevels everywhere, anything that looks like a stock asset.

## 1. Color and light (real, not stylized)

| Thing | Color | Roughness | Notes |
| --- | --- | --- | --- |
| Whitewashed tower stone | #D8D4C8 with gray streaks | 0.9 | Never pure white. Dirty brown-gray runs below every window and seam. |
| Red band / lantern dome paint | #6E2A22 faded | 0.75 | Old red paint gone brown, chipped to iron at the edges. |
| Black cast iron (railing, gallery, stairs) | #1E1F21 | 0.6 | Orange-brown rust (#7A4524) at joints, bolts and the bottom of posts. |
| Brass (lamp, lantern, flare pistol) | #8C6A34 | 0.35 | Dark tarnish in the grooves, brighter only where hands touch. |
| Weathered wood (dock, crates) | #5B5348 | 0.95 | Gray silver on top, darker and greener near the water line. |
| Wet rock | #3A3D3F | 0.4 wet / 0.85 dry | Darker and shiny in the spray zone, lichen patches higher up. |
| Sea | #1B2A30 | - | Dark, with white foam only where waves hit rock. |
| Fog | #5E6B73 at night, #B9A9A4 at dawn | - | Thick, with real depth. Light from the lamp scatters in it. |
| Lamp light | #FFD9A0 | - | Warm, the only warm color at night. |

## 2. The lighthouse

Base it on real stone and cast iron lighthouses from about 1850 to 1900. Best matches: **Fastnet** (Ireland, granite on a sea rock), **Peggy's Cove** (Nova Scotia, on bare rock), **Pigeon Point** and **Point Reyes** (California, iron lantern rooms and Fresnel lenses), **Bell Rock** and **Skerryvore** (Scotland, curved stone towers).

### Tower

- Height to the balcony: 17 m (60 studs). Round, tapering stone tower: 9 m wide at the base, 7.3 m at the top. Curved taper like Skerryvore, not a straight cone.
- Stone: large granite blocks in even rings, visible mortar lines, whitewashed but worn back to gray stone in patches.
- Small deep-set windows on each floor (0.6 x 1.1 m), offset as they spiral up with the stairs. Iron or wood frames, old wavy glass.
- One heavy wooden door at the base, iron-strapped, set in a stone arch, facing the harbor stairs.

### Gallery (balcony)

- A stone corbel ring (a stepped ledge of stone blocks) under the gallery floor, holding it up.
- Floor: iron plates or flagstones. Sticks out only 0.6 m past the tower edge (see the shooting rule in World and Art).
- Railing: black cast iron, 1.0 m tall, round top rail, plain vertical bars about 12 cm apart, a post every 1.5 m with a cast flange at the foot. Rust at every foot.

### Lantern room (lamp room)

- Round, 5 m across, built from cast iron.
- Bottom 1 m: solid iron wall (the parapet) with a small hatch door out to the gallery.
- Middle 2.5 m: glass panes in a frame of diagonal iron bars (helical astragals, like Pigeon Point), so the frame never blocks the beam in one direction. Glass salty and streaked at the edges.
- Top: an iron dome painted faded red, with a round ventilator ball and a lightning rod or weathervane on top.
- Inside: the lens on an iron pedestal in the middle, a narrow walkway around it, a brass oil gauge on the wall, a ladder up into the dome.

### The lamp and lens

- A real first-order Fresnel lens is about 2.6 m tall and 1.8 m across: rings of glass prisms in a brass frame, like a giant beehive of glass. Use that as the look.
- The lens turns by itself on a clockwork mount, as real ones did. Players don't aim it (changed Dec 14, 2026: the spotlight players aim is on the balcony, below).
- When lit, the prisms catch light in bright lines. The beam is a soft cone in the fog, not a laser.

### Balcony spotlight (the one players aim)

- Based on ship and coastal searchlights from about 1900: a brass drum about 3 studs across and 4 long, a thick glass front lens, cooling fins along the top, a small chimney.
- It sits on a short iron carriage with four flanged wheels that ride an iron T-track bolted around the outside of the railing posts. Rust and oil streaks on the track.
- Two worn wooden handles come back over the top rail for the operator. A brass oil pipe follows the track around the tower.

### Spiral stair (inside)

- Cast iron spiral stair around a central column, open-backed treads with a diamond tread pattern, a thin iron handrail. Light only from the windows and a few wall lamps.

### Generator room (ground floor)

- Stone walls, wet floor, one hanging bulb or oil lamp.
- An old iron oil tank (about 1.2 m tall, riveted) with a glass sight-gauge tube on the side that shows the oil level. A funnel on top where barrels pour in.
- Pipes running up the wall toward the lamp. A worn wooden workbench, a tool rack, a coil of rope.

## 3. The island

- **Rock:** dark granite or slate, broken into sharp angled slabs, tilted layers. Real sea cliffs like Fastnet's rock or the Cornish coast. Not round blobs.
- **Ground on top:** thin wet grass and moss over rock, puddles, no trees. A low dry-stone wall around the yard instead of a fence.
- **Cliff paths (creature routes):** narrow gaps and gullies in the rock, wet and dark, littered with seaweed.
- **Beaches:** small coves of gray shingle and broken shells, kelp piles, foam.
- **Harbor stairs:** steps cut into the cliff, uneven stone, a rusty iron handrail on posts, a lamp on a post at each switchback.
- **Dock:** old timber pier on thick wooden piles, green and black at the water line, rope fenders, iron cleats, a small hand crane with a hook, a ship's bell on a post.

## 4. The supply ship

- A small steam supply tender from about 1900: about 20 m long, black hull, rusty red waterline, tall thin funnel, small wheelhouse. Real example: lighthouse tenders and small coastal steamers.
- Lights: a few warm lamps and a mast light, seen first as glows in the fog.
- Oil barrels: wooden or riveted iron drums lashed on deck.

## 5. Props

- **Oil barrel (carried):** riveted steel drum about 0.6 m tall (2.1 studs), dented, painted dark green or red, worn to bare metal, a stenciled word ("PARAFFIN"). Must read clearly in a keeper's arms.
- **Storm lantern:** real hurricane lantern: tin or brass frame, glass globe, wire guard, top bail handle. About 35 cm tall.
- **Keeper's Rifle:** a real 1890s lever-action rifle: long octagonal or round barrel, tube magazine under it, walnut stock worn pale where hands hold it, metal gone gray-brown with rust spots, leather sling. About 1 m long.
- **Flare pistol:** real 1900s style brass signal pistol: short, wide, single barrel that breaks open, wooden grip. About 25 cm long.
- **Signal gun (added Dec 15, 2026):** a small 1890s style brass signal cannon: a short, fat barrel about 45 cm long on an iron swivel bracket bolted to the balcony rail, a pull lanyard with a wooden toggle, and a little iron rack of red rockets beside it. It points up and out over the harbor.
- **Other set dressing:** coiled rope, wooden crates, a logbook on a desk, oil cans, a barometer, a lifebuoy on the wall.

## 6. The keeper (player character)

- A real working lighthouse keeper of about 1900: heavy wool sweater or oilskin coat, oilskin hat (sou'wester), wool trousers, leather boots, wool gloves. Muted yellow oilskin, navy, gray, brown.
- Blocky R6 bodies, not realistic anatomy: the realism comes from the textures, the clothes and the props, and a weather-beaten face, not from reshaping the body (decided below).
- **Decided Dec 14, 2026: keep R6.** The body stays the 6-part R6 shape, so animations stay simple. To make it sit in a realistic world:
- Realistic textures on the blocky parts: knitted wool on the sweater, cracked oilskin on the coat, worn leather boots, with real folds and dirt painted into the textures.
- Modeled accessories over the blocks to break up the square shape: sou'wester hat, coat collar and hem, belt with flare shells, gloves, a scarf.
- Muted colors only, and no bright default skin tones on the face: a simple, realistic face texture or a scarf and hat that hide most of it.

## 7. Monsters

Make them look like real deep-sea animals gone wrong, not fantasy monsters. - **Real references to mix:** frilled shark (teeth, eel-like body), giant isopod (shell plates, legs), anglerfish (skin, eyes), blobfish out of water (sagging pale flesh), drowned-looking pale skin, barnacles and goose barnacles, kelp. - **Skin:** pale gray-green, wet and shiny (roughness 0.25), with darker blotches, barnacle crust and small torn kelp strands. Subsurface feel: lighter where skin is thin (fingers, jaw). - **Eyes:** small, milky, reflective like a deep-sea fish. They catch light and shine back in the fog before you see the body.

### Crawler

- About 1.8 m long, human-ish frame but starved: ribs and spine showing, arms longer than its legs, long thin fingers with hooked nails for gripping stone.
- Head: smooth and narrow, no nose, small milky eyes, a jaw that hangs too low with thin needle teeth like a frilled shark.
- Back: a crust of barnacles along the spine and shoulders.
- Moves low and flat on all fours, belly close to the wall.
- On death it collapses into dark water and mist (no blood, keeps the rating low).
- **Reference pictures (Dec 14, 2026):** `references/crawler/Crawler Model Sheet.jpg` and `references/crawler/Crawler Concept Sketch.png`. Where they disagree, go by these notes:
- Shape and proportions: the model sheet's side and top views.
- Head: long and narrow like the side views, not the wide round face in the sheet's front view or the sketch's close-up. The very wide jaw opening only happens during the attack.
- Height: it moves lower than the model sheet shows, belly closer to the ground (bend the legs more), so it reads as a crawler, not a dog.
- Tail: keep the short pointed tail from the model sheet.
- Barnacles along the spine and shoulders, kelp strands, ribs showing: as both pictures show.
- **Budget (changed Dec 16, 2026, Nicholas):** about 5,000 to 8,000 triangles and one 1024 texture set with wet, pale skin. Keep the shape, the long arms and fingers, the low jaw and the eyes in the mesh. Let the normal map and textures carry the ribs, barnacles and skin detail, and make the kelp strands thin flat cards. Most of the time it is seen through fog and rain, so the silhouette and the eyes matter more than small details. The Shade reuses this mesh with its fog material.

## 8. Photos to collect for the vault

Search these and save the best 3 to 5 of each into the vault's reference folders before the 18th: - Fastnet lighthouse, Skerryvore lighthouse, Bell Rock lighthouse, Peggy's Cove lighthouse at night - Pigeon Point lantern room, Point Reyes first-order Fresnel lens, lighthouse helical astragal lantern - lighthouse gallery cast iron railing, lighthouse spiral staircase cast iron, lighthouse oil room - Fastnet rock, Cornwall sea cliffs storm, granite sea cliff night, stone steps cut into sea cliff - old wooden fishing pier pilings, lighthouse tender steamship 1900 - hurricane lantern brass antique, Very signal pistol brass, riveted steel oil drum antique - lighthouse keeper 1900 photograph, oilskin sou'wester fisherman - frilled shark, giant isopod, anglerfish, goose barnacles, wet pale fish skin close-up - foggy coast at night with a lighthouse beam (for lighting and fog) - ship searchlight brass 1900, coastal searchlight on rail track (for the balcony spotlight)

Good free sources: Wikimedia Commons (search the names above), the US National Park Service lighthouse pages, and Unsplash or Pexels for fog and rock photos. For real-time look, the Roblox realistic showcase games are worth checking for what realistic PBR can look like on Roblox.

# Daymark - Animations (version 1)

Made Dec 14, 2026. This is the whole version 1 list. New animations go on it only when a new feature passes the three questions in the Core Loop note.

## How to make them

- **R6 rule:** arms and legs can't bend, so choose poses that work with straight limbs. The feel comes from timing, weight, camera kick, sound and hit flash, not from joints.
- **Reference first:** record yourself acting each one out on your phone, from the side and the front. 2 to 5 seconds each. Weight and timing come from real video, not from guessing.
- **Tool:** Roblox Animation Editor or Moon Animator in Studio.
- **Feel:** heavy and tired, not snappy. Keepers are worn out, cold and scared. Slight lag on the arms, feet that plant firmly, no bouncing.
- **Look:** no cartoon stretch or squash, no big wind-ups. Small, real motions.
- **Priority:** set the right animation priority (Idle, Movement, Action) so the arms can aim while the legs walk.
- **Markers:** name the animation events below exactly, so scripts can hook into them (sound, damage, oil going in).

## Player (R6 keeper rig: Head, Torso, 2 arms, 2 legs)

| # | Name | Length | Loops | Priority | Key poses and notes | Markers |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Idle | 3 s | Yes | Idle | Slow breathing in the torso, head drifts a little, shoulders a bit hunched from cold. One small glance to the side near the end. | none |
| 2 | Walk | 1.1 s | Yes | Movement | Heavy steps, arms swing low and short, slight lean forward. Feet plant flat. | Step_L, Step_R |
| 3 | Sprint | 0.7 s | Yes | Movement | Bigger lean forward, arms pump, head down. Looks tiring, not athletic. | Step_L, Step_R |
| 4 | Crouch walk | 1.3 s | Yes | Movement | R6 legs can't bend, so the whole body drops lower and the torso tips forward about 30 degrees; legs swing short and stiff. Short careful steps. | Step_L, Step_R |
| 5 | Fall | Fall loop | Loops | Movement | No jumping in the game, only falling off a ledge. Arms slightly out. Land is part of Walk blending in. | Land |
| 6 | Aim lantern | Pose + 0.2 s raise | Holds | Action (arms only) | Lantern arm raised to chest height, pointing forward. The script tilts the arm up and down with the camera. Other arm braces near the body. | none |
| 7 | Aim and fire rifle | 0.5 s | No | Action (arms only) | Rifle at the shoulder, both arms straight forward. Kick back into the shoulder, muzzle up about 8 degrees, then the lever is worked (arm snaps down and back). | Fire, Lever |
| 7b | Fire flare | 0.4 s | No | Action (arms only) | Rifle drops to one hand, flare pistol up in the other, straight arm, kick up 15 degrees. | Fire |
| 7c | Fire signal gun | 1 s | No | Action (full body) | Rifle slung, one hand grabs the wooden toggle on the lanyard and pulls it down hard, the keeper leans back from the thump. Added Dec 15, 2026. | Fire |
| 8a | Reload start | 0.3 s | No | Action (arms only) | Rifle drops from the shoulder to the hip and rolls a quarter turn so the side gate faces up. Free hand goes to the coat pocket. | GateUp |
| 8b | Reload insert (loop) | 0.5 s per round | Repeats | Action (arms only) | Hand comes up from the pocket with a round, pushes it into the side gate with the thumb, goes back to the pocket. Plays once per missing round. | Insert |
| 8c | Reload end | 0.35 s | No | Action (arms only) | Rifle rolls back level and comes up toward the shoulder. If the rifle was empty, the lever is worked once on the way up. | Lever (only if empty), Ready |
| 8d | Reload cancel | 0.15 s | No | Action (arms only) | Firing mid-reload snaps the rifle straight to the shoulder from wherever it is. The shot plays right after. | Ready |
| 9 | Carry oil barrel | 1.4 s | Yes | Action (full body) | Barrel up on one shoulder, held there by one straight arm (R6 arms can't bend), body leaning away from the weight, slow heavy steps. No shooting while carrying. | Step_L, Step_R |
| 10 | Pour oil | 2.5 s | No | Action (full body) | Swing the barrel down from the shoulder onto the funnel, tip it forward, hold while it pours, set it down. | Pour_Start, Pour_End |
| 11 | Use spotlight | Pose | Holds | Action (full body) | Standing at the balcony railing, both hands forward on the handles that come back over the rail, feet planted wide. The script turns the torso with the light and tips it forward when aiming down the wall. While the carriage rolls, the legs play Walk at the carriage's speed. The old Spotlight sheet shows the wrong mount (a small lamp on a stand). | none |
| 12 | Knocked down | 0.8 s + down loop | Down loops | Action (full body) | Thrown back, lands on side, then a loop of lying there, one arm reaching out. | Hit_Ground |
| 13 | Revive | 2 s | No | Action (full body) | Reviver kneels and pulls the other up by the arm. Downed player gets up slowly, holding the side. Two animations made as a pair. | Revived |

## Crawler (custom rig, realistic model)

Rig: Root, Torso, Head with Jaw, 2 front arms and 2 back legs, each with an upper and lower part. Long thin limbs, wet and heavy.

| # | Name | Length | Loops | Key poses and notes | Markers |
| --- | --- | --- | --- | --- | --- |
| 1 | Climb | 1.2 s | Yes | Belly against the wall, limbs reach up in a slow alternating pattern, head stays still and looking up. The script moves it up its climb lane. | Grip_L, Grip_R |
| 2 | Climb over the top | 1.5 s | No | Front arms grab the railing, it pulls its torso up and over, back legs follow. The scariest moment, so make it slow at the start and fast at the end. | Over |
| 3 | Walk | 1 s | Yes | Low to the ground, torso low, uneven steps like it's hurt. | Step |
| 4 | Attack | 0.9 s | No | Rear back, short pause, lunge with both arms and jaw open. Damage lands at the lunge. | Hit |
| 5 | Stunned by light | 1 s + loop | Loops while lit | Flinch back, one arm over the face, slows to a crawl while held in the beam. | none |
| 6 | Knocked off the wall | 1 s | No | Arms come loose, it twists away from the wall and falls, flailing, down to the yard. | Let_Go |
| 7 | Death | 1.2 s | No | Curls up, shakes, goes still. The body then fades out by script. | Dead |

## Workbench hands (LATER, with the workbench)

Not version 1. Make these only when the workbench is built (Design Doc section 8). - **A separate hands rig, used only at the bench:** two gloved hands with forearms in oilskin sleeves, with elbows and wrists that bend, a thumb and the four fingers as one piece. The R6 keeper can't bend, so they don't work for this close-up. The camera never shows more than the forearms. - **Feel:** slow, careful, cold hands. Small real motions, a short pause before each tightening. Sounds sell it: screw squeaks, metal sliding on wood, a click as a part seats, the tap of the hammer. - **Timing:** each one 2 to 3 s, and every one can be skipped.

| # | Name | Length | Key poses and notes | Markers |
| --- | --- | --- | --- | --- |
| W1 | Barrel swap | 3 s | Left hand holds the rifle down, right hand loosens the barrel band with a screwdriver, slides the old barrel out, slides the new one in, tightens. | Part_Off, Part_On |
| W2 | Tube swap | 2.5 s | Unscrew the end cap with two fingers, pull the tube out, push the new one in, screw the cap back on. | Part_Off, Part_On |
| W3 | Sights swap | 2 s | Small hammer and punch tap the old sight out sideways, set the new one, two taps to seat it. | Part_Off, Part_On |
| W4 | Lever swap | 2.5 s | Tap out the lever pin with the punch, lift the old lever off, set the new one in, tap the pin home. | Part_Off, Part_On |
| W10 | Stock swap | 2.5 s | Screwdriver backs out the long stock bolt through the butt plate, the old stock slides off, the new one slides on, the bolt goes home. Added Dec 15, 2026. | Part_Off, Part_On |
| W11 | Grip swap | 2 s | Loosen the forend cap screw, slide the old grip forward off the tube, slide the new one on, tighten. Added Dec 15, 2026. | Part_Off, Part_On |
| W5 | Wrap | 2 s | One hand runs an oily rag along the receiver; the new wrap follows the rag. A wood stain plays the same move along the stock and grip. Used for every wrap, Bench or crate. | Part_On |
| W6 | Upgrade | 1.5 s | A small oil can drips on the action, a screwdriver gives one quarter turn, and the lever is worked once with a crisp click. Plays for every coin upgrade. | Part_On |
| W9 | Open a crate | 2.5 s | A short crowbar pries the lid, straw spills, the hands lift out a cloth bundle and unroll it over the receiver. | Lid_Off, Glint |
| W7 | Show the rifle | 1 s | Both hands lift the rifle, turn it once toward the lantern, lay it back down. Plays after every fit. | none |
| W8 | Rest | loop | Hands resting at the near edge of the bench, slight breathing, a finger tap now and then. | none |

The five parts added Dec 16, 2026 use their slot's swap: Octagon Barrel W1, Brass Scope W3 (plus two small ring screws turned with the screwdriver, 2.5 s), Short-Throw Lever W4, Pistol-Grip Stock W10, Checkered Grip W11.

## Added Dec 14, 2026 for feel (proposed)

The Feel tab (section 3) sets how these tracks stack: which priority each plays at, the fade times, and how the arms and head tilt with the camera through the joints' C0 instead of extra animations. These short clips fill gaps the feel depends on. None adds a feature.

| # | Name | Length | Loops | Priority | Key poses and notes | Markers |
| --- | --- | --- | --- | --- | --- | --- |
| P1 | Rifle low ready | Pose | Holds | Action (arms only) | Rifle across the body, muzzle down about 30 degrees, both arms straight. What the arms do while walking. The list had no hold pose. | none |
| P2 | Rifle aim | Pose | Holds | Action (arms only) | Stock at the shoulder, both arms forward. #7 plays over it. | none |
| P3 | Keeper hit react | 0.25 s | No | Action3 | Shoulders jerk back from the hit side, head turns away. You can shoot through it. | none |
| P4 | Step turn | 0.4 s | No | Action4 | Two short shuffling steps when the camera swings more than 35 degrees while standing, so the feet don't slide. | Step_L, Step_R |

| # | Crawler | Length | Loops | Key poses and notes | Markers |
| --- | --- | --- | --- | --- | --- |
| 8 | Wall join | 0.6 s | No | From all fours on the ground, front arms slap onto the wall, body swings up flat. | Grip_L |
| 9 | Side shift | 0.8 s | No | Moves one column sideways on the wall: reaches across with one arm, drags the body over. | Grip_L, Grip_R |
| 10 | Lip hang | 1.6 s | Yes | Waiting just under the balcony lip: hanging, head turning, one arm reaching up and back. | none |
| 11 | Hit flinch | 0.25 s | No | Twists away from the hit side. One wall version, one ground version. | none |
| 12 | Slip | 0.35 s | No | One body hit on the wall: grip lost, slides 3 studs, grabs again. | Grip_L |
| 13 | Lurk | 2.2 s | Yes | Waiting at the foot of the tower: low, swaying, head tracking the balcony, a jaw click. | none |
| 14 | Press flat | 0.4 s | No | Flattens against the wall as something falls past. | none |

**Climb loop rule:** make Climb (#1) move the body 3 studs a cycle, so 1.2 s a cycle is 2.5 studs a second, night 1's climb speed. Scripts set its speed to climb speed divided by 2.5, so feet never slide on the wall. Every Crawler starts its loops at a random point and plays at its own speed (93 to 107%), so a group never moves in step.

**Rifle cycle (0.5 s):** shot at 0, kick peak at 0.04, lever between 0.18 and 0.32 (clack at 0.24), settled at 0.45, next shot at 0.5. Match #7 to it.

## Win cutscene (added Dec 15, 2026)

| # | Name | Length | What happens | Events |
| --- | --- | --- | --- | --- |
| C1 | Extinguish the lamp (keeper, R6) | 2 s | Reach up with the right arm, grab the brass shutter chain, pull down hard once, let go; the lamp stops. The left hand still holds the lantern. | Chain_Pull |
| C2 | Lantern down (keeper, R6) | 1.5 s | Lower the lantern to the hip and turn the wick down with the other hand; the flame shrinks out. | Wick_Out |
| C3 | Spyglass and blow out (Abel) | 6 s | Spyglass raised to the eye and held with a slight sway, lowered slowly, a single nod, then turn to the pier lantern and blow it out. | Glass_Down, Blow |
| C4 | Point and shout (Pip) | 1.5 s | Jumps up at the rail and points out to sea with the whole arm. | Shout |

## Order to make them

Make the ones the grey box test needs first: Walk, Idle, Rifle low ready, Rifle aim, Aim lantern, Fire, then Crawler Climb, Wall join, Climb over the top, Knocked off the wall, Slip. Leave Revive, Death and the Crawler waiting loops (Lip hang, Lurk) for last.

## Reloading in detail (added Dec 14, 2026)

The rifle holds 6 rounds and reloads one round at a time, like a real lever-action. That makes reloading part of the fight: you top up between shots instead of waiting.

**Order:** 8a once, then 8b once for each missing round, then 8c. Firing at any point plays 8d and the shot, keeping the rounds already loaded.

**R6 poses (straight arms):** the rifle hangs from the right arm at the hip, gate up. The left arm swings from the side (pocket) up to the gate and back; that swing is the whole insert. Sell it with timing, not bending: a quick snap up, a tiny hold at the gate, a slower swing back.

**Feel:** - Each Insert marker plays a sharp brass click and the round count goes up by one. - The camera stays zoomed out while reloading. Tapping Aim cancels the reload like firing does. - You can walk while reloading, at walking speed. Sprinting cancels it. - Total time from empty: about 3.6 s. A one-round top-up: about 1.15 s. - No screen numbers: the player hears the clicks and sees the hand go to the gate. An empty rifle makes a dry metal click on Fire and starts reloading by itself.

**Real references to search:** "Winchester 1873 loading gate reload", "Henry rifle side gate loading", "lever action reload slow motion", "cowboy action shooting reload". Copy the rhythm of the thumb push, not the bent arms.

## Reload pose sheet

![Six R6 keyframe poses of a lever-action reload](img/reload.jpg)

*Follow: the straight R6 arms, the order, the timings and the loop from 5 back to 3. Ignore: in pose 4 the rifle tips up to vertical. It should stay at the hip, angled down like poses 2, 3 and 5, so only the left arm moves.*

## Moving: idle, walk, sprint, crouch

![R6 pose sheet for idle, walk, sprint and crouch walk](img/anim-moving.jpg)

*Follow: the timings, the hunch, the forward lean and how much lower crouch sits. Ignore: walk, sprint and crouch draw bent knees and elbows. On R6 keep every limb straight and swing it from the hip or shoulder.*

## Rifle and flare

![R6 pose sheet for firing the rifle and the flare pistol](img/anim-rifle.jpg)

*Follow: the fire timings, the kick and the flare raise with the rifle hanging in the other hand. Ignore: in pose 3 the whole rifle tips up. Keep the rifle at the shoulder and only snap the arm down for the lever.*

## Lantern and oil

![R6 pose sheet for lantern aim, carrying and pouring a barrel](img/anim-oil.jpg)

*Follow almost all of it: the lantern raise, the plus or minus 30 degree camera tilt, the barrel on the shoulder and the pour timings. The tank here is just a stand-in; the real one is the riveted tank in the ground floor of the tower.*

## Spotlight, downed and revive

![R6 pose sheet for spotlight, knocked down and revive](img/anim-revive.jpg)

*Follow: the knocked-down sequence and the revive timings. Ignore: the spotlight is drawn as a small lamp on a stand, the wrong mount. The real one is a brass drum on a carriage that rolls on a rail around the outside of the balcony railing, with two wooden handles coming back over the rail (Map & World tab). The reviver bends a knee to kneel; on R6 drop the body and swing one straight leg back.*

## Crawler: climb, over the rail, knocked off

![Crawler pose sheet: climbing a wall, climbing over the balcony rail, knocked off the wall](img/anim-crawler-wall.jpg)

*Follow: the climb-over-the-rail sequence (grab, pull up, swing over, drop onto all fours) and the knocked-off fall (hands loose, twist away, flailing fall). Ignore: the climb row in this sheet; use the climb sheet below instead. The head is drawn as a lizard snout everywhere; the model sheet decides the head.*

## Crawler: climb

![Crawler climbing a vertical wall, four frames](img/anim-crawler-climb.jpg)

*Follow: this one decides the climb. All four limbs on the wall, nothing on the ground, opposite arm and leg reaching together, the head close to the wall looking up, the timings. Ignore: the hips and chest hang out from the wall a little; press the belly flatter to the stone. The lizard head; the model sheet decides the head.*

## Crawler: walk, attack, stunned, death

![Crawler pose sheet: walk, attack, stunned by light, death](img/anim-crawler-ground.jpg)

*Follow: all four rows: the uneven walk, the rear back, pause and lunge with jaw open, the flinch and arm over the face, the slow crawl while lit, and curl, shake, still. Ignore: the walk stands a little tall; keep the torso lower. The lizard head; the model sheet decides the shape. After Still, the script fades the body into dark water and mist.*

# Daymark - Camera, VFX and Sound (version 1)

Made Dec 14, 2026. Realistic and restrained: effects should feel like real weather, real fire and real fear, not like a fantasy game. No blood and no gore anywhere, which keeps the content rating low. Creatures turn to dark water and mist.

## 1. Camera effects

| When | Effect | Notes |
| --- | --- | --- |
| Walking | Very small head bob, slower than the steps | Off in settings for players who get motion sick. |
| Sprinting | Bob a little stronger, field of view widens slightly (70 to 75) | Back to normal over 0.3 s when you stop. |
| Carrying a barrel | Slow sway to the barrel side, no sprint | Sells the weight. |
| Aiming | Zoom in over the shoulder (field of view 70 to 55) over 0.2 s, sway calms | Dot gets slightly smaller. |
| Firing the rifle | Kick up about 2 degrees, settles over 0.25 s | Plus a tiny shake. The main thing that makes shooting feel good. |
| Lantern burn | Faint heat shimmer at the edge of the view | Very light. |
| Using the spotlight | Camera moves up behind the spotlight, looking along the beam, and tips over the rail when aiming down the wall. Slow, heavy turning, a slight drag like moving real machinery. Rolling the carriage: a faint rumble shake | Focus mode: slight shake and a narrowing of the view's edges. |
| Lightning | Whole screen flashes pale for 0.1 s, then thunder 1 to 3 s later | Shows the next landing zone. Never two strikes within 2 s. With Reduce flashing: no full screen flash; the sky behind the fog brightens softly over 0.5 s, and the fork and the light on the fog still show the zone. |
| Creature climbs over the rail near you | Quick shake (0.2 s), short sharp sound | A small scare, not a jump scare every time. |
| Getting hit | Camera jolts away from the hit (0.15 s), edges darken a little more each hit | No red flash. Grain gets heavier as health drops. |
| Low health | Edges dark, grain heavy, sound muffled, slow heartbeat | Clears slowly when you're healed or revived. |
| Low oil | No camera effect. The world dims. | Keep the screen clean for this one. |
| Dawn | Grain fades, colors warm up over 5 s | Feels like relief. |

## 2. Grabbed by a Crawler (the downed sequence)

When a Crawler's attack takes your last health, it grabs you. About 2 seconds, played the same way every time so it reads clearly: 1. **0.0 s:** the Crawler lunges. Camera snaps toward its face (it fills about half the screen). Sound cuts to near silence for a beat. 2. **0.2 s:** a shriek and a wet slam. Strong shake. Screen flashes dark, not red. 3. **0.5 s:** you are thrown down. Camera drops to the floor with a hard thud and a slight roll, then settles low, at lying height. 4. **1.0 s:** muffled sound, heavy grain, dark edges, ringing in the ears fading in. Your keeper reaches out (downed loop). 5. **2.0 s:** downed state. Teammates hear your keeper call out and see the edge marker.

Rules: no blood, no wounds, no gore. The fear comes from how close the face is and the sound, not from damage. The Crawler doesn't stay on you; it moves on to the next target, so friends can reach you.

### Bleeding out (out until dawn)

After 30 seconds downed with no revive: 1. Heartbeat slows and stops. Sound fades to wind only. 2. The camera rises slowly out of your body, up and away, the view going gray and colorless. 3. A fade to black over 2 s, then you're watching a teammate. One small line: "Out until dawn."

### Whole team down (run lost)

1. The last keeper's grab plays as above.
2. Cut to a wide shot of the lighthouse from the sea. The lamp flickers twice and goes out.
3. Pale shapes climb the tower in the dark. Wind and waves only. Fade to the end screen: "The light went out."

### Run won

Dawn light spreads across the fog, the creatures sink back into the sea, a ship horn far away. Camera pulls back to show the tower in morning light. End screen: "You saw the dawn."

## 3. VFX

Keep particle counts low for phones. Every effect has a phone version with fewer particles.

### Light and weapons

- **Spotlight sweep beam:** a soft, wide volumetric cone (layered transparent beams) catching the fog and rain. Rain streaks lit inside the beam. The shaft ends where it hits, a real shadow-casting light lights what it lands on, and climbers throw shadows down the wall. How it is built: Feel tab, section 4.
- **Spotlight focus beam:** narrow and brighter, a heat ripple along the beam, a bright spot where it hits. Steam rises from wet rock and from creatures in it.
- **Lens glow when hot:** lens rim and the vent on the back of the drum glow orange from half heat, then red from 80%, and steam hisses off the lens. On overheat (6 s of Focus, Design Doc section 5) a puff of steam bursts from the vent and the glow fades as it cools (Feel tab, Spotlight Focus).
- **Lantern:** warm flickering flame, light that wobbles. Raised to burn: the light flares brighter and a short heat shimmer pushes forward.
- **Rifle shot:** a short bright muzzle flash and a puff of gray smoke that the wind carries off. A tiny spark where it hits stone or iron. On a creature: dark seawater bursts out. A headshot puts out the eye glint.
- **Flare pistol shot:** a bright muzzle flash, a burning red-orange flare that arcs, trails smoke and sparks, and lights everything near it for 10 seconds while it burns on the ground or the wall. Red light, long shadows.
- **Calling the ship:** the signal gun on the balcony rail fires a red rocket that climbs over the harbor, hangs high and drifts down slowly. Sound: a deep thump and a rising whistle, then the ship's horn.
- **Shade (from night 2):** a gray fog outline in the Crawler's shape that fades in over 0.2 s where light touches it and fades out 1 s after the light leaves. Its eye glints brighten in the beam like a Crawler's. Its wet slaps on stone always play, seen or not. **Added Dec 16, 2026:** once any light touches it, every keeper sees a faint pale outline of it through the fog for 5 s, fading over the last 1 s (how to build it: Feel tab, Finding Shades). In the dark, rain splashes in small gray specks off its head and shoulders, within 80 studs of the camera. Lightning does not reveal it.

### Creatures

- **Eye glints:** two small cold-white points that catch the light, seen first in the fog.
- **Dripping:** constant small water drips and a wet sheen.
- **In the light:** steam rising off the skin, the creature flinching.
- **Knocked off the wall:** it falls flailing to the yard, slams into the rock and bursts into dark water and mist on impact.
- **Death:** the body collapses into dark water that splashes outward and a cloud of gray mist that drifts away over 1.5 s.
- **Landing zone:** a faint green-white glow under the water, rising bubbles, then the creature breaks the surface.

### World

- **Rain:** angled by the wind, heavier on later nights. Splashes on the balcony floor and rail.
- **Fog:** thick and layered, drifting. Patches of fog rolling past the tower.
- **Sea spray:** waves crash on the rocks and throw white spray, salt mist near the cliffs.
- **Lightning:** a real fork in the distance, lighting the fog from inside.
- **The lighthouse beam:** the big lamp's beam turns slowly overhead all night, lighting the fog as it passes. It is separate from the spotlight.
- **Oil:** dark oil glugging from the barrel into the funnel. The oil level visibly rises in the tank's glass tube.
- **Ship:** warm lamps glowing in the fog first, then the hull appears. Smoke from its funnel.
- **Dawn:** fog thins and turns pale pink-gray, light rays through the gaps.

### Film grain

A light, moving grain over everything. Heavier when hurt. Off switch in settings. - **How to build it (added Dec 15, 2026):** one full screen ImageLabel on a ScreenGui with a gray noise texture (about 256 by 256, tiled). Every 1/12 s, swap between 4 noise frames and move the tile offset to a random spot, which gives the flicker of real film without costing the phone much. ImageTransparency about 0.92 normally, down to about 0.8 at low health. Keep it low in contrast: grain is fine noise, never a flash. - A soft dark vignette sits on the same ScreenGui, and it is what darkens when hurt. - On Low graphics the grain keeps one frame and only moves its offset.

### Flashing and motion safety (added Dec 15, 2026)

Follow the usual game photosensitivity limits (the same ones Xbox's accessibility guideline 118 uses). Removing triggers matters more than the warning: - **No more than 3 flashes a second** over a fifth of the screen or more. Lightning is one 0.1 s flash with at least 2 s before the next. Holding Fire shoots about 2 times a second and the muzzle flash covers a small part of the screen, so it is safe. - **No bright red flashes**, at any size. Getting hit and getting grabbed flash dark, never red (already the rule). - **No high contrast stripes** filling a fifth of the screen or more, such as flickering bars or the beam strobing through railings close to the camera. - **Reduce flashing on:** no full screen lightning flash, the grabbed sequence fades to dark over 0.3 s instead of flashing, muzzle flash at half brightness, bloom lower, and the headshot cross grows instead of flashing brighter. - **Reduce motion on:** no head bob, no small camera motions or shot shake, no field of view change when sprinting, and the hit jolt and grab shake drop to a quarter. - **Test:** record a night on a phone, including a storm with lightning and a long hold on Fire, and run it through a free flash checker such as PEAT (the Photosensitive Epilepsy Analysis Tool). LATER storm modifiers like constant lightning must pass the same test.

## 4. Sound

Sound does half the work in horror. Use real recorded sounds (Roblox audio library or free sound libraries), never cartoon sounds.

### Always playing (ambience)

- Wind, gusting and whistling around the tower and through the rail. Louder the higher you are.
- Rain, changing with where you stand: on glass in the lamp room, on iron on the balcony, on stone below.
- Waves crashing on the rocks, louder near the cliffs and the harbor.
- The building: creaking iron, the lens mechanism ticking as it turns, a door banging somewhere.
- A distant foghorn now and then.

### Players

- Footsteps that change with the surface: iron balcony (ringing), stone stairs, wet grass, wooden dock.
- Breathing: calm normally, heavy when sprinting or carrying, ragged when hurt.
- Lantern: a soft flame flutter, a roar when raised to burn.
- Rifle: a sharp, echoing crack that rolls off over the sea, then the metal clack of the lever. Reload: one brass round clicking in at a time. Empty: a dry click. Hit: wet thud. Headshot: a sharper crack.
- Flare pistol: a deep pop and the hiss of the burning flare, a metal clack when you break it open, the click of shells.
- Carrying the barrel: sloshing oil, strained breathing, a heavy thud when set down.
- Pouring: oil glugging, then the generator pitch rising as the tank fills.
- Downed: a keeper's shout, then pained breathing. Revive: cloth, effort, a gasp.
- Ping (added Dec 16, 2026): a soft brass ting from the ping's direction, team only. Never heard by creatures, and under gunfire in the mix.

### Spotlight

- Turning the mount: heavy gears grinding, a metal groan.
- Rolling around the rail: iron wheels rumbling on the track, a clank at each rail joint.
- Sweep: a low hum. Focus: a rising buzz and a crackle of heat. Hot (80%): a hiss and a warning tick, about 3 a second. Overheated: a sharp hiss and a hard click as it drops to Sweep, then a soft click when Focus is ready again.
- Low oil: the lamp sputters and flickers with a crackle.

### Creatures

- Each creature has a sound you hear before you see it.
- Shade marked (added Dec 16, 2026): a short, dry hiss like steam on a stove from where it is, heard by every keeper nearby, the first time light marks it, so heads turn toward it.
- Crawler: wet slaps of hands on stone while climbing, clicking breath, a gurgling growl, a shriek when burned, a hiss in the light.
- Climbing over the rail: claws scraping on iron, close and sharp. The scariest sound in the game.
- Death: a wet collapse and a splash, then a hiss of steam.
- Knocked off: a fading shriek, then a heavy wet slam on the rocks below.

### Events

- Landing zone opening: a deep bubbling surge from the sea.
- Ship coming: its foghorn, getting closer. Docked: the harbor bell rings.
- Lightning: a crack, then rolling thunder.
- Wave starting: the wind picks up and a low drone swells.
- Dawn: the wind dies down, gulls, a single soft bell.

### Music

Almost none. A low, slow drone that swells during waves and fades in the lulls. A few quiet notes at dawn. No music in the lobby except the sea and a distant bell.

### Mixing priority

1. Creature sounds near you (always heard first)
2. Downed teammate calls
3. Your weapons
4. Ship and landing zone signals
5. Ambience and music (lowest)

## 5. Order to build

Grey box needs only: rifle shot, hit and headshot sounds, creature death, knocked-off fall and impact, grab sequence, rain and wind. Everything else comes in the art pass.

# Daymark - UI (version 1)

Made Dec 14, 2026. **Rule: if the world can show it, the screen doesn't.** During a night, the screen holds almost nothing. Information lives on objects in the lighthouse, in light and in sound.

## On screen during a night (the only things)

- **Center dot:** small, soft white, slightly see-through. Grows a little while aiming.
- **Interact prompt:** one small word near the dot when you look at something you can use ("Pour", "Take lamp", "Revive"). Phones show it as a button.
- **Phone controls:** move stick, sprint, crouch, aim, fire, lantern and flare, plus use and a small reload icon only when they do something (exact sizes and positions in the Controls tab). No jump button. Same faded style, as small as Roblox allows, and they fade almost out after 3 s with no touch. An optional left Fire button is a setting, off by default.
- **Film grain:** the overlay, with its off switch in settings.
- **Pings (added Dec 16, 2026):** the one thing players put on the screen for each other: a small off-white diamond on the spot a keeper aimed at, or on the spotlight, an oil barrel or the generator with that object's small icon inside. Over fog and rain, never through the tower. No words, names or distances. Rules in Design Doc section 17, Pings.

## Shown in the world instead of on screen

| Information | How players see it |
| --- | --- |
| Oil left | A glass gauge on the generator and a needle in the lamp room. The lamp itself dims and flickers when oil is low. |
| Spotlight heat in Focus mode | Focus overheats after 6 s (Design Doc section 5). The lens and the vent on the back of the drum (which the operator's camera sees) glow orange from half heat, then red with a hiss and a ticking sound. When it overheats the beam drops to Sweep by itself and the Mode button grays out until it has cooled. No heat bar. |
| Your health | The screen edges darken and the grain gets heavier. Breathing gets louder. No bar. |
| Rifle rounds | No counter. You hear the dry click when empty, and the reload is one round at a time. |
| Flares left | 2 flare shells on the keeper's belt; you can see how many are left. |
| Hits and headshots | The dot turns into a small cross for a moment; a headshot flashes brighter with its own sound. No numbers. On Nightmare the cross is off and only the sounds are left. |
| Where enemies land | The landing zone glows green in the fog. Lightning shows the next one. By difficulty (Design Doc section 17): brighter on Easy, faint on Hard, and no glow on Nightmare, where the foghorn and the wind tell you the side. |
| Ship arriving | Foghorn sound and the ship's lights in the fog. The harbor bell rings when it docks. |
| Standing at the signal gun when it can't fire | The Use button reads "Ship already coming" (a ship is coming or docked) or "Pour the last barrel first", grayed out. No other note. |
| Teammate down | A small red marker at the screen edge pointing to them, plus their voice calling out. This is the one exception, because finding them matters. Off on Nightmare, where only the voice is left (Design Doc section 17). |
| Night number | Fades in as text for 3 seconds at dusk ("Night 2"), then disappears. |
| Time to dawn | The sky slowly gets lighter. No timer. |

## Dawn vote (between nights)

- Shown in the world: three pieces of salvage on the beach in a shared camera shot (see `Daymark - Moments`, section 14).
- Before the vote (added Dec 16, 2026): the night's grade fades in under "Dawn" for 2 s ("Night 2 · A"), the letter at title size and the rest in light gray. No sound, no color.
- On screen only: the name and one line floating above each piece, each player's lantern flame above the piece they voted for, and a thin countdown bar at the bottom.
- LATER, with Robux items: a small label bottom right, "New Salvage · 19", until someone on the team buys it that dawn. Then the pieces sink, three new ones wash up (about 2 s), the bar refills, and one line shows: "New salvage washed up".

## Menus outside a night

- **Loading screen warning (added Dec 15, 2026):** the first thing a player sees on every join, on Daymark's own loading screen (a script in ReplicatedFirst removes Roblox's default one). Fog and the sound of rain behind a small dark panel, plain white text:
  - **Text:** "This game has flashing lights (lightning and gunfire) and camera motion (head bob and shake), which can affect people with photosensitive epilepsy or motion sickness. You can turn both down below or in Settings at any time."
  - **Two switches:** "Reduce flashing" and "Reduce motion", both off by default, set on the spot so a player who needs them never sees a flash first. They are the same switches as in Settings.
  - **Continue:** shows once the lobby has loaded. The panel waits for a tap on a player's first join; after that it moves on by itself after 4 s unless touched, so returning players aren't slowed down.
  - Roblox doesn't require this warning, but it is the safe and normal thing to do, and the game still has to stay under the flash limits in the VFX tab: a warning is not a substitute for that.

- **Brightness check (added Dec 15, 2026):** right after the warning on a player's first join, and again from Settings at any time. Daymark is meant to be dark, and a phone at low screen brightness or a cheap monitor can turn the fog into a black wall, so every player sets it once for their own screen. Laid out like screenshot 13:
  - **Why not real gamma:** Roblox gives games no gamma control. The check moves two things on the player's own client only: `Lighting.ExposureCompensation` (how bright the whole 3D scene is) and a `ColorCorrectionEffect` named "Brightness" (a small lift to `Brightness` and a small drop to `Contrast`, so the dark parts open up without the beam and lamps going white). Nothing changes for other players and nothing goes to the server except the saved number.
  - **Two panels, black and white (changed Dec 15, 2026):** side by side, each with the same small lighthouse symbol on it, the way most games do it. The black panel's lighthouse is only a few shades lighter than the black; the white panel's lighthouse is only a few shades darker than the white. Labels under them: "Just visible" and "Still visible". Too dark and the black panel's lighthouse disappears; too bright and the white panel's lighthouse fades into the white. The right setting is where both just show.
  - **Built in the world, not as screen images:** lighting and post effects don't touch GUI images, so a panel drawn on screen would never change as the slider moves. The two panels are two flat parts on a small test set under the lobby, lit with the night settings from the Feel tab, with the lighthouse as a `Decal` on each. The camera faces them straight on and the text, slider and description sit on screen around them. Starting colors: black panel RGB 8, 8, 8 with the lighthouse at 20, 20, 20; white panel 242 with the lighthouse at 226. Tune both in playtests so that at step 5, on an average phone at medium screen brightness, both lighthouses only just show.
  - **Text, top left:** "Brightness". Under it: "Move the slider until the lighthouse on the black panel is only just visible. The one on the white panel should still show too."
  - **One slider:** 11 steps, 0 to 10, starting at 5. Each step moves exposure by 0.1 (from -0.5 to +0.5) and the color lift by 0.01. The top step is a hard cap: even at 10, a Crawler past the fog's end stays hidden and the beam still reads as the brightest thing on screen, so turning it up can't be used to see through the fog (Feel tab sets the fog). A small "Reset" label puts it back to 5.
  - **Description panel, right:** what it does ("Changes how bright the night looks on your screen only. Turn your screen brightness up first if you can, then set this.") and what too dark and too bright look like.
  - **Continue:** bottom right, works at any slider position. On a phone the slider is wide and sits low so a thumb can drag it.
  - Applies everywhere (lobby, match, cutscenes) from the moment the saved number arrives, in the same ReplicatedFirst script that reads the comfort switches, so nobody sees a too-dark first frame on a later join.
- **Lobby:** party pads in the world with a floating count ("2 / 4") and a countdown above them. Added Dec 16, 2026: the count also names the difficulty ("Normal · 2 / 4"). The first keeper in taps the painted board on the bow post to change it, from the ones they have unlocked; locked ones show gray with "Win Normal first" (Design Doc section 17). A small corner button opens settings. Logs has no button: it opens at the reading desk inside the Seamen's Bethel (the letters, below).
- **Settings:** camera sensitivity, **Brightness** (the same slider, plus a "Check again" label that opens the brightness check), **Cutscenes** full or short (short by default after your first win), film grain on/off, **Reduce flashing** on/off, **Reduce motion** on/off (the same switches as the loading screen warning), **Tips** on/off (on by default; turns off the short tips in every run, Design Doc section 15), sound volume, phone button size.
- **End screen (updated Dec 15, 2026):** the win screen and the lost screen share one layout, laid out in Moments section 15: a title with the dawn or lantern icon top left, a row per keeper with their night (knocked off, headshots, revives, barrels) on the left, the run on the right with your updated record, and "Play again" and "Back to lobby" bottom right. Added Dec 16, 2026: under the title, the night grades as five letters in a row (a dash for nights not reached), and two tabs over the left list, **Crew** (the keeper rows) and **You** (the run report: headshot rate, oil per kill, lamp damage, fastest carry, each beside your best on this difficulty, with "New best" in off-white where you beat it). The difficulty shows in light gray after the run time ("Five nights · 21:08 · Normal"). LATER, with coins: "+250 coins" in gold in the right panel, and under it one light gray line saying where they came from: "Waves 75 · Dawns 100 · Win 75" (Design Doc section 8, Dec 16, 2026).
- **Coins (LATER):** shown only in the lobby, small in a corner, and at the workbench. Never during a night.
- **Workbench (LATER):** the rifle lies flat on the bench in the world, with the camera looking down at it (Design Doc section 8 has the full flow). The menu style below applies, framed so the rifle stays visible in the middle. On screen only:
  - **Slots (updated Dec 15, 2026):** seven tabs along the top (Barrel, Tube, Sights, Lever, Stock, Grip, Wrap), scrolling sideways on phones. The chosen tab is a solid white bar with dark text. An "Upgrades" label sits at the right end of the tab row.
  - **Part list:** a narrow column on the left, one row per part: the name, and "Owned" or the price. The chosen row is a solid white bar.
  - **Wrap tab:** the same list, with Bench wraps (price or Owned) first, then owned crate wraps, then crate wraps you don't own grayed out as "Crate only". A label at the bottom left: "Open a crate · 150". Wraps have no stat bars; the panel says "Looks only".
  - **Description panel:** on the right: the part name, one line, a short bar for each stat it changes (white for a gain, a dim red for its downside), a line "Made up by: Rope Grip", and under a thin rule the whole rifle's stats with this part fitted (screenshot 5). Showing the part and the whole rifle side by side is the idea taken from Weird Gun Game: you see one part cancel another's downside before you buy.
  - **Action labels:** "Buy · 75", "Fit" or "Fitted" bottom right.
  - **Upgrades panel (added Dec 15, 2026):** four rows (Reload speed, Steadiness, Aim-in speed, Recoil), each with five small pips, the gain so far ("+12%") and a label "Upgrade · 70", or "Maxed" at level 5. Wood stains sit on the Stock and Grip tabs as a small row of color chips under the list.
  - **While the hands work:** everything hides except a small "Skip" label at the bottom right.
  - **Coins:** top right, the one gold number, only while at the bench.
  - **Back:** top left.
- **Crate screen (LATER, added Dec 15, 2026):** opens from the Wrap tab, over the bench. List left: only the guns you own, each with "3 of 12 left"; a gun with nothing left is gray. Panel right: the odds, one row per rarity with its chance and how many are left ("Treasure 10% · 1 of 2 left"), and below that the names of the wraps you could still get. One label bottom right: "Open · 400". Coins top right. Then the reveal (Design Doc section 8) with only "Skip", then "Equip" and "Keep".
- **Robux items (LATER, added Dec 15, 2026):**
  - **Get Up:** while you're downed or out until dawn, one small label bottom right, "Get up · 49". It disappears once used that night. Nothing else on the downed screen changes.
  - **Shop board in the lobby:** two tabs, Coins and Passes. Coins lists the four packs (coins on the left, Robux price on the right). Passes shows Double Coins with one line and "Owned" or its price. Gold is used only for the coins amounts.
  - **End screen:** with Double Coins, the coins line reads "+500 coins (x2)".
- **Shop:** later, not version 1.

## Logs: the letters (added Dec 15, 2026)

Players find the lore letters on Fish Street in the lobby (Lore tab, Where the letters are found). Every letter they find is kept here to reread. It follows the menu style below and screenshots 14 (category list and list), 1 (rows with counts on the right) and 10 (the picture viewer, for reading).

- **Where it opens (changed Dec 16, 2026, Nicholas):** the reading desk inside the Seamen's Bethel, by the stove: a place you walk up to, like the workbench, not a menu button (World and Art tab). Within 8 studs the interact word reads **Logs**. The camera eases over the keeper's shoulder to look down at the desk (0.4 s) and the screen opens framed around it; **Back** returns the camera. Picking up a letter anywhere on Fish Street still opens it straight in the reader. Not during a run: during a night the screen holds almost nothing, and between nights is the salvage vote.
- **Behind it:** the desk and its letter rack, dimmed and blurred, like every menu.
- **Top:** "Logs" top left. Top right, in light gray, how many are found: "9 of 18". It turns gold once all 18 are found, the one gold on the screen.
- **Left column, by writer:** "All" first, then one row per writer (Edwin Pruitt, Capt. Dunmore, Northgate Co., Dr. Hale, Harbor Board, Pip Doyle, G. Marsh, Silas Venn, Capt. Calder, Abel Venn), each with a count lined up on the right ("2 / 3"). The chosen row is a solid white bar with dark text. A last row, **Heard**, holds the two spoken documents.
- **Middle list:** one outlined row per document in story order (by date, not by when it was found): the date in light gray on the left ("Oct 12, 1923"), a short title ("Letter to his mother"), and "New" on the right until it has been opened once. A letter that is out on Fish Street for this player but not picked up yet shows as a gray row, "Not found yet", with only the place ("Coal wharf"). Letters not unlocked yet don't show at all; the "9 of 18" says there are more.
- **Right panel:** the writer, the date, "Found: Abel's boathouse", one plain line on what it is ("Pencil letter, 2 pages", never a summary of what happens), and, once both are found, "Read with:" and the other document from the Lore tab's "Read together" list. **Read** label bottom right.
- **Reader:** a breadcrumb top left ("Back / Logs / Silas Venn / Private diary"), the page large in the middle, "Page 2 of 5" under it, "Prev" and "Next" labels bottom left (swipe on phones), and a **Plain text** label bottom right that shows the same words in Roboto Mono on a dark panel, larger and easier to read on a phone. The choice stays on until switched off. How a page looks is an open choice in the Lore tab (my pick: a paper background with a handwriting-style font).
- **Heard:** the two spoken documents list each line that player has heard as a quote, and an empty "..." row for each line not heard yet ("4 of 6 heard").
- **Sound:** a paper rustle when a letter opens, a soft page turn for Next.
- **First letter ever found:** after closing the reader, "Added to Logs" shows near the bottom for 3 s.
- **Something new to read:** while anything in Logs is marked New, a small candle-lantern burns on the desk, only for that player, the same cue as a letter waiting on Fish Street. Nothing on screen points to it.
- **Phones:** every row, label and the page arrows at least 44 px tall. The reader page fills the height of the screen.

## Wins and losses above each keeper (added Dec 15, 2026)

A small tag over each keeper's head, in the same style as the menus, so the record reads like part of Daymark and not like a Roblox default.

- **Look:** a thin near-black strip, about 70% opaque, sharp corners, a 1 px light gray outline, no glow or shadow. Above the strip, the player's display name in off-white. Inside the strip, two icons with their counts, split by a thin 1 px rule: the **win icon** and the win count in off-white, then the **loss icon** and the loss count in light gray. Roboto Mono at the small label size.
- **The icons (made Dec 15, 2026):** thin line icons with square ends, to match the sharp menu style. **Win: a dawn**, half a sun rising on the horizon with five short rays, because a win is seeing the dawn after night 5. **Loss: the light out**, a keeper's lantern gone dark with a thread of smoke rising, because a loss is the light going out. White on transparent, 128 by 128, in `fog-lighthouse/plan/icons` (PNG to upload, SVG to edit). Tint them in Roblox with `ImageColor3`.
- **Gold, rarely:** while a player is on 3 or more wins in a row, the dawn icon turns gold. That is the only color on the tag.
- **New players:** show 0 and 0, like everyone else (Nicholas, Dec 15, 2026).
- **Where it shows:** **only in the lobby** (Nicholas, Dec 15, 2026). Never in a match: not on the boat, during a night, at the dawn vote or on the end screen. In the lobby it also hides while a keeper is at the workbench, so it never sits over the bench camera.
- **Your own tag:** never shown to yourself, so it never sits in your own view.
- **Size and distance:** a BillboardGui on the head, sized in studs (about 4 by 1) so it shrinks with distance like a real sign, about 2.5 studs above the head, and gone past 40 studs. Walls hide it (not always on top). On phones the text never goes below a readable size, and the whole tag fades out instead of turning into a tiny smudge.
- Roblox's own name over the head is turned off (`Humanoid.DisplayDistanceType = None`) so there is one tag, not two.

## Style (changed Dec 14, 2026)

> Replaces the old style (bone-white serif text, no boxes) and the AI-made reference pictures, which are archived. It now follows the 15 game screenshots below. "If the world can show it, the screen doesn't" still holds, and so does "almost nothing on screen during a night".

- **Colors:** near-black and grays only. Text is off-white, with light gray for anything less important. One accent, the lamp's gold, used rarely: coins and the one thing that matters most on a screen. The red downed marker stays as the one warning color.
- **Selected:** the chosen tab or row is a solid white bar with dark text. Nothing else marks it: no glow, no outline color.
- **Lines and boxes:** thin 1 px rules and outlined squares with sharp corners. No rounded boxes, shadows, glows or gradients.
- **Layout:** a list on the left and a description panel on the right. Tabs along the top. Tappable labels along the bottom right.
- **Font (changed from serif):** one clean font everywhere, Roboto Mono (built into Roblox), at three sizes: small labels, body text and titles. That includes the "Night 1" text at dusk and the names over the salvage.
- **Behind menus:** the game world stays, dimmed and blurred, never a flat black screen.
- **Phones:** every row, tab and label is at least 44 px tall, so it's easy to tap. Key hints from the screenshots (\[E\] Confirm, \[Esc\] Back) become tappable labels with the same words.
- **During a night:** none of the menu style shows. Only the dot, the interact word and the faded phone buttons, as above.

## Don't (the generic AI-made game UI look)

Numbers point to the reference screenshots below.

| Don't | Daymark does instead |
| --- | --- |
| Rounded cards and pill buttons | Sharp outlined squares and 1 px rules (1, 4) |
| Drop shadows, glows, neon or gradient fills | Flat near-black and gray, the selected row a plain white bar (9) |
| Frosted glass blur panels | The world blurred behind, panels flat and dark (3, 11) |
| Emoji or stock icon packs | Words first; a few simple line icons only where a word won't fit (14) |
| Bright accent colors everywhere | One gold accent, used once or twice per screen (12) |
| A big centered panel with a title, an icon and three buttons | List left, details right, labels bottom right (2, 4) |
| Bars and counters for things the world already shows | Oil, health and rounds stay in the world (6) |
| Roblox's default buttons and fonts | Custom flat labels, one font (9, 15) |
| Text that over-explains | One short line per item (1, 4) |

## Which screenshot guides which Daymark screen

| Daymark screen | Screenshots |
| --- | --- |
| Settings | 9 (sliders, selected row), 2 (option rows with arrows, description panel), 15 (tabs along the top), 13 (the brightness check after the loading warning, with the black and white lighthouse panels, so the fog reads on each screen) |
| End screen | 8 (one short message, plain buttons), 3 (text panel over the dimmed world) |
| Workbench part list | 4 (list left, item panel right, coins top right), 1 (rows with counts), 5 (stat bars), 11 (slots and a details panel) |
| Crate screen | 4 (list left, panel right, coins top right), 1 (rows with counts lined up on the right) |
| Dawn vote | 6 (a small label floating in the world), 11 (name and one line) |
| Lobby menu and notice board | 12 (tabs and coins top right), 14 (category list and list), 10 (picture viewer for the notice board) |
| Logs (the letters) | 14 (writers on the left, documents beside them), 1 (counts lined up on the right), 10 (the reader: breadcrumb, page large in the middle, one label to close) |

## Reference screenshots (added Dec 14, 2026)

Saved in `references/ui/`. These are screenshots of other games, for reference only: never copy their art, icons, logos or names into Daymark.

**Ignore in every picture:** keyboard and controller key hints (phones use taps, so turn them into tappable labels), other games' names, logos, icons and art, and anything too small to tap on a phone.

### 1. Stash list and grid

![Game screenshot reference: Stash list and grid](img/ui-ref-01.jpg)

- **Follow:** the white title bar, rows split by thin lines, the solid selected row, counts lined up on the right, the short description under the grid.
- **Ignore:** the item icons and the inventory grid; Daymark has no inventory.

### 2. Settings tabs and option rows

![Game screenshot reference: Settings tabs and option rows](img/ui-ref-02.jpg)

- **Follow:** tabs along the top with the chosen one solid white, setting rows with a value between left and right arrows, the description panel on the right, section titles between groups.
- **Ignore:** the red section titles and red highlight row (keep to gray, gold only rarely), the noisy texture on the selected tab, the version number in the corner.

### 3. Notice panel over the world

![Game screenshot reference: Notice panel over the world](img/ui-ref-03.jpg)

- **Follow:** one panel on one side with the game still visible behind it, a white title bar, plain text with space between lines.
- **Ignore:** the teal heading color and the other game's text.

### 4. Crafting list and item panel

![Game screenshot reference: Crafting list and item panel](img/ui-ref-04.jpg)

- **Follow:** list left, item panel right, the currency top right of the panel, one description line under a rule. The best match for the workbench part list.
- **Ignore:** the inventory squares and the health line in the corner.

### 5. Item grid with stat bars

![Game screenshot reference: Item grid with stat bars](img/ui-ref-05.jpg)

- **Follow:** the short stat bars with a label above each, used for what a workbench part gives and costs.
- **Ignore:** the grid, the icon tabs at the top, the mission text top left and the mouse pointer.

### 6. Interact prompt in the world

![Game screenshot reference: Interact prompt in the world](img/ui-ref-06.jpg)

- **Follow:** one small word on a dark strip near the action, nothing else on screen. This is Daymark's interact prompt and the label style for the salvage names.
- **Ignore:** the key letter under it (phones show the word as a button) and the blood.

### 7. Weapon quick list HUD

![Game screenshot reference: Weapon quick list HUD](img/ui-ref-07.jpg)

- **Follow:** small dark see-through tiles kept to one side, the chosen one outlined.
- **Ignore:** the ammo counters and the round ammo dial; Daymark shows rounds by sound, not numbers, and has one gun.

### 8. Autosave notice box

![Game screenshot reference: Autosave notice box](img/ui-ref-08.jpg)

- **Follow:** one short message and one button, centered, with nothing else. The model for the end screen and any warning.
- **Ignore:** the beveled shiny frame and button; keep flat 1 px lines.

### 9. Audio settings sliders

![Game screenshot reference: Audio settings sliders](img/ui-ref-09.jpg)

- **Follow:** the solid white selected row, plain number then a flat bar for each slider, choices written as words with a check mark, section names in gray, the short description on the right.
- **Ignore:** the Esc and Q/E key hints.

### 10. Picture viewer

![Game screenshot reference: Picture viewer](img/ui-ref-10.jpg)

- **Follow:** a breadcrumb at the top left (Back, then where you are), the picture large in the middle, one label to close. For the notice board in the lobby and the reader in Logs.
- **Ignore:** the art itself and the other game's titles.

### 11. Loadout slots and details

![Game screenshot reference: Loadout slots and details](img/ui-ref-11.jpg)

- **Follow:** slots as outlined squares with the chosen one solid white, a details panel with a picture, a name, one line and a few numbers.
- **Ignore:** the triangle layout and the ability icons.

### 12. Inventory tabs and grid

![Game screenshot reference: Inventory tabs and grid](img/ui-ref-12.jpg)

- **Follow:** tabs along the top, groups with a small gray title, the details panel on the right, the counts in a corner of each square.
- **Ignore:** the bright blue currency box (use the gold, once), the item pictures and the many small squares, too small to tap on a phone.

### 13. Brightness setup

![Game screenshot reference: Brightness setup](img/ui-ref-13.jpg)

- **Follow:** three sample pictures with a label under each, one slider, the description on the right, a plain "Continue". Used for Daymark's brightness check (Menus outside a night): two panels, black and white, each with a faint lighthouse, in place of the three pictures.
- **Ignore:** the other game's pictures.

### 14. Category list and track list

![Game screenshot reference: Category list and track list](img/ui-ref-14.jpg)

- **Follow:** a category list on the left with the chosen one solid white, a list of outlined rows beside it, a thin scroll line. The model for Logs: writers on the left, their documents beside them.
- **Ignore:** the cassette icons and the other game's titles.

### 15. Controls rebinding table

![Game screenshot reference: Controls rebinding table](img/ui-ref-15.jpg)

- **Follow:** the tabs and the outlined cells.
- **Ignore:** the key rebinding itself; on phones the controls are set in the Controls tab, not rebound.

## Test

Show a new player 30 seconds of a night with no explanation. They should be able to say how much oil is left and where enemies are coming from. If they can't, fix the world signal before adding anything to the screen.

# Daymark - Tech

> How the code is laid out. Ranges and caps in this tab (5 studs, 8 studs, 40 Crawlers, 10 updates a second) are starting values to tune in playtests. Gameplay numbers live in the Design Doc; this tab says where the code that uses them goes. If the two disagree on a number, the Design Doc wins.

## The one rule

The server decides everything that matters: damage, health, oil, lamp health, who is downed, which salvage piece won, when the night ends. The phone only shows things and sends what the player is trying to do. Never trust a number the client sends.

## Two places

| Place | What's in it |
| --- | --- |
| **Lobby** | The mainland pier, party pads (1 to 4 players), the rowing-out moment, the lore letters and the Logs desk in the Seamen's Bethel (added Dec 15, 2026; a desk to walk up to since Dec 16, 2026). No combat. |
| **Match** | The island and lighthouse. One reserved server per group, made with `TeleportService:ReserveServer`, so strangers never join a run halfway. |

The lobby sends the group with `TeleportService:TeleportAsync` and passes only the party list. When the run ends, "Back to lobby" teleports everyone back. Test teleports in a published game, because they don't work in Studio.

## Folder layout

```
ReplicatedStorage/
  Shared/
    Config.lua        -- every number from the Design Doc, in one table
    Salvage.lua       -- the 20 version 1 salvage pieces as data (Salvage tab)
    Net.lua           -- creates and returns every RemoteEvent
    Logs.lua          -- the 18 lore documents: number, writer, date, title, lobby spot, unlock order, pages, read-together links, spoken line ids (both places)
  Assets/             -- Crawler model, rifle, lantern, barrel, VFX
ServerScriptService/
  Main.server.lua     -- starts the services below in order
  Services/
    NightService      -- dusk, waves, lulls, dawn, win and lose
    CrawlerService    -- spawning, climb lanes, AI, health, death
      WallSlots       -- columns, spacing, caps, the wait ring (Feel tab)
    CombatService     -- checks every shot and lantern burn, applies damage
    LampService       -- lamp health, oil gauge, spotlight state (mode and Focus heat) and carriage position on the rail
    ShipService       -- signal gun call, ship, barrels, pouring
    PlayerService     -- keeper rig, health, downed, revive
    SalvageService    -- the dawn vote and the salvage the team has taken
    DataService       -- saving (see below)
    LogService        -- lobby place only: which letters show for each player, pickups, read marks, the Logs desk's rack (Lore tab, Where the letters are found)
StarterPlayerScripts/
  Client.client.lua   -- starts the controllers below
  Controllers/
    InputController   -- touch, keyboard and controller to the same actions
    CameraController  -- over-the-shoulder camera, aim, lean over the rail
    WeaponController  -- rifle, flare, lantern: animations, sounds, muzzle flash
    HudController     -- the buttons and the few things on screen
    EffectsController -- fog, rain, lightning, beam visuals (key light, far spot, shaft, rain in the beam)
    CrawlerView       -- draws Crawler models from the pool, places them from CrawlerState
```

Each service is a ModuleScript with `Init()` and `Start()`. Main calls every `Init` first, then every `Start`, so services can find each other without load-order bugs.

## Remote events (client to server)

Name them once in `Net.lua`. The server checks every one before acting on it.

| Event | Sent when | Server checks |
| --- | --- | --- |
| `FireRifle(origin, direction, shotTime)` | Each shot | Player alive, has a round, fire rate not exceeded, origin within 5 studs of their head. Server does its own raycast against the Crawlers' positions at `shotTime` (at most 0.3 s back, Feel tab). |
| `AimPitch(angle)` (unreliable) | Up to 10 a second | A number between -80 and 80. Passed on to the other players so their phones tilt this keeper's arms and head (Feel tab, section 3). |
| `Reload()` | Reload starts | Not already full. Server adds one round per loop of the reload, at the timing in the Animations tab. |
| `FireFlare(direction)` | Flare fired | Has a flare left. |
| `FireSignalGun()` | Signal gun fired (added Dec 15, 2026) | Within 6 studs of the gun, not carrying or downed, no ship coming or docked, and the last ship's barrels poured or gone (`Balance.SignalGun`). |
| `SetLantern(on)` | Lantern raised or lowered | Alive. Server does the burn cone itself each step. |
| `UseSpotlight(on, aimDirection, railAngle)` | Taking, aiming or rolling the spotlight | Standing at the handles, nobody else on it. Aim is rate limited. `railAngle` (where the carriage is on the rail) may not change faster than the roll speed allows since the last update, plus a little slack. The server moves the carriage and keeps the operator beside it; everyone else sees it through replication. Switching mode goes through the same event (added Dec 15, 2026): the server keeps the Focus heat, refuses Focus while it is locked, and drops the beam to Sweep itself on overheat (`Balance.Spotlight`). |
| `Interact(target)` | Pick up a barrel, pour, revive | Within 8 studs of the target. |
| `SetTips(on)` | Tips switched in Settings | `on` is true or false. Saved with the other fields; tips show on the client only. |
| `SetComfort(reduceFlashing, reduceMotion)` | Loading screen warning or Settings (added Dec 15, 2026) | Both true or false. Saved with the other fields so the next join applies them before anything flashes; used on the client only. The loading screen script in ReplicatedFirst reads them as soon as the saved data arrives. |
| `SetBrightness(level)` | Brightness check or Settings (added Dec 15, 2026) | A whole number from 0 to 10. Saved as `brightness` (default 5); the client applies it as exposure and color correction on its own screen only (UI tab). |
| `PickUpLog(docId)` | Picking up a letter on Fish Street (added Dec 15, 2026) | In the lobby, within 8 studs of that letter's spot, unlocked for this player (from `runsPlayed` and `wonBefore`, in the order in `Logs.lua`), not already found. Adds it to `logsFound` and saves. |
| `ReadLog(docId)` | A letter opened in the reader | Found by this player. Adds it to `logsRead` (clears "New"). Opening Logs at the Bethel desk needs no remote of its own (added Dec 16, 2026): the phone opens the screen when its keeper interacts within 8 studs of the desk, and `LogsChanged` already holds the lists. |
| `Ping(position)` | The Ping button, Q, middle click or D-pad down (added Dec 16, 2026) | In a match with teammates, not resting (3 pings in 5 s, then 4 s). The server casts a ray from the keeper's head toward `position`, at most 250 studs. If the ray passes within 3 degrees of the spotlight, an oil barrel or the generator, the ping tags that object; otherwise it is a spot where the ray hits. Never a creature or a keeper. It replaces the keeper's old ping and sends `PingPlaced(keeper, kind, object or spot, lasts)` to teammates only. |
| `PickDifficulty(name)` | The first keeper in a rowboat taps its bow board (added Dec 16, 2026) | In the lobby, first in that boat, the countdown not yet at 5, `name` is a version 1 difficulty (Easy or Normal; Hard and Nightmare LATER) and unlocked for this player. The match server reads the boat's difficulty when it starts and applies `Balance.Difficulty` itself. |
| `VoteSalvage(pieceId)` | Dawn vote | The piece is one of the three offered, one vote per player (a player can change it until the timer ends). |
| `OpenCrate(gunId)` (LATER) | Opening a Gunsmith's Crate | In the lobby at the bench, owns the gun, has 150 coins, at least one crate wrap left for that gun. Server rolls, takes the coins and adds the wrap in one `UpdateAsync`. |
| `BuyPart(partId)` (LATER) | Buying at the workbench | In the lobby, within 8 studs of the bench, the part exists, not already owned, enough coins. Take the coins and add the part in one `UpdateAsync`. |
| `EquipPart(partId)` (LATER) | Fitting a part | In the lobby, owns the part. The hands animation starts on the tap and runs on the client only; the swap at its end waits for the server's yes. If the server says no, the hands put the old part back. |

## Server to client

`NightChanged`, `LampChanged`, `OilChanged`, `SalvageOffer`, `SalvageChosen`, `PlayerDowned`, `PlayerRevived`, `RunEnded`, `CrawlerEvent`, `LogsChanged` (lobby: found, read and heard lists, added Dec 15, 2026), plus `CrawlerState` and other keepers' `AimPitch` on unreliable events. Keeper health and positions go through normal Roblox replication.

## Shooting and hit checks

1. The client plays the shot at once (animation, flash, sound, tracer) so it feels instant.
2. It sends `FireRifle` with where it aimed.
3. The server raycasts from the player's head along that direction, against Crawler hitboxes only. A hit on the `Head` part counts as a headshot.
4. Touch players get the bigger hitboxes from the Controls tab. Do this with a separate invisible hitbox part on each Crawler, sized up only for shots from touch players.
5. Aim help (slowdown and soft pull) is client only, in CameraController. It never changes what the server counts as a hit.

## Crawlers

- Start with a cap of 40 alive at once. Test it on a phone in step 2 of the build order and lower it if needed.
- They don't use Humanoids. Humanoids are too slow at this count.
- **Changed Dec 14, 2026 (Feel tab, section 5):** the server keeps each Crawler as data (state, column, height, sideways offset, or a ground position) plus one invisible anchored hitbox model, moved for all Crawlers at once with `workspace:BulkMoveTo` about 10 times a second. It sends the data on an `UnreliableRemoteEvent` (`CrawlerState`) 10 times a second, and big events (died, knocked off, climbed over, attacking) on a normal `RemoteEvent` (`CrawlerEvent`). Each phone draws its own Crawler models from a pool, with an `AnimationController` and `Animator`, 0.1 s behind the newest update and moved smoothly along the column. Parts moved by the server arrive in jumps, which is why the old "PivotTo on the server, smooth on the client" plan could not be smooth.
- **Wall slots:** a `WallSlots` module in CrawlerService gives each climber one of 16 columns (2 per lane) and keeps the spacing and caps from the Feel tab and `Balance.Wall`.
- **Fair hits:** the server keeps each Crawler's last 1 s of positions and checks a shot against where it was at the time the shooter's screen showed, never more than 0.3 s back.
- **Shades (from night 2, added Dec 15, 2026):** the same data, wall slots and hitboxes as Crawlers, with a `Kind` value. Each phone shows a Shade only while its own light check finds it inside the spotlight beam, a flare's light or a lantern cone. The server never hides it from hit checks. **Marked (added Dec 16, 2026):** the server runs the same light check each step for the spotlight, flares and lanterns, and when any light touches a Shade it sets the Shade's `MarkedUntil` attribute to now plus `Balance.Shade.markedTime`. Every phone draws the faint outline while that time hasn't passed, whoever's light it was. The rain splashes are a client-only ParticleEmitter on the Shade's head and shoulders, switched on within `rainSplashRange` of the camera.
- **Hitboxes (Dec 15, 2026):** Head and body part sizes come from `Balance.Crawler.hitbox`; the head is about 1.5 times the head model each way.
- Use `CollectionService` tags (`Crawler`, `ClimbLane`, `LandingZone`) so services find things without hard-coded paths.
- Set network ownership of every Crawler to the server.

## Phones first (full detail in the Performance tab)

- Turn on `StreamingEnabled` in the match place. Keep the tower, balcony, yard and harbor stairs in a `Model` set to `Persistent`, so they never stream out.
- Fog with `Atmosphere`, not with many particle emitters. Rain is one emitter attached to the camera.
- One shadow-casting light at a time: the spotlight. Lanterns use lights with shadows off.
- Target 60 frames a second on a mid-range phone, never under 30. Check with the Micro Profiler at every build step.

## Saving (DataService)

Version 1 saves very little, because progression is LATER. - Saved per player: `nightsBest`, `runsPlayed`, `tipsOn` (true by default; replaces `tutorialDone`, since tips now show in every run until turned off). Added Dec 15, 2026: `wins`, `losses` and `winStreak`. The match server adds a loss the moment a player leaves during a run, and a win or loss to everyone still in the run when it ends, then saves. The server copies all three onto the player as attributes (`Wins`, `Losses`, `WinStreak`), and each phone builds the head tags from those (UI tab). Not leaderstats, because that would also show Roblox's player list. - Per run, not saved (added Dec 15, 2026): the match server counts each player's Crawlers knocked off, headshots, revives and barrels poured, plus the run time, the salvage taken, ships called and oil left, and sends them with the end of the run for the win or lost screen. It also sends the names of players still there at dawn for the journal line in the win cutscene. Saved: `wonBefore` (true after the first win, so later wins play the short cutscene) and `cutscenes` ("full" or "short"). Added Dec 15, 2026: `brightness` (0 to 10, default 5) and `brightnessChecked` (true once the player has pressed Continue on the brightness check, so it shows on the first join only). Added Dec 15, 2026, for the letters: `logsFound` (document numbers found, in the order found), `logsRead` (opened at least once, for the "New" label) and `logsHeard` (spoken line ids such as "17.3", added by the server when it plays Calder's line on a ship call or Abel's line on the pier), plus `logsPlainText` (the reader's Plain text switch). `runsPlayed` counts a run once night 1 has started, won or lost, because one letter unlocks per run. Which letters show is worked out from `runsPlayed`, `wonBefore` and `logsFound`, never sent by the client. - Added Dec 16, 2026 (Design Doc section 17): saved `difficultiesUnlocked` (Easy and Normal from the start; the server adds Hard after a Normal win and Nightmare after a Hard win, LATER) and `bests`, one entry per difficulty with `headshotRate`, `oilPerKill`, `lampDamageWin` and `fastestCarry`. Per run, not saved: each player's rifle hits on creatures, spotlight oil burned and spotlight kills, and each barrel's time from lifting at the dock to the end of the pour; and for each night the lamp health lost, keepers downed, ships called and whether the oil ran out. The server works out the grades and the report, updates the bests and sends them with `RunEnded`; the grade for a night goes with `NightChanged` at dawn. - LATER, smarter creatures on Hard and Nightmare (Design Doc section 17): the server Crawler gets four small rules, all read from `BalanceLater.Difficulty`. Lane pick: with `darkLaneChance`, score lanes with room by their angle from the spotlight and take the farthest. Leave the beam: after `leaveBeamAfter` seconds inside Sweep, request the existing side-shift to an unlit column. Rush: the wait ring counts Lurkers per quarter, and when `rushWhenWaiting` or more wait and the beam is off that quarter, it lets them all join their lanes at once, still inside the wall limits. Targets: after climbing over, pick a keeper within `targetPlayerRange`, first one carrying, reviving or reloading. On Nightmare a few Crawlers path to the cliff path toward a barrel carrier. All of it is server only, so clients see the result through normal replication. - LATER, leaderboards: fastest win and least lamp damage in a win, per difficulty, solo and team, in `OrderedDataStore`, written only by the match server when a run ends. - Use `DataStoreService` with `UpdateAsync`, saving when a run ends and when the player leaves, plus `BindToClose` for shutdowns. - Retry a failed save 3 times with a short wait, then give up quietly. A failed save never stops the game. - Keep the save shape in one place with a version number, so coins and parts can be added later without breaking old saves. - LATER, with the workbench: `coins`, `ownedParts` (a list of part ids) and `equipped` (one part id per slot). Added Dec 15, 2026: `ownedGuns`, `upgradeLevels` (track id to level 0 to 5, replaces `partTiers`), `ownedStains` and `equippedStain`, `ownedWraps` and `equippedWrap` (both per gun). The lobby server rolls crates; the client only plays the reveal of the wrap the server picked. The match server adds team pay as each wave is cleared, at each dawn and for the win, and skips wave and dawn pay for a night the keeper sat idle (updated Dec 16, 2026; no personal bonuses). The lobby server spends them. Coins and parts change only on the server, never from a number the client sends. The server builds the rifle's final stats (parts, then salvage, then upgrades, then BalanceLater.StatLimits, which only exists after version 1) and sends them to the client. - LATER, Robux items (added Dec 15, 2026): developer products (Get Up, New Salvage, coin packs) go through `MarketplaceService.ProcessReceipt` on the server. Grant the item, save it, then return `PurchaseGranted`, so a crash never takes Robux without giving the item. The server checks the limits (one Get Up per player per night, one New Salvage per dawn) before prompting the purchase. Double Coins is a game pass checked with `UserOwnsGamePassAsync` when the player joins. - LATER: part stats live in one `RifleParts` module. The match server reads each player's `equipped` parts when they join and applies the stats on the server.

## Not in version 1

Coins, rifle parts and the workbench, the daily shop, purchases, extra lighthouses. Leave space for them in DataService, but write no code for them yet.

## Tooling

- Work in Studio. Use Rojo with a Git repo only if you already use them; don't set it up just for this.
- Turn on Studio's team test with 2 to 4 players at every build step from step 2 on, because most bugs show up only with more than one player.

# Daymark - Performance (phones first)

> The realistic style, fog, rain, lights and up to 40 Crawlers make this a heavy game for a phone. This tab sets the budgets and the tricks to stay inside them. Budgets marked "start" are starting values to check in playtests; the 150k triangle and texture limits come from the Model References tab. The 150k is for the map only: characters (Crawlers, Shades and keepers) have their own budget below.

## Targets

|  | Target | Never below |
| --- | --- | --- |
| Mid-range phone (about 3 years old) | 60 frames a second | 30 |
| Low-end phone | 30 | 25 |
| Memory on a phone | under 1.2 GB (start) | crashes start around 1.5 to 2 GB on older phones |
| Server heartbeat | 60 | 45 |
| Join to playing | under 15 seconds |  |

Test phone: pick one real mid-range phone and one old one, and check both at every build step. Studio's device emulator shows layout, not speed.

## Budgets

| Thing | Budget |
| --- | --- |
| Whole map | under 150k triangles (Model References tab). The world only, not characters |
| Lamp room | about 15k triangles (Model References tab) |
| Crawler | about 5,000 to 8,000 triangles (lowered Dec 16, 2026 from about 15k): up to 24 climbing at 15k would be more than the whole map. Textures carry the detail. The Shade uses the same mesh |
| Characters in view | Crawlers and Shades: about 24 on the tower at most, so up to about 190k at full detail before `RenderFidelity` Automatic lowers far ones (start); check it on the old phone at build step 2 |
| Textures | 1024 for hero models, 512 for props, one shared trim sheet for railings, stairs and metal |
| Parts and meshes in view | under 3,000 (start) |
| Lights with shadows on | 1 at a time: the balcony spotlight's key light, with its range following the hit. The big lamp's turning beam is `Beam` objects with no shadows. The spotlight's far spot has no shadows and counts as an other light. |
| Other lights | under 12 on at once (start), all shadows off |
| Particles alive on a phone | under 1,500 total (start) |
| Crawlers alive | 40 cap (start), see the Tech tab |
| Animated Crawlers at full rate | nearest 12; the rest animate at a lower rate |
| Sounds playing at once | under 24 (start) |

## Quality tiers

Read `UserSettings().GameSettings.SavedQualityLevel` and the device type once at the start, then pick Low, Medium or High. Let players change it in the menu.

|  | Low | Medium | High |
| --- | --- | --- | --- |
| Rain | 1 emitter, 60 particles | 150 | 300 |
| Spotlight beam | 2 layered beams | 4 | 6 |
| Flare | light only, no shadows, short smoke | light, more sparks | light with shadows, full smoke |
| Fog and Atmosphere | thicker fog, shorter view (hides more) | normal | normal |
| Crawler steam and drips | off | on for the nearest 6 | on |
| Distant waves | flat animated texture | same | mesh waves near the island |
| Lightning | screen flash only | flash plus fork | flash, fork, light on the fog |
| Menu background (lobby, settings, end screen) | world dimmed only, no blur | dimmed plus `BlurEffect` | dimmed plus `BlurEffect` |

The Flare row on High is the only place a second shadow light is allowed. On Low and Medium it casts no shadows.

## Map and streaming

- `StreamingEnabled` on in the match place (Tech tab). The tower, balcony, yard and harbor stairs are a `Persistent` model; everything else can stream.
- Set `StreamingTargetRadius` around 256 studs (start). Fog hides anything past that anyway.
- Use the fog as a tool: what the player can't see doesn't need detail. Far cliffs and the sea edge get simple low-detail meshes.
- Set `RenderFidelity` to Automatic on every MeshPart so far meshes drop detail.
- Anchor every part that doesn't move. Turn off `CanCollide`, `CanTouch` and `CanQuery` on decoration, like rail bolts, kelp and rocks out of reach.
- Merge small decoration into fewer meshes in Blender: one stair mesh, not 90 step parts.
- No unions for anything complex. Use meshes.

## Lighting

- **Changed Dec 14, 2026:** `Lighting.Technology` has been replaced by `LightingStyle`. Use `LightingStyle = Realistic` and `PrioritizeLightingQuality = true`, so a phone that has to scale down gives up view distance (hidden by the fog anyway) before lighting and shadows. If the old phone still drops under 30, turn the spotlight's shadows off on Low first.
- Lights can now reach 120 studs (60 before Sept 2025), but Roblox says a light's cost rises steeply with its range. The spotlight's key light only reaches as far as the beam hits (Feel tab, section 4).
- Lanterns: `PointLight` with shadows off and a small range (start 16 studs). Fake the flicker with a script that changes brightness a few times a second on the client.
- Wall lamps in the stairwell: turn off any that are out of view or more than 60 studs from the camera.
- Fake light where you can: glow textures on windows and the ship's lamps instead of real lights.

## Crawlers

- No Humanoids (Tech tab). The server moves only invisible hitboxes, all at once with `BulkMoveTo`, 10 times a second; each phone draws the Crawler models itself (Feel tab, section 5).
- Every Crawler starts its loops at a random point and plays at its own speed (93 to 107%). It costs nothing and is the biggest fix for a horde that looks fake.
- Crawlers more than 120 studs from the camera (start): stop their animations and hide the steam and drips.
- Reuse Crawler models from a pool: when one dies, hide it and use it again, instead of making a new one. Making and destroying models costs frames.
- One mesh body with a few bones is cheaper than many separate parts.

## Effects

- Every effect has a phone version with fewer particles (VFX and Sound tab). The tier table above decides how many.
- Rain is one emitter attached to the camera, never rain over the whole island.
- Spotlight beam: `Beam` objects, not a big transparent part. Transparent parts stacked on top of each other are one of the heaviest things on phones. Full build and cost table: Feel tab, section 4.
- No `Highlight` outlines on Crawlers: the first one costs up to 1 ms of a phone's graphics time.
- Turn off emitters that are out of view instead of letting them run.
- Limit textures with transparency, like fog cards and kelp, because layered see-through things are slow on phones.

## Scripts

- No `while true do wait()` loops. Use `RunService.Heartbeat` or events, and only one Heartbeat loop per system.
- The server's Crawler update is one loop over all Crawlers, not one script per Crawler.
- Raycasts: only for shots and the lantern cone, with a `RaycastParams` filter that only hits Crawlers and walls.
- Don't send remote events every frame. Spotlight aim and carriage position are sent at most 10 times a second (start).
- Disconnect events when things are removed, so memory doesn't keep growing through a long run.

## Sound

- Load long loops (wind, sea, rain) once and keep them playing; don't recreate them.
- Crawler sounds play only for the nearest few. Far ones share one "distant creatures" loop.

## Workbench close-up (LATER, with the workbench)

- It runs in the lobby place, which has no combat, so the close-up gets more room: the lantern above the bench may cast shadows while the bench is open, and only then.
- Use the same rifle model and part meshes as the match, so nothing has to be made twice. Each part is its own mesh, swapped in and out.
- Load the hands rig, the tool roll and the bench animations only when a player walks near the bench (`ContentProvider:PreloadAsync`), and drop them when they leave.
- Textures: 1024 for the rifle, 512 for the hands and tools.
- Test on the old phone that fitting a part and the camera moves stay at 30 frames a second or better.

## How to check

1. On the phone, open the Developer Console (F9 on PC, or the menu) and watch Memory and frame rate during the busiest night.
2. In Studio, use the MicroProfiler (Ctrl+F6) to see what is slow on a frame.
3. Test the worst case every time: 4 players, night 5, all landing zones active, rain on, flare in the air, spotlight on focus.
4. Write the results at the bottom of this tab after each build step, so the next step starts from real numbers.

## Results log

(Vault Claude: after each build step, add the phone, the tier, the lowest frame rate and the memory on the busiest night.)

# Daymark - Photo Links

Made Dec 14, 2026. Real photo references from Wikimedia Commons, grouped by model. Pages marked "category" hold many photos. Save the best ones into the vault's reference folders. Most Commons photos are free to use as reference; check each file page for its license before using one in a thumbnail or ad.

## Lighthouse tower and rock

- [Fastnet Light (category)](https://commons.wikimedia.org/wiki/Category:Fastnet_Light): the main reference, a granite tower on a sea rock
- [Fastnet lighthouse at night](https://commons.wikimedia.org/wiki/File:Fastnet_lighthouse_at_night_2_%286182566103%29.jpg): the mood at night
- [Fastnet Rock, top of lighthouse](https://commons.wikimedia.org/wiki/File:Fastnet_Rock_-_top_of_lighthouse.jpg): lantern room and gallery up close
- [Fastnet Rock Lighthouse, Cork](https://commons.wikimedia.org/wiki/File:Fastnet_Rock_Lighthouse,_Cork_%288262872235%29.jpg)
- [Skerryvore (category)](https://commons.wikimedia.org/wiki/Category:Skerryvore): the curved taper of the tower
- [Lighthouses on wave-washed rocks (category)](https://commons.wikimedia.org/wiki/Category:Lighthouses_on_wave-washed_rocks): many towers like ours
- [Stone lighthouses (category)](https://commons.wikimedia.org/wiki/Category:Stone_lighthouses)
- [Bishop Rock Lighthouse (category)](https://commons.wikimedia.org/wiki/Category:Bishop_Rock_Lighthouse)
- [Cast-iron lighthouses (category)](https://commons.wikimedia.org/wiki/Category:Cast-iron_lighthouses): iron details for the lantern room

## Lamp room and lens

- [Pigeon Point lighthouse](https://commons.wikimedia.org/wiki/File:Pigeon_Point_Light_house.jpg)
- [Pigeon Point Fresnel lens](https://commons.wikimedia.org/wiki/File:Pigeon_Point_Lighthouse_Fresnel.jpeg)
- [Pigeon Point measured drawing (sheet 4 of 5)](https://commons.wikimedia.org/wiki/File:Pigeon_Point_Lighthouse,_State_Highway_1,_Pescadero,_San_Mateo_County,_CA_HABS_CAL,41-PESC.V,1-_%28sheet_4_of_5%29.png): a real technical drawing, great for exact shapes
- [Lantern room with Fresnel lens, drawing](https://commons.wikimedia.org/wiki/File:Lighthouse_lantern_room_with_Fresnel_lens.png): a cutaway of a lamp room
- [Lantern rooms (category)](https://commons.wikimedia.org/wiki/Category:Lantern_rooms)
- [First-order Fresnel lenses (category)](https://commons.wikimedia.org/wiki/Category:First_order_fresnel_lenses)
- [Chance Brothers lighthouse lights (category)](https://commons.wikimedia.org/wiki/Category:Chance_Brothers_lighthouse_lights): old British lamps and mechanisms
- [Historical cutaway drawings (category)](https://commons.wikimedia.org/wiki/Category:Historical_cutaway_drawings)

## Gallery railing

- [Balcony railings (category)](https://commons.wikimedia.org/wiki/Category:Balcony_railings)
- [Cape Arago Lighthouse (category)](https://commons.wikimedia.org/wiki/Category:Cape_Arago_Lighthouse): good gallery and railing shots
- [Hunting Island Lighthouse (category)](https://commons.wikimedia.org/wiki/Category:Hunting_Island_Lighthouse)

## Spiral stair

- [Lighthouse stairs (category)](https://commons.wikimedia.org/wiki/Category:Lighthouse_stairs)
- [Lighthouse stairs in the United States (category)](https://commons.wikimedia.org/wiki/Category:Lighthouse_stairs_in_the_United_States)
- [Spiral staircase, Cape Hatteras Light Station](https://commons.wikimedia.org/wiki/File:Spiral_Staircase,_Cape_Hatteras_Light_Station_%28Lighthouse%29,_Cape_Hatteras_National_Seashore,_Buxton,_North_Carolina_%2814474794023%29.jpg)
- [Steps at Gibb's Hill Lighthouse](https://commons.wikimedia.org/wiki/File:Steps_at_the_Gibb%27s_Hill_Lighthouse_%2814521937725%29.jp))

## Island, cliffs and sea

- [Sea cliffs (category)](https://commons.wikimedia.org/wiki/Category:Sea_cliffs)
- [Cape Pillar sea cliffs](https://commons.wikimedia.org/wiki/File:Cape_Pillar_Sea_Cliffs.jpg)
- [Crashing waves (category)](https://commons.wikimedia.org/wiki/Category:Crashing_waves): for spray and foam effects
- [Coastal erosion (category)](https://commons.wikimedia.org/wiki/Category:Coastal_erosion)
- [Ships in a Storm on a Rocky Coast, painting by Jan Porcellis](https://commons.wikimedia.org/wiki/File:Jan_Porcellis_-_Ships_in_a_Storm_on_a_Rocky_Coast_-_Google_Art_Project.jpg): mood
- [A Ship Wrecked in a Storm off a Rocky Coast, painting by Pieter Mulier](https://commons.wikimedia.org/wiki/File:Pieter_Mulier_A_Ship_Wrecked_in_a_Storm_off_a_Rocky_Coast.jpg): mood

## Harbor and dock

- [Piers (category)](https://commons.wikimedia.org/wiki/Category:Piers_%28coastal_structure%29)
- [Mooring piles (category)](https://commons.wikimedia.org/wiki/Category:Mooring_piles)
- [Wooden pier pillars](https://commons.wikimedia.org/wiki/File:View_of_wooden_pier_pillars_%28Unsplash%29.jpg)
- [Yarmouth Pier in early morning mist](https://commons.wikimedia.org/wiki/File:The_seaward_end_of_Yarmouth_Pier_in_early_morning_mist_-_geograph.org.uk_-_539816.jpg): the lobby pier mood
- [Culross Pier](https://commons.wikimedia.org/wiki/File:Culross_Pier_-_geograph.org.uk_-_840410.jpg)
- [Hynish pier, Isle of Tiree](https://commons.wikimedia.org/wiki/File:Hynish,_Isle_of_Tiree_-_Pier_-_geograph.org.uk_-_89483.jpg): the real shore station pier for Skerryvore

## Supply ship

- [Meiji Maru, lighthouse tender from 1874 (category)](https://commons.wikimedia.org/wiki/Category:Meiji_Maru_%28ship,_1874%29): the closest real match to our steam tender
- [Lilac, lighthouse tender from 1933 (category)](https://commons.wikimedia.org/wiki/Category:Lilac_%28ship,_1933%29)

## Oil barrel

- [Oil barrels (category)](https://commons.wikimedia.org/wiki/Category:Oil_barrels)
- [Metal drums (category)](https://commons.wikimedia.org/wiki/Category:Metal_drums)
- [An assortment of old oil drums](https://commons.wikimedia.org/wiki/File:An_assortment_of_old_oil_drums_-_geograph.org.uk_-_4508521.jpg): good rust and dents

## Storm lantern

- [Hurricane lamps (category)](https://commons.wikimedia.org/wiki/Category:Hurricane_lamps)
- [Portable lanterns (category)](https://commons.wikimedia.org/wiki/Category:Portable_lanterns)
- [Kerosene lamps (category)](https://commons.wikimedia.org/wiki/Category:Kerosene_lamps)

## Flare pistol

- [Flare guns (category)](https://commons.wikimedia.org/wiki/Category:Flare_guns)
- [World War I German naval flare gun](https://commons.wikimedia.org/wiki/File:World_War_I_German_Naval_Flare_Gun.jpg): closest to the 1900s look
- [Hebel M1894 (category)](https://commons.wikimedia.org/wiki/Category:Hebel_M1894): a real flare pistol from 1894
- [Flare pistol, museum photo 1](https://commons.wikimedia.org/wiki/File:Pistol,_flare_%28AM_775936-11%29.jpg)
- [Flare pistol, museum photo 2](https://commons.wikimedia.org/wiki/File:Pistol,_flare_%28AM_1958.162-12%29.jpg)

## Keeper

- [Lighthouse keepers (category)](https://commons.wikimedia.org/wiki/Category:Lighthouse_keepers): real keepers and their clothes
- [Sandy Cape Light, about 1907](https://commons.wikimedia.org/wiki/File:Sandy_Cape_Light,_ca._1907.jpg)
- [Lazaretto Lighthouse, about 1900](https://commons.wikimedia.org/wiki/File:Lazaretto_Lighthouse,_Baltimore,_Maryland,_circa_1900.jpg)
- [The lighthouse on Eilean Mor, Flannan Isles](https://commons.wikimedia.org/wiki/File:The_lighthouse_on_Eilean_Mor_of_the_Flannan_Isles_-_geograph.org.uk_-_100454.jpg): the real lighthouse where three keepers vanished in 1900, worth reading about for mood

## Monsters

### Frilled shark (head, teeth, eel-like body)

- [Frilled shark (category)](https://commons.wikimedia.org/wiki/Category:Chlamydoselachus_anguineus)
- [Frilled shark](https://commons.wikimedia.org/wiki/File:Frilled_shark.jpg)
- [Frilled shark head](https://commons.wikimedia.org/wiki/File:Frilled_shark_head2.jpg)
- [Frilled shark throat](https://commons.wikimedia.org/wiki/File:Frilled_shark_throat.jpg)
- [Frilled shark head, old drawing](https://commons.wikimedia.org/wiki/File:Chlamydoselachus_anguineus_head_Garman.jpg)

### Giant isopod (shell plates, legs)

- [Giant isopod (category)](https://commons.wikimedia.org/wiki/Category:Bathynomus_giganteus)
- [Giant isopod](https://commons.wikimedia.org/wiki/File:Giant_isopod.jpg)
- [Giant isopod, high resolution](https://commons.wikimedia.org/wiki/File:Bathynomus_giganteus_hi-res.jpg)
- [Giant isopod, video from a deep sea robot](https://commons.wikimedia.org/wiki/File:Bathynomus_giganteus_as_seen_by_remotely_operated_vehicle_%28ROV%29_Deep_Discoverer_at_a_depth_of_816_meters_at_South_Reed,_Gulf_of_Mexico,_2017-11-30.webm): how it moves

### Anglerfish (skin, eyes, teeth)

- [Deep-sea fish (category)](https://commons.wikimedia.org/wiki/Category:Deep-sea_fish)
- [Murray's abyssal anglerfish](https://commons.wikimedia.org/wiki/File:Melanocetus_murrayi_%28Murrays_abyssal_anglerfish%29.jpg)
- [Football fish](https://commons.wikimedia.org/wiki/File:Himantolophus_sagamius_%28Football_Fish%29.jpg)
- [Ceratias holboelli](https://commons.wikimedia.org/wiki/File:Ceratias_holboelli.jpg)
- [Bathychaunax coloratus](https://commons.wikimedia.org/wiki/File:Bathychaunax_coloratus_1.jpg)
- [Deep sea fishes, 1906 drawings (category)](https://commons.wikimedia.org/wiki/Category:Die_Tiefsee-Fische_%281906%29)

### Barnacles (crust on the Crawler's back)

- [Goose barnacles on driftwood](https://commons.wikimedia.org/wiki/File:Goose_barnacles_%28Lepas_anatifera%29_-_geograph.org.uk_-_1159130.jpg)
- [Gooseneck barnacles](https://commons.wikimedia.org/wiki/File:Gooseneckbarnacles.jpg)
- [Pollicipes barnacles](https://commons.wikimedia.org/wiki/File:Pollicipes_pollicipes.jpg)
- [Goose barnacles (category)](https://commons.wikimedia.org/wiki/Category:Lepas)



















# Sparkpit - Game Plan

> One document. Hand this to Claude Code with one build step at a time (section 14).
> Numbers marked *(start)* are first guesses to check in playtests.
> **Name:** Sparkpit is a working title. Another option is **Scrapline**. Search Roblox for both before you pick one.

## 1. Pitch
Build a combat robot in your garage, then drive it into an underground arena against other players' bots. Flip them, saw them, hammer them, shove them into the pit. Every kill and every minute you stay alive earns Scrap, and Scrap buys better parts. When there aren't enough players, computer bots fill the arena, so a match always starts in seconds.

**What makes it stand out:** you *are* the bot. No avatar, no walking. You join, you drive, you fight. Sparks, flying armor and a loud announcer make every hit feel like TV.

## 2. Lessons from Daymark, built in
| Daymark problem | Sparkpit answer |
| --- | --- |
| Too many mechanics | One loop: build, fight, earn, upgrade. Everything else is a part or a mode. |
| Climbing the lighthouse | The arena is flat. Bots drive on one floor. |
| Hard custom animations | No player character at all. Bots are parts moved by physics and code; weapons move with simple tweens. **Zero player animations.** |
| Hard creature model | Bots are boxes, wheels, plates and one weapon. Every part is a small mesh that bolts onto fixed slots. |
| Burned the 5-hour limit on day one | One small build step per Claude Code session (section 14). |

## 3. Who it's for (16+)
- **Tone:** a gritty underground league in an old foundry. Sodium lights, hazard stripes, a crowd behind scratched glass. Not cartoon, not cute.
- **Real competition:** skill decides fights. Driving, timing and build choices matter more than money spent.
- **Builds as identity:** players name their bot, paint it and get a walkout line. That's what 16+ players show their friends.
- **Violence is machine on machine only:** no people get hurt, no blood. Answer Roblox's Maturity questionnaire honestly when you publish; robot-only combat most likely lands at Minimal or Mild.

## 4. Core loop and the first minute
**The loop (one round, 3 minutes):** Garage → Fight → earn Scrap for kills, damage and survival → back to Garage → buy or upgrade a part → Fight again.

**First minute for a new player** *(my pick: fight first, build after)*:
| Time | What happens |
| --- | --- |
| 0 to 5 s | No menu. The player loads straight into the tutorial arena already driving **Rookie**, a ready-made starter bot (Brick chassis, wheels, wedge, steel plates). A big arrow and "Drive: WASD / left stick". |
| 5 to 20 s | Ram a practice dummy into a floor saw. Sparks, a crowd cheer, the announcer: "Now *that's* a debut." |
| 20 to 60 s | Two easy computer bots roll in. Beat them. Each KO pops "+100 Scrap". |
| 60 s | Win screen: **+500 Scrap**. The garage opens with one guided purchase: pick a Flipper or a Spinner, and see it bolt onto Rookie. |
| ~90 s | One big "FIGHT" button sends them into their first real free-for-all. |

Returning players load into the garage menu instead.

**Your call:** if you'd rather new players build first, set `Config.TutorialFirst = false` and the garage opens before the tutorial fight. I suggest fight first, because Roblox ranks games heavily on whether new players stay past the first minute, and a menu before any action is where people leave.

**Track the funnel:** log each tutorial step with Roblox's onboarding funnel events (AnalyticsService) so you can see where new players quit.

## 5. Modes, matchmaking and computer bots
**Servers:** up to 8 players per server. Each server holds the garage menu, one free-for-all arena (the Foundry) and one duel cage. No teleports or matchmaking services in version 1; the server places players itself.

| Mode | Version | Players | Rules |
| --- | --- | --- | --- |
| **Free-for-all** (main) | 1 | up to 8 bots | 3-minute rounds. Drop in any time. When your bot dies you respawn after 5 s *(start)*. Computer bots fill the arena to at least 4 bots and leave as players join. |
| **Duel 1v1** | 1 | 2 | One life. Walkout intros, then 3 minutes. Win by KO, by the pit, or on the judges' score. If nobody else queues within 20 s *(start)*, you fight a computer bot. |
| 2v2 and 3v3 | Later | 4 to 6 | Same arena, team colors, computer bots fill empty seats. |
| Ranked ladder, weekly tournaments | Later | | Needs real matchmaking across servers. |

**Waiting players watch:** anyone queued for a duel can spectate the current one, with the announcer and a scoreboard.

**Computer bots** run on the server as a simple state machine, no pathfinding (the arena is open):
- **Seek:** pick a target (nearest, or the most damaged bot nearby). Spread out so three bots don't all chase one player.
- **Attack by weapon:** spinners and wedges drive straight in; flippers turn to face the target and fire when it's on the arm; hammers close in and swing when in range; crushers grab and then drive toward the nearest hazard.
- **Avoid:** stay out of a saw slot when its warning light is on, steer away from the pit edge.
- **Recover:** if flipped, self-right; if stuck on a wall for 1 s, reverse and turn.
- **Difficulty:** Easy, Normal, Hard set reaction delay, aim error and aggression *(start: 0.6 s / 0.35 s / 0.2 s reaction)*. Tutorial bots are Easy. Free-for-all bots match the average upgrade level of the players in the round.
- Computer bots always wear a "BOT" tag on their nameplate.

## 6. The bot: chassis and slots
Every bot is one **chassis** with fixed slots. No free snapping, so builds can't break.

| Slot | What it does | Count |
| --- | --- | --- |
| Chassis | Health, top speed, weight limit | 1 |
| Drive | Speed, turning, pushing power | 1 |
| Weapon | How you deal damage | 1 (a second weapon slot is a later idea) |
| Armor | Damage reduction, adds weight | 1 |
| Gadget | One active ability with a cooldown | 1 (optional) |

**Weight limit:** every part has a weight and every chassis has a limit. That's the whole balance trick: you can't have the biggest weapon, the best armor and treads at once.

**Version 1 parts** *(all numbers start)*:

| Part | Type | Price | Weight | Stats |
| --- | --- | --- | --- | --- |
| Scrapper | Chassis | 600 | limit 40 | 300 HP, speed ×1.15 |
| Brick | Chassis | free | limit 55 | 450 HP, speed ×1.0 |
| Tank | Chassis | 1,500 | limit 75 | 650 HP, speed ×0.85 |
| Wheels | Drive | free | 8 | fast, quick turns, push ×1.0 |
| Treads | Drive | 500 | 14 | slower, push ×1.5, hard to shove |
| Wedge | Weapon | free | 6 | see section 7 |
| Flipper | Weapon | 400 | 14 | |
| Spinner | Weapon | 450 | 18 | |
| Hammer | Weapon | 900 | 20 | |
| Crusher | Weapon | 1,200 | 24 | |
| Steel Plates | Armor | free | 15 | takes 20% less damage |
| Titanium Plates | Armor | 700 | 9 | takes 15% less damage |
| Spiked Plates | Armor | 900 | 18 | takes 15% less damage, 10 damage to anyone who rams you |
| Nitro | Gadget | 300 | 4 | 1.5 s speed burst, 8 s cooldown |
| Self-Righter | Gadget | 350 | 5 | flips you upright instantly, 6 s cooldown |
| Shield Burst | Gadget | 800 | 6 | 50% less damage for 2 s, 15 s cooldown |

**Upgrades:** every part has 3 levels, each about +10% to its main stat *(start costs: 250 / 600 / 1,400 Scrap)*. Weight never changes with upgrades.

**Saved builds:** 3 build slots free, so players keep a "spinner build" and a "pusher build" and swap in the garage.

## 7. Weapons and damage
Each weapon has a clear strength and a clear weakness:

| Weapon | Damage *(start)* | Strength | Weakness |
| --- | --- | --- | --- |
| **Wedge** | 0 | Pushes ×2, gets under other bots and lifts their wheels, deflects spinners from the front | Can't KO on its own; needs hazards |
| **Flipper** | 25, 3 s cooldown | Throws bots into the air and onto their backs, or into the pit | Low damage; must face the target |
| **Spinner** | up to 60 at full spin | Huge hits | Needs 2 s to spin up; after a big hit it slows down and takes 15% of the damage back as recoil; half damage into a wedge's front |
| **Hammer** | 70, 0.6 s wind-up, 2.5 s cooldown | ×1.5 damage on a flipped bot | Slow; easy to dodge |
| **Crusher** | 20 per second for up to 3 s, 5 s cooldown | Grabs and holds, so you can drag the target into a hazard | Heaviest weapon; you're slow while holding |

**Flipped bots:** a bot on its back drives at 25% speed and can't use its weapon. Hold Space (or the Self-Right button) for 3 s *(start)* to right itself, or use the Self-Righter gadget instantly.

**The 10-count:** a bot that can't move for 10 s (stuck, flipped, or pinned) is counted out by the announcer and KO'd. It's the classic TV moment and it stops endless stalemates.

**Damage show:** armor panels break off at 75%, 50% and 25% health and bounce away as debris. Smoke below 30%, sparks and fire below 15%.

**Kill credit:** whoever dealt the last damage within 5 s *(start)* gets the KO, including when a hazard or the pit finishes the bot.

## 8. Arenas and hazards
**Version 1 arenas:**
- **The Foundry** (free-for-all): about 140 × 140 studs *(start)*, square with cut corners, glass walls, crowd stands above, an invisible ceiling so no bot leaves.
- **The Cage** (duel): about 80 × 80 studs, same hazards, closer camera.

**Hazards** (every one is shown before it hits, because fair danger is the whole fun):
| Hazard | What it does | Warning |
| --- | --- | --- |
| Floor saws | Pop up from slots for 2 s every 8 s, 30 damage and a small toss | Red light in the slot 1 s before |
| The pit | Falling in is an instant KO. In the Foundry it's always open at one side; in the Cage it opens with 90 s left | Flashing yellow edge, announcer line when it opens |
| The Smasher | A giant hammer in one corner. A bot that sits in its zone for 1 s takes 80 damage | Zone lights up and a siren plays |
| Wall spikes | 10 damage on a fast hit into the wall | Visible spikes |

**Duel judges:** if both bots survive 3 minutes, the score is 60% damage dealt and 40% control (time spent pushing, pinning or holding the other bot). Shown as a quick 3-judge card on screen.

## 9. Rewards and economy
**Scrap** is the one currency. Losing never costs anything: no repair bills.

| Earned for *(start)* | Scrap |
| --- | --- |
| A KO | 60 |
| Damage dealt | 1 per 20 HP |
| Staying alive | 5 per 30 s alive |
| Free-for-all top 3 at the round's end | 100 / 60 / 30 |
| Finishing a round (anyone) | 25 |
| Duel win / loss | 200 / 60 |
| Daily challenges (3 a day, like "KO a bot with a hazard") | 100 to 250 each |

- **Pace target:** an average player buys something every 2 or 3 rounds, has a full custom build in about 1 hour and maxes everything in about 15 hours.
- **Leaderboard:** KOs this week, on a board in the garage.
- **Saved data:** Scrap, parts owned, upgrade levels, 3 builds, bot name and paint, stats. Use the LihFolk data module (session locks, autosave). Daily challenges use the LihFolk quests and daily modules.

## 10. Fair money
In a PvP game, anything that buys power makes the rest of the server quit. So:
- **Game passes (cosmetic or comfort):** paint jobs and decals, wheel and tread skins, spark colors, custom nameplates, walkout music and announcer lines, 3 extra build slots, private servers.
- **Your call:** a "2× Scrap" pass is common and only speeds up progress. It's fine if you want it; leave it out if you want zero pay-to-win complaints.
- **Never sold:** parts, upgrade levels, damage or Scrap packs at launch.
- **No paid random items in version 1.** That keeps you clear of Roblox's 2026 rules on paid random items (shown odds and their other limits). If you add crates later, check the rules at that time and show the odds before purchase.
- Use the LihFolk shop and receipt modules so every purchase is delivered exactly once.

## 11. Controls
The camera follows behind your bot. Players drive in one of two styles, set in Settings:
- **Classic** (default on PC and gamepad): W/S drive forward and back, A/D turn, like a real remote-control bot.
- **Stick** (default on phone): push the stick in any direction and the bot turns toward it and drives.

| Action | PC | Gamepad | Phone |
| --- | --- | --- | --- |
| Drive | WASD | Left stick | Left thumbstick |
| Look around | Mouse | Right stick | Drag on the right half of the screen |
| Weapon | Left click or F | Right trigger | Big Weapon button, bottom right |
| Gadget | Shift | Left trigger | Gadget button above Weapon |
| Self-right | Hold Space | Hold A | Self-Right button, shown only when flipped |
| Scoreboard | Tab | Select | Small button at the top |

- **Phone first:** at most 3 action buttons, each at least 64 px, clear of the thumb areas Roblox uses.
- **Animations:** none for players. Weapon moves (flipper arm, hammer swing, spinner spin, crusher jaws) are simple code-driven tweens on hinge parts.

## 12. Art, feel and sound
- **Look:** grimy industrial. Dark concrete, warm sodium lights, yellow-black hazard stripes, bright team-colored bots as the most saturated things on screen.
- **Bots:** chunky low-poly parts with clean bevels. Each part is one small mesh, under 2k triangles per bot.
- **Hit feel:** spark burst scaled by damage, 50 ms hit-stop on big hits, a short camera shake, a metal clang layered with a crowd reaction.
- **Flying parts:** armor panels detach as debris on big hits (section 7), bounce, then fade out after 4 s. Debris is pooled, never created fresh.
- **Sound:** motor whine that rises with speed, the spinner's hum rising as it spins up, hydraulic hiss on flips, the hammer's thud, the crowd swelling on close calls.
- **Announcer:** short lines for the round start, first KO, big hits, the pit opening, the 10-count and the winner. Record your own or generate the voice later. Keep 3 or 4 versions of each line so it doesn't repeat.
- **Walkouts (duel):** 3 s each: camera on the bot, its name in huge type, the announcer calls it out.

## 13. Networking, anti-cheat and phones
**How bots move (decide in step 1):** each bot is one unanchored chassis part with **arcade drive**: a LinearVelocity and an AngularVelocity constraint push it, and wheels and treads only spin visually. No real wheel physics: it's jittery on Roblox and hard to balance.
- **Your own bot is owned by your client** so driving feels instant. Computer bots are owned by the server.
- **The server decides every hit.** It checks weapon hitboxes with spatial queries about 20 times a second, never `.Touched`. It applies damage, knockback and flips, and tells everyone's game to play sparks and sounds.
- **Knockback:** the server tells the hit bot's owner to apply the push. If the bot doesn't move as expected, the server takes ownership for half a second and applies the push itself.
- **Test at 150 ms ping** (Studio's network lag setting) before moving on.

**Rules for every script:**
- The server reads a bot's stats from `Config` using the part IDs the player owns. The client never sends stats, damage or Scrap.
- Clients send only input: weapon pressed, gadget pressed, self-right held. The server enforces cooldowns, so spamming does nothing.
- The server checks speed against the build's top speed plus a margin, and checks that bots stay inside the arena. On a failed check it takes ownership back and resets the bot.
- Purchases and upgrades are checked on the server (enough Scrap, part exists, weight fits). Every RemoteEvent is checked and rate-limited.

**Phone budgets** *(start)*:
| Thing | Budget |
| --- | --- |
| Frame rate | 60 on a 3-year-old phone, never below 30 |
| Memory on a phone | under 1.2 GB |
| Bots in an arena | 8 at most, each under 2k triangles |
| Arena with stands | under 50k triangles |
| Debris pieces alive | under 40 |
| Particles alive | under 600 |
| Sounds at once | under 20 |

- Quality setting (Low, Medium, High) changes sparks, smoke, debris count and crowd detail.
- Test on one real old phone at every build step. Studio's phone emulator shows layout, not speed.

## 14. Version 1 and build order
**Version 1 includes:** the garage menu, 3 chassis and the part list above with upgrades, the Foundry free-for-all with computer bots, the Cage duel, 4 hazards, Scrap and saving, daily challenges, the tutorial fight, a leaderboard and cosmetic game passes. 2v2, 3v3, ranked play and tournaments come after.

**Working within a Pro plan:** do one step per Claude Code session and start a fresh session for each. Give it this plan and only the scripts that step touches. Keep every number in one `Config` module so tuning never needs a rewrite. Stop each step when its test passes.

| Step | Build | Done when |
| --- | --- | --- |
| 1 | Arcade drive: one box bot on a flat floor, follow camera, PC, gamepad and phone controls, both steering styles | Driving feels good on a real phone and at 150 ms ping |
| 2 | Chassis and slot system: build a bot from part IDs in `Config`, weight limit, stats | Every allowed build assembles and every over-weight build is refused |
| 3 | Server hits and damage with the Wedge, Flipper and Spinner against a dummy bot; health, sparks, KO | It's fun to wreck a dummy. **Don't go on until it is.** |
| 4 | Hammer, Crusher, the three gadgets, flipping, self-righting and the 10-count | Each weapon beats one other and loses to another |
| 5 | Computer bots (state machine, 3 difficulties) | A Normal bot gives a new player a fair fight |
| 6 | Free-for-all round: join, spawn, respawn, timer, scoring, Scrap payouts, scoreboard | 2 players and 4 computer bots play a full round with no errors |
| 7 | The Foundry and its hazards (saws, pit, Smasher, wall spikes), with warnings | Players use hazards on purpose |
| 8 | Garage menu, saving, buying, upgrades, build slots (LihFolk modules) | Progress survives a rejoin |
| 9 | Tutorial fight, first reward, guided first purchase, funnel events | A new player reaches their first real round in under 2 minutes with no help |
| 10 | The Cage duel: queue, computer fallback, walkouts, judges | A duel feels like a TV match |
| 11 | Polish: debris, smoke, announcer, sound pass, quality setting, game passes, leaderboard, daily challenges | A friend plays 30 minutes and wants to come back |

## 15. Later ideas (not version 1)
2v2 and 3v3 team modes, a ranked ladder with seasons, weekly tournaments with brackets, a second weapon slot on heavy chassis, more arenas with new hazards, a pit lane where you see other players' bots between rounds, bot-builder sharing ("copy this build").






















