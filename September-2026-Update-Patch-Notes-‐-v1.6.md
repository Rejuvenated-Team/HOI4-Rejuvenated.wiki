# Highlights
* Integrated the "The Agency" mod into Rejuvenated.
  * Check out the original mod for details, here: https://steamcommunity.com/workshop/filedetails/?id=2387530567
* Tech Tree, Buildings, & Unit (Partial) Overhaul.
  * It's finally here! Massive list of details at the bottom of the page.
* New Portraits:
  * William Friedman - Intelligence advisor for the USA.
  * Elizabeth Friedman - Intelligence advisor for the USA.
  * Vojtech Tuka - Advisor + General for Slovakia.
  * Jan Ursiny - Leader + Advisor for Slovakia.
  * Karol Smidke - Slovakian communist politician; Leader + Advisor
  * Chiang Kai Shek - Beautiful new portrait by Xixzru.
  * Rudolf Viest - Slovokian military officer & a chief leader of the uprising.
  * Genovevo Perez Damera - One of my first portraits I ever did, the original was pretty lacking. Pale, lacked blush, poorly lit. I've done a completely new one now that blows the old one out of the water!
  * Jozef Turanec - Slovakian general.
* Updated Portraits:
  * Liu Wenhui - Updated the original one I did. Shading, lighting, & various outlines have been substantially improved.
  * Mario Garcia Menocal - Added missing blush, updated lighting/shading, cleaned up the outfit, improved some outlines.
  * David Lloyd George - Proper skin tone, added blush, & improved the lighting a bit.
* New Ideology Icons:
  * Democracy - Generic for now for all democratic ideologies.
  * Communism (general/generic), Stalinism, Leninism - Credit to Frances the Doomer for the lovely icons!
  * Nazism (German & non-German), Falangism, & general Fascism - Also credit to Frances.
 

## General, Fixes, & Miscellaneous
* Updated for the latest game version (1.19.3).
  * Added some missing tech + related from TaoG.
* Reworked Genovevo Perez Damera - He now more accurately is an army drill chief. Brilliant strategist was swapped with Skilled Staffer. He was also given an extra level, with points reallocated into planning & logistics.
* Increased performance by optimizing random and every country checks.
* Map improvements for Brazil.
* Fixed the commie US path selection.
* Ported some missing vanilla content.
* Bookmarks Redone - New content countries are displayed prominently now, & selecting Gathering Storm is no longer buggy.
* Assembly Line Heavy Tanks - Updated the idea for it to take effect instantly. Also now affects Super Heavies.
* Changed a few country colors - Does it do anything? No. But it looks nice.
* Fixed support companies being usable as regimental support.
* Updated the overall "Neutrality" ideology:
  * Generate Wargoal Tension Limit has been dropped from 50% -> 25%.
  * Lend-Lease & Send Volunteers Tension Limit have both been dropped from 60% -> 30%.
* Added a missing part of Egypt's Western Desert Rail line.
* Added an event for Egypt & England for the completion of the Cairo-Matrouh rail extension.
* Added missing Libyan rail lines - They're minimal, but at least they're there now.


# Tech Tree, Buildings, & Unit (Partial) Overhaul
This was a massive undertaking, & it's still not completed. I've incorporated my current work that's been finished up, which provides a lot of valuable changes. I'll be continuing to do more work going forward. Gameplay feedback is greatly appreciated, & any values that need adjusting will be done so for the next update.

### Miscellaneous Changes
* Increased global base research slots from 2 -> 3.

## Tech Tree
Special Projects will be in a separate section.

### Industrial
* Completed the missing icons & added them in.
* Fixed missing localization.
* Added Steelworks technology!
  * When researched, this unlocks the Steelworks building. It provides +12 Steel in the state that it gets built in. Each subsequent upgrade adds another +3, maxing out at 21.

### Engineering & Electronics
* Added a proper icon for Advanced Fortification Engineering.
* Added research specialization for Fortification technologies.
* Added Modern Fire Control.
* Reduced IC of Advanced Fire Control from 225 -> 200.
* Added Naval research specialization to Fire Control tech.
* Added Ground research specialization to Radio tech.
* Identification Friend Or Foe (IFF):
  * Branches off of Radar
  * 3 Levels
  * Reduces Air Accident rate & adds slight Air Detection globally.
* Advanced Radio was moved from 1941 -> 1940.
  * Also added +1% to the reinforce rate granted.
* Added Semi-Modern & Modern Radio (as well as respective tank modules).
  * Radio Navigation 3 was added, coming off of Semi-Modern Radio.
  * Land Cruiser radio modules were also added, & all of them have had reduced IC.
* Added Air-Air & Air-Ground Radar III as a part of Radar tech.


### Air Tech
* Added Bunker Buster Bombs - These are substantially stronger, but can only be used for strat bombing, & come with heavy debuffs.
* Heavy Bombs pulled back to 1939.
  * Heavy Bomb Locks were slightly buffed for ground & naval attack, to give them an actual advantage over standard bomb locks.
