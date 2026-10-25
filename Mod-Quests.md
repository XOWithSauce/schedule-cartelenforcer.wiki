# Hostile Quests

The Hostile quests scale in difficulty based on the total cartel influence across all regions. Higher total influence will result in enemies having more HP and being overall more lethal and harder to kill. XP Rewards are also scaled based on the total cartel influence to compensate for difficulty.

---
*
---

<img src="https://i.imgur.com/UDb9giZ.png">

### Unexpected Alliances

The End Game Quest can be started by speaking to Manny (the Warehouse Fixer). This Quest can be completed only once per session.

- **Quest Prerequirements:**
    1. Cartel must be Hostile
    2. Player must have Suburbia region unlocked
    3. Player must be atleast Bagman rank

- Upon paying the $5000 Bribe to Manny, you get a custom active quest:
    - First you must intercept cartel dead drops twice
    - OR you must stop a Cartel Gathering once
    - After completing the first step you must wait for Manny to send a text and mark the Cartel Brute location on your map.
    - Kill the Cartel Brute
        - If you run more than 70 units away from the Brute the Quest will fail
        - If the Brute runs more than 70 units away from its spawn position the Quest will fail
        - The Brute enters a Rage Stage when low on HP, starting to drink Cuke to regain health and having random sprint speed boosts

- **Quest Rewards:**
    - XP Based on Total Cartel Influence (850 - 1700 XP)
    - You get a Shotgun, Gold Watch, Gold Chain and shotgun shells from the Cartel Brute inventory
    - Customer relationships increase by 5% for all unlocked customers
    - Police Law Intensity is lowered by 25%
    - All unlocked regions have their Cartel Influence decreased by 25%
    - And lastly but most importantly: *Bragging Rights*

---
*
---

<img src="https://i.imgur.com/esO142K.png">

### Infiltrate Manor

The End Game Quest can be started by speaking to Ray between 18:15 and 19:00 when they are smoking a cigarette near the courthouse. This Quest can be completed only once per session.

- **Quest Prerequirements:**
    1. Cartel must be Hostile
    2. Player must have Suburbia region unlocked
    3. Player must be atleast Bagman rank

- Upon paying the $2500 Bribe to Ray, you get a custom active quest:
    - First you must investigate the forest near Manor
    - After investigating, return to Ray to obtain more information
    - Wait for Night to arrive before breaking into Manor
    - Break in through the back door of Manor
    - Kill Manor Goons and steal their loot
    - Investigate the Manor Upstairs rooms and find Thomas' safe
    - Leave the Manor before police arrive

- **Quest Rewards:**
    - XP Based on Total Cartel Influence (600 - 1200 XP)
    - Ray will give you -15% discount from all properties and businesses until the game is exited
    - All unlocked regions have their Cartel Influence decreased by 15%
    - Thomas' safe is filled in order to up to 5 items max from the loot table below

| Item | Drop Chance | Quantity | Notes |
| :--- | :--- | :--- | :--- |
| M1911 Magazine | **100%** | 1 | This item is a guaranteed drop. |
| M1911 Pistol | **33.4%** | 1 | |
| Cocaine | **10%** | 12-20 |  |
| Gold Bar | **70%** | 3-7 | This drop prevents cash from spawning. |
| Cash | **30%** | $1000 | Will spawn if a gold bar does not.  |
| Silver Watch | **60%** | 1 |  |
| Silver Chain | **60%** | 1 |  |
| Stolen Cartel Item | **80%** | 1 | Only spawns if the `cartelStolenItems` pool has items. |

---
*
---

<img src="https://i.imgur.com/sWndjjy.png">

### Four Wheels

The End Game Quest can be started by speaking to Cranky Frank between 16:00 and 18:00 when they are smoking a cigarette near the Northern Waterfront. This Quest can be completed only once per session.

- **Quest Prerequirements:**
    1. Cartel must be Hostile
    2. Player must have unlocked atleast 3 customers from the Docks region
    3. Player must be atleast Hustler rank

- Upon paying the $3500 Bribe to Cranky Frank, you get a custom active quest:
    - You must first ask Jeremy for additional information after 21:00 at their house. Bribing them costs $6000.
    - After talking to Jeremy you must stop the Cartel from transporting cocaine in the Northern Waterfront.
    - After killing all the enemies you must escape before police arrive.

- **Quest Rewards:**
    - XP Based on Total Cartel Influence (300 - 600 XP)
    - You get Cocaine Bricks from the SUV trunk (available after all cartel enemies are killed)
    - Cocaine Bricks amount scales with Total Cartel Influence
    - All unlocked regions have their Cartel Influence decreased by 10%

---
*
---

# Truced Quests
---
*
---

### Allied Intro

After player attends the meeting with Thomas and chooses Truce or loads into a save where Westville Cartel Dealer is not recruited and Cartel is Truced, the Allied Intro Quest will be automatically enabled.

> Completion XP: 200

- Find the Westville Cartel Dealer
- Persuade the Westville Cartel Dealer
- Hire the Westville Cartel Dealer

---
*
---

<img src="https://i.imgur.com/YMsDina.png">

### Allied Supplies

When the Cartel is Truced an Allied Supplies Quest will periodically appear! Grab the Cartel supplies before they disappear.

> Completion XP: 300

- Cooldown time can be changed from the `XO_WithSauce-CartelEnforcer/Allied/config.json` file at `SupplyQuestCooldownHours`
- Starts at 08:00 whenever the cooldown time has been waited
- The quest begins by Thomas Benzies sending you a message containing information about the supply location
- Find the supply location and grab the supplies to complete the quest
- Remember: Dont mess with the Allied Guard!!!

**Blue Barrels Loot**
| Item ID | Quantity | Chance per Barrel |
| :--- | :---: | :---: |
| `acid` | 1 | 14.28% |
| `phosphorus` | 1 | 14.28% |
| `gasoline` | 1 | 14.28% |
| `fertilizer` | 1 | 14.28% |
| `pgr` | 1 | 14.28% |
| `speedgrow` | 1 | 14.28% |
| `motoroil` | 1 | 14.28% |

**White Van Loot, by item slot rewarded**
| Pool | Pool Chance | Item ID | Quantity | Individual Item Chance |
| :--- | :---: | :--- | :---: | :---: |
| **Common** | **65%** | `fertilizer` | 4–7 | 13.00% |
| | | `longlifesoil` | 4–7 | 13.00% |
| | | `extralonglifesoil` | 4–7 | 13.00% |
| | | `airpot` | 4–7 | 13.00% |
| | | `moisturepreservingpot` | 4–7 | 13.00% |
| **Rare** | **30%** | `fullspectrumgrowlight` | 2–4 | 6.00% |
| | | `ledgrowlight` | 2–4 | 6.00% |
| | | `dryingrack` | 2–4 | 6.00% |
| | | `airpot` | 2–4 | 6.00% |
| | | `moisturepreservingpot` | 2–4 | 6.00% |
| **Legendary** | **5%** | `bigsprinkler` | 1 | 0.71% |
| | | `brickpress` | 1 | 0.71% |
| | | `mixingstationmk2` | 1 | 0.71% |
| | | `cauldron` | 1 | 0.71% |
| | | `laboven` | 1 | 0.71% |
| | | `chemistrystation` | 1 | 0.71% |
| | | `acunit` | 1 | 0.71% |


---
*
---

<img src="https://i.imgur.com/1hVU5ts.png">

### True Brothers

Help the cartel transport cocaine at the northern waterfront and fight off the police ambush! This Quest can be completed only once per session.

> Completion XP: 1500

- During daytime a Cartel Goon can spawn and invite you to partake in the quest
- Follow the Cartel Goon to Northern Waterfront and help transport their cocaine
- Fight off the police ambush with the help of your cartel friends

- **Quest Prerequirements:**
    1. Cartel must be Truced
    2. Player must have atleast 4 customers unlocked from Suburbia region

- **Rewards:**
  - **FIRST TIME COMPLETION::**
    - $30 000 in bank wire from Thomas
    - Unlock feature to launder cash through the Cartel (**New Text Message Option**)
  - **REPLAY QUEST:**
    - Increase relationship of all Hired Cartel Dealers by 2 (starts at 0 -> 5) (better relationship = they take lower cut from deals)

---
*
---

<img src="https://i.imgur.com/DHDqLaj.png">

### Cartel Logistics

Run the Hyland Point logistics for Cartel.

> Completion XP: 500

- On Saturdays and Mondays between 09:00 and 15:00, Hired Cartel Dealers have a ~30% chance of sending a message
- When the quest is accepted with the message response the quest activates:
  1. Go to the Manor and load boxes on a flatbed
  2. Drive the flatbed to Northern Waterfront and unload the boxes
  3. Drive the flatbed back to Manor and exit vehicle

- **Quest Prerequirements:**
    1. Cartel must be Truced
    2. Player must have hired atleast two cartel dealers

- **Rewards:**
  - Increase relationship of all Hired Cartel Dealers by 1 (starts at 0 -> 5) (better relationship = they take lower cut from deals)
  - Reduce Influence in the Last Unlocked Region by 500 (0-1000) (except for Uptown)

---