* Moved Improved Air Launched Torpedoes back to 1939.
* Moved Advanced Air Launched Torpedoes back to 1942.
* Added Modern Air Launched Torpedoes to 1944.
* Added Naval research specialization to Air Launched Torpedo tech.
* Large Cannons has been renamed to Cannons II, & moved to 1942.
* Cannons II is now Cannons III, moved to 1944. It's also been buffed slightly.
* Cannons IV added for 1945.
* Added 75mm Cannon at 1943 - Branches off of Cannons II.
  * This is a unique module, allowing both ground & air missions. It does come with notable penalties to represent the unusual size & weight.
* Heavy Machine Guns moved back to 1938.
* Armor Plates have swapped range penalties for agility penalties, in an attempt to make them a bit more useful.
* Added Enhanced Armoring to 1942.
* Engine techs moved back slightly to match air frames better.
* New Aerial Rockets tech:
  * Starts in 1939.
  * Has 4 researchable levels.
  * Unlocks modules for Air-Air, Air-Ground, & Air-Sea.
  * Weaker than other weapon options, but compensates with no agility debuffs.
* Flying Boat has substantially lower penalties now, making it a bit more viable for use.
* Mothership techs moved back a year each.
* Dive Brakes have had IC & weight both lowered from 2 -> 1.
* Added a new tech, Improved Landing Gear - Simply adds +10% reliability. Only usable on small air frames for now; primarily designed for use by smaller nations with weaker industrial capabilities.
* Non-Strategic Materials has been buffed from -7.5% IC -> -10% IC.
* Floats have been buffed - Speed penalty removed, less agility penalty, & adds slight range.
* All Modern Airframes moved from 1945 -> 1943.
* All Advanced Airframes moved from 1944 -> 1941.
* All Improved Airframes moved from 1940 -> 1939.
* New Modern Airframes II added for each size - These require Axial Jet Engines for unlock.
* Initial Modern Airframes now only require Jet Engines to be unlocked.
* Large Airframe:
  * Reduced manpower from 80 -> 35.
  * Slight IC reduction.
  * Fuel Cost reduced from 0.80 -> 0.65.
* Medium Airframe:
  * Reduced manpower from 40 -> 20.
  * Slight IC reduction.
  * Reduced lend-lease cost from 10 -> 8.
* Small Airframes:
  * Slightly reduced IC of Carrier variants.
  * Reduced lend-lease cost from 8 -> 5.
  * Reduced manpower from 20 -> 11.
* Jet Engine:
  * Range Penalty reduced from 35% -> 25%.
  * Max Speed increased slightly from 0.6 -> 0.65.
  * Reduced IC by 1.
* Axial Jet Engine:
  * Removed Range Penalty - These were substantially better than their predecessors, & fixed a lot of the flaws, including range.
  * Max Speed increased from 0.7 -> 0.9.
  * Doubled the Thrust - More than you'll ever need, & it's still not as strong as it could get IRL.
  * Halved fuel usage - Again, this was a flaw that was fixed in real life by the Axial models.

### Naval Tech
* 1942 shells were moved to 1940.
* 1944 batteries were moved to 1942.
* Added Modern batteries to 1944.
* A few light tweaks to a few batteries, which I forgot to document. Added a 3rd level of Ship-Plane Catapult.
* Added a new tier of Damage Control tech: Foamite Anti-Fire Systems.
* Nuclear Engines:
  * Non-Nuclear engine ships can now be retrofitted for Nuclear.
  * Buffed Submarine nuclear engine by +50% range.
  * Added a Cruiser nuclear engine.
  * Added a Destroyer nuclear engine - Explicitly meant for fitting in with gameplay. It was technically plausible, just never actually done.

### Artillery Tech
* Added basic extensions of each line.
* Added relevant ship & tank module progression.
* Removed Rocket Rails from Rocket Artillery (replaced by Aerial Rockets).
* Tech buffs to SPGs have been increased from +5% -> +10%.
* Added Land research specialization to Rocket Artillery.

### Tank Tech
* Added a bunch of basic new modules extending from current modules (such as a new level of each of the current cannon types).
  * Improved Optics
  * Binocular Telescope
  * Improved Grousers
  * Enhanced Rotation Mechanism
  * Gun Ramming Mechanism
* Added Superheavy Howitzers (currently this replaces the Superheavy Howitzer special project).
* Small tweaks & buffs to a variety of guns.
* Heavy Howitzer:
  * Soft Attack increased from 55 -> 60.
  * Reliability debuff reduced from -30% -> -20%.
  * Breakthrough significantly buffed from -4 -> +3.
  * Speed reduction reduced from -50% -> -30%.
* Super Heavy Cannon:
  * Switched up resources required - Also halved tungsten requirement & added 2 Steel.
  * Slight overall buff. Forgot to document.
* Amphibious Drive no longer murders reliability.
* Buffed a variety of modules slightly:
  * Additional Machine Guns
  * Extra Ammunition Storage
  * Super Heavy Turret
  * Diesel Engine - Much better fuel usage, which was one of their draws.
  * Gas-Turbine Engine - Slightly better fuel usage.
  * Petrol-Electric Engine - Less reliability debuff, & less fuel use.
* Pulled all 1943 tanks to 1942.
* Heavy Tank Chassis:
  * Notable IC reduction.
  * General stat buffs.
  * 1940 Heavy pushed back to 1939.
* Super-Heavy Chassis: (Later plans to reintroduce this as a regular unit)
  * Substantial IC reduction.
  * Substantial base-stat buff.
  * Added Improved Super-Heavy Chassis.
* Light Tank Chassis:
  * Moved the 1941 model back to 1940.
  * Added a Modern chassis to 1943.
  * Buffs to speed & reduced IC.
* Replaced Modern Tanks with Modern Mediums - This is just modern tanks with a different ID. It's just been done so you don't need an entirely new unit & production line.


### Infantry Tech
* Added Land research Specialization to infantry technologies.
* Buffed support weapon technologies' effects for Cavalry, which now matches Infantry.

### Support Tech
* Added Land research specialization to Support Equipment.
* Slight breakthrough bonus for Signal Companies.
  * Also buffed Armored Signal Company research bonuses.
* Repaired Maintenance Company III (base-game error; gives incorrect buffs).
* Buffed Armored Maintenance Company slightly.
* Slight buff to Military Police bonuses.

## Special Projects

### Land Cruiser
* Can now have 10 factories assigned instead of just 5.
* Base armor value increased from 150 -> 200.
* Base defense increased from 12 -> 15.
* Breakthrough point cost reduced from 3 -> 2.
* Project moved back to 1941, when the actual project began.

### Jet Engines
* Breakthrough points require only 2 instead of 3, now.
* Prototype development time reduced.
* Days needed reduced.
* General requirements for research reduced heavily - There were already jet engine prototypes by late 1941, with service-used models by 1944.
* Axial Jet Engines have also had reduced requirements, including 1 less breakthrough point.

### Stronghold Network
* Reduced Breakthrough cost from 2 -> 1.
* Slightly reduced time required to complete the project.
* Reduced IC from 20,000 -> 10,000 - If Paradox ever fixes a base-game modifier application bug, this will be increased.
* Added +20% construction speed bonus to all fortifications in the state this gets built in.

## Units
* Mothership:
  * Air Attack buffed from 190 -> 200.
  * Air Defense buffed from 60 -> 65.
  * Range buffed from 3,600 -> 3,800.
  * Reliability increased from 80% -> 90%.
* Cavalry:
  * Suppression buffed from 2 -> 2.5.
  * Supply Consumption nerfed, increasing from 0.06 -> 0.07 (horses have needs, too).
  * Removed Hills attack debuff.
  * Added a +15% movement bonus for Plains.
* Camelry:
  * Speed increased from 4 -> 4.4 - This is to make it slightly better than infantry.
  * Reduced training time from 160 -> 120 - This puts it on par with standard Cavalry.
  * Removed Hills debuffs - Sand dunes are pretty large & steep, too.
* Signal Company:
  * Added a base +1% breakthrough bonus.
* Maintenance Company: 
  * Base reliability bonus increased from +5% -> +10%. (+2% -> +6% for the armored variant)
* Military Police:
  * Base suppression increased from 20% -> 25%.
  * Reduced training time from 180 -> 120.
* Helicopter Med-Evac:
  * Buffed Casualty Trickleback & Experience Loss by 5% each.
  * Nerfed training time, pushing it up from 120 -> 150 - Helicopters kinda take a bit of extra effort to train usage of, no?
* Armored Cars:
  * Max Organization increased from 20 -> 33 - This makes them viable on their own, & a lot more viable when added to varying divisions.
  * Decreased training time from 150 -> 120 - It's a car with a machine gun. That's not more complicated than a horse.
  * Decreased supply consumption from 0.10 -> 0.08.
  * Variant Creations:
    * Added an extra 0.01 point of speed for every armored car engine upgrade, & increased the cap to 8 levels.
    * Mechanized production cost lowers reliability by 1% less now.
    * Reliability upgrade added to Infantry Equipment, Motorized, Railway Guns, & Support Equipment.

## Buildings
* Multi-Charge Large Caliber Gun:
  * No longer uses shared building slots.
  * IC reduced from 20,000 -> 18,000.
  * Range increased from 600 -> 750.
* Reduced IC of the Naval Supply Hub from 12,500 -> 11,000.
* Reduced IC of the Supply Hub from 16,500 -> 12,000.
* Reduced the extra IC per level of Railways from 130 -> 100.
* Reduced the IC of Infrastructure from 6,000 -> 5,000.
* Naval Base:
  * Reduced IC from 5,000 -> 3,500 - Naval Bases aren't nearly as crucial outside of Naval Supply Hubs these days. Given they no longer extend naval range, a faster build time seemed reasonable.
  * Reduced the extra IC per level from 750 -> 150.
* Fixed Electrical Grids using shared slots & being mutually exclusive.