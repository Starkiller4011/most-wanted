---
title: "Hyland Point: Persistent NPC Simulation System"
version: "1.0"
date: "2026-08-23"
authors:
  - Game Designer
  - Systems Designer
stage: "Design"
status: "Ready for Implementation"
engine: "Unreal Engine 5"
genre: "Open-World Crime Simulation"
scope: "Core System (100k+ NPCs with daily schedules)"
---

# Hyland Point: Persistent NPC Simulation System

## 1. High Concept

**One sentence pitch:** A living, breathing city of 100,000+ NPCs where every citizen follows a personalized daily schedule, creating dynamic, consistent, and player-reactive social systems in a persistent open world.

**Vision:** Players experience a city that feels genuinely alive—not through constant activity, but through *consistency*. The bartender is always working the bar during business hours. The shop owner closes for lunch at noon every day. Citizens have routines, and breaking those routines through player action creates emergent consequences that ripple through the city's social fabric.

**Core principle:** Schedules are the foundation of personality. Every NPC is defined by what they do, when they do it, and where they do it. This creates a system that is both technically efficient and narratively powerful.

---

## 2. Mechanics & Systems

### 2.1 Core NPC Architecture

**Definition:** Every NPC in Hyland Point operates under one of two schedule paradigms:

**Tier 1: Regular Citizens (90% of population)**
- Population: ~95,000 NPCs
- Schedule complexity: 7 time blocks per day (morning, work, lunch, afternoon, commute home, evening, sleep)
- Data footprint: ~60 bytes per NPC in memory
- AI cost: Minimal when off-screen

**Tier 2: Important NPCs (10% of population)**
- Population: ~5,000 NPCs (quest-critical, merchants, faction leaders)
- Schedule complexity: Hourly blocks (168 blocks per week)
- Data footprint: ~2KB per NPC in memory
- AI cost: High when on-screen, moderate when off-screen
- Feature: Quest override system (can temporarily break schedule for player-driven events)

### 2.2 Zone-Based Temporal LOD System

The city is divided into concentric zones around the player. Each zone updates schedules at different frequencies:

**Formula: Update Frequency = Base Interval × Zone Level**

| Zone | Distance | NPC Count | Update Interval | Total Cost/Frame | Simulation Type |
|------|----------|-----------|-----------------|------------------|-----------------|
| Z1   | 0-500m   | 300-500   | Every frame     | ~0.6-1ms         | Full AI         |
| Z2   | 500m-2km | 2,000-3,000 | Every 10s    | ~0.025ms         | Schedule calc   |
| Z3   | 2km-5km  | 5,000-10,000 | Every 60s   | ~0.0075ms        | Schedule calc   |
| Z4   | 5km+     | 85,000+   | Every 10min    | ~0ms             | On-query only   |

**Formula for zone assignment:**
```
zone = max(1, ceil(distance_to_player / 500))
where zone is clamped to [1, 4]
```

### 2.3 Schedule State Machine

Every NPC has a current schedule state determined by in-game time:

**State Definition:**
```
ScheduleState {
  currentBlockIndex: int        // Which time block they're in today
  location: Vector3             // Where they should be
  animation: string             // What they're doing (idle, work, eat, etc)
  isTraveling: bool            // Are they between locations?
  travelProgress: float [0-1]   // How far through transit (0 = start, 1 = arrived)
}
```

**Formula: Determine Current Schedule Block**
```
currentBlockIndex = floor((worldTime % 86400) / blockDuration)
where:
  worldTime = total seconds since midnight
  blockDuration = seconds per schedule block
  86400 = seconds in a day
```

**Formula: Calculate NPC Position During Transit**
```
npcPosition = lerp(
  previousLocation,
  targetLocation,
  travelProgress
)

where travelProgress = min(
  1.0,
  (worldTime - blockStartTime) / (blockEndTime - blockStartTime)
)
```

### 2.4 Regular NPC Schedule Template

**Simple daily schedule (repeats daily, 7 blocks):**

```yaml
SimpleSchedule:
  blocks:
    - name: "Sleep"
      time: "11:00 PM - 7:00 AM"
      location: "home"
      animation: "sleep"
      duration: 480  # 8 hours
      
    - name: "Wake & Breakfast"
      time: "7:00 AM - 8:00 AM"
      location: "home"
      animation: "breakfast"
      duration: 60
      
    - name: "Commute to Work"
      time: "8:00 AM - 8:30 AM"
      location: null  # Traveling
      animation: "walk"
      duration: 30
      isTraveling: true
      
    - name: "Work"
      time: "8:30 AM - 12:00 PM"
      location: "workLocation"
      animation: "work"
      duration: 210
      
    - name: "Lunch Break"
      time: "12:00 PM - 1:00 PM"
      location: "restaurantLocation"
      animation: "eat"
      duration: 60
      
    - name: "Afternoon Work"
      time: "1:00 PM - 5:00 PM"
      location: "workLocation"
      animation: "work"
      duration: 240
      
    - name: "Commute Home"
      time: "5:00 PM - 5:30 PM"
      location: null  # Traveling
      animation: "walk"
      duration: 30
      isTraveling: true
      
    - name: "Evening"
      time: "5:30 PM - 11:00 PM"
      location: "home"
      animation: "leisure"
      duration: 330
```

**Weekly Variation Formula:**
```
dayOfWeek = (dayNumber % 7)

if dayOfWeek >= 5:  # Friday/Saturday
  insertBlock(
    time: "9:00 PM",
    location: "bar",
    animation: "drink",
    duration: 120,
    probability: 0.75  # 75% go to bar on weekends
  )
else if dayOfWeek == 4:  # Thursday
  insertBlock(
    time: "9:00 PM",
    location: "bar",
    animation: "drink",
    duration: 120,
    probability: 0.4  # 40% mid-week hangout
  )
```

### 2.5 Important NPC Schedule with Quest Integration

**Complex hourly schedule (5000 NPCs):**

```yaml
ImportantSchedule:
  baseSchedule:  # Standard weekly routine (168 blocks)
    Monday:
      blocks:
        - time: "7:00-7:30 AM"
          location: "home"
          animation: "breakfast"
        - time: "7:30-8:00 AM"
          location: null  # Traveling
          isTraveling: true
        - time: "8:00 AM-5:00 PM"
          location: "workplace"
          animation: "work"
        # ... 164 more blocks for the week
        
  questOverrides:  # Can break base schedule
    - questId: "shop_merchant_quest_1"
      overrideStartTime: "2:00 PM Wednesday"
      overrideLocation: "secretMeetingSpot"
      overrideAnimation: "talking"
      duration: 120
      restoreScheduleAfter: true  # Return to schedule after quest
      
    - questId: "assassination_contract"
      affectedNPC: "target_merchant"
      consequence: "removes NPC from schedule permanently"
      triggerEvent: "questFailed"
      
  relationshipLinks:
    - relatedNPCId: "business_partner_5"
      meetupTime: "1:00 PM Tuesday"
      meetupLocation: "office_cafe"
      meetupAnimation: "lunch_meeting"
```

### 2.6 NPC Data Structure

**In-Memory Representation (Minimal Data):**

```csharp
// Regular NPC - 60 bytes
struct NPCData {
    int id;                           // 4 bytes
    int scheduleTemplateId;           // 4 bytes (reference)
    Vector3 homeLocation;             // 12 bytes
    Vector3 workLocation;             // 12 bytes
    int appearanceSeed;               // 4 bytes (procedural gen)
    string name;                      // ~20 bytes
}

// Important NPC - 2KB
class ImportantNPC {
    int id;
    string name;
    ComplexSchedule[] schedules;      // Multiple for different states
    Vector3[] importantLocations;     // Home, shop, meeting spots
    int[] relationshipIds;            // Links to other important NPCs
    List<QuestOverride> activeQuests;
    
    public Vector3 CalculateSchedulePosition(float worldTime) { }
    public void ApplyQuestOverride(QuestOverride quest) { }
    public void RevertToSchedule(float worldTime) { }
}
```

**Database Representation (Persistent):**

```yaml
RegularNPCs:
  - id: 1001
    name: "Worker_001"
    scheduleType: "worker"  # Template ID
    homeLocation: [1250, 450, 0]
    workLocation: [2100, 620, 0]
    appearance_seed: 42837
    
ImportantNPCs:
  - id: 5001
    name: "Marcus the Bartender"
    scheduleType: "merchant"  # Uses hourly blocks
    locations:
      home: [800, 200, 0]
      workplace: [1000, 300, 0]
      backup_location: [950, 280, 0]
    relationships: [5002, 5003, 5004]  # Business partners, friends
```

---

## 3. Player Interaction & Consequences

### 3.1 Player-Driven Schedule Changes

**Formula: Consequence Propagation**

When player kills/incapacitates an NPC:

```
affectedNPCCount = baseCount × (relationshipTier ^ 2) × proximityFactor

where:
  baseCount = NPCs directly affected (coworkers, family)
  relationshipTier = [1 = colleague, 2 = friend, 3 = family] (higher = more affected)
  proximityFactor = sqrt(1 / distanceToDeadNPC) (capped at 1.0)
```

**Example:**
- Kill bartender (Marcus) → Bar staff changes to backup schedule
- Zone 1-2 NPCs immediately detect absence (next update)
- Zone 3-4 NPCs detect on next zone update
- Business closes for 2 in-game days
- Replacement bartender hired day 3
- Customer NPCs visit different bars during closure

### 3.2 Quest Integration

**Formula: Schedule Override Activation**

```
questModifiesSchedule = questType == "assassination" 
                        || questType == "secret_meeting"
                        || questType == "heist_planning"

if questModifiesSchedule:
  originalSchedule = currentNPC.schedule
  currentNPC.schedule = questSchedule
  questCompleteCallback = restoreSchedule(originalSchedule)
```

**Edge Case: What if quest NPC dies during quest?**
```
if npcKilled && questActive:
  questState = "failed"
  affectedNPCs = [quest_giver, other_quest_objectives]
  
  foreach affectedNPC:
    scheduleChange = "return_to_base_schedule"
    moodPenalty = "angry" or "mourning"
    quest_giver.dialogueOverride = "quest_failed_dialogue"
```

### 3.3 Relationship Dynamics

**Formula: NPC Awareness Propagation**

```
awarenessProbability = 1.0 - (1 / (1 + relationshipStrength))
                       × (1 / (1 + informationAge))

where:
  relationshipStrength = [0-100] (0 = strangers, 100 = family)
  informationAge = hours since event occurred
```

**Example:**
- Kill worker at 2:00 PM
- Their friend hears at 3:00 PM (60% chance through conversation)
- Their manager hears at next morning (90% chance through absence)
- Rumor spreads through bar visitors that night (cascading chain)
- By day 2, 40% of relevant NPCs know about death

---

## 4. Technical Architecture

### 4.1 Zone Manager (Core Loop)

```csharp
class NPCZoneManager {
    List<NPCZone> zones = new List<NPCZone> {
        new NPCZone(id: 1, maxDistance: 500m, updateInterval: 0.016f),    // Per frame
        new NPCZone(id: 2, maxDistance: 2000m, updateInterval: 10f),      // Every 10s
        new NPCZone(id: 3, maxDistance: 5000m, updateInterval: 60f),      // Every 60s
        new NPCZone(id: 4, maxDistance: infinite, updateInterval: 600f)   // Every 10m
    };
    
    float[] zoneLastUpdateTime = new float[4];
    
    void Update(float deltaTime) {
        Vector3 playerPos = player.position;
        
        for (int z = 0; z < zones.Length; z++) {
            zoneLastUpdateTime[z] += deltaTime;
            
            if (zoneLastUpdateTime[z] >= zones[z].updateInterval) {
                UpdateZone(z, playerPos);
                zoneLastUpdateTime[z] = 0;
            }
        }
    }
    
    void UpdateZone(int zoneIndex, Vector3 playerPos) {
        List<NPC> npcsInZone = GetNPCsInZone(zoneIndex, playerPos);
        float worldTime = GetWorldTime();
        
        foreach (NPC npc in npcsInZone) {
            // ALL zones calculate position based on time
            Vector3 scheduledPos = npc.CalculateSchedulePosition(worldTime);
            
            if (zoneIndex == 1) {
                // Zone 1: Full AI simulation
                npc.UpdateFullAI(scheduledPos);
                npc.UpdateAnimations();
                npc.HandlePlayerInteraction();
            } else {
                // Zones 2-4: Just update position and animation
                npc.SetPosition(scheduledPos);
                npc.SetAnimationState(npc.GetCurrentScheduleState());
            }
        }
    }
}
```

### 4.2 Schedule Position Calculation

```csharp
Vector3 CalculateSchedulePosition(NPC npc, float worldTime) {
    // World time = seconds since midnight
    // Daily reset at 00:00:00
    
    ScheduleBlock currentBlock = npc.GetScheduleBlockAtTime(worldTime);
    
    if (currentBlock == null) {
        return npc.homeLocation;  // Safety fallback
    }
    
    // Static location (at work, home, bar, etc)
    if (!currentBlock.isTraveling) {
        return currentBlock.location;
    }
    
    // In transit between locations
    Vector3 fromLocation = npc.GetPreviousBlockLocation();
    Vector3 toLocation = currentBlock.location;
    
    float blockElapsedTime = worldTime - currentBlock.startTime;
    float blockDuration = currentBlock.endTime - currentBlock.startTime;
    float travelProgress = Mathf.Clamp01(blockElapsedTime / blockDuration);
    
    return Vector3.Lerp(fromLocation, toLocation, travelProgress);
}
```

### 4.3 Zone Transition Handling

```csharp
void OnNPCEnterZone1(NPC npc) {
    // NPC entering streaming distance (Zone 2 → Zone 1)
    
    Vector3 correctPosition = npc.CalculateSchedulePosition(Time.time);
    npc.Spawn(correctPosition);
    
    // Initialize full AI from correct position/state
    npc.InitializeAI();
    
    // If in transit, play walking animation
    if (npc.IsInTransit(Time.time)) {
        npc.PlayWalkAnimation();
        npc.SetDestination(npc.GetCurrentScheduleBlock().location);
    }
}

void OnNPCExitZone1(NPC npc) {
    // NPC leaving streaming distance (Zone 1 → Zone 2)
    
    // Store final state to database for persistence
    npc.SaveStateToDatabase();
    
    // Despawn character
    npc.Despawn();
    
    // Switch to Zone 2 (schedule-only) updates
    zoneManager.MoveNPCToZone(npc, 2);
}
```

### 4.4 Database Schema

```sql
-- Regular NPCs (95,000)
CREATE TABLE RegularNPCs (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    scheduleTypeId INT,
    homeLocationX FLOAT,
    homeLocationY FLOAT,
    homeLocationZ FLOAT,
    workLocationX FLOAT,
    workLocationY FLOAT,
    workLocationZ FLOAT,
    appearanceSeed INT,
    lastUpdated TIMESTAMP,
    FOREIGN KEY (scheduleTypeId) REFERENCES ScheduleTemplates(id)
);

-- Important NPCs (5,000)
CREATE TABLE ImportantNPCs (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    scheduleDataJSON TEXT,  -- Full complex schedule as JSON
    locationsJSON TEXT,     -- Multiple important locations
    factionId INT,
    FOREIGN KEY (factionId) REFERENCES Factions(id)
);

-- Schedule Templates (shared across 95k regular NPCs)
CREATE TABLE ScheduleTemplates (
    id INT PRIMARY KEY,
    templateName VARCHAR(100),
    blocksJSON TEXT  -- 7 daily blocks as JSON
);

-- NPC Relationships (for emergent consequences)
CREATE TABLE NPCRelationships (
    npcIdA INT,
    npcIdB INT,
    relationshipType ENUM('colleague', 'friend', 'family', 'enemy'),
    relationshipStrength INT [0-100],
    PRIMARY KEY (npcIdA, npcIdB)
);

-- Event Log (for consequence tracking)
CREATE TABLE Events (
    eventId INT PRIMARY KEY,
    npcId INT,
    eventType ENUM('death', 'hired', 'fired', 'quest_start', 'quest_end'),
    timestamp TIMESTAMP,
    affectedNPCs TEXT  -- JSON array of NPC IDs that should know
);
```

---

## 5. Memory & Performance Budgets

### 5.1 Memory Usage

**NPCs in Memory:**
```
Z1 (300 NPCs):    300 × 1KB (full AI state) = 0.3 MB
Z2 (2,500 NPCs):  2,500 × 256B (schedule data) = 0.64 MB
Z3 (7,500 NPCs):  7,500 × 128B (position + state) = 0.96 MB
Z4 (85,000 NPCs): 0 MB (database queries only)

Databases:
  RegularNPC table:     95,000 × 60B = 5.7 MB
  ImportantNPC table:   5,000 × 2KB = 10 MB
  Relationships table:  ~500K relationships × 32B = 16 MB
  Schedule templates:   100 templates × 2KB = 0.2 MB

Total persistent: ~32 MB
Total runtime (Z1-Z3): ~2 MB
```

### 5.2 CPU Budget

**Per-Frame Costs (60 FPS = 16.67ms per frame):**

```
Z1 NPCs:    300 × 2ms = 0.6ms (full AI, pathfinding, animation)
Z2 Updates: 2,500 ÷ 10 frames = 250 per frame = 0.025ms
Z3 Updates: 7,500 ÷ 60 frames = 125 per frame = 0.0075ms
Z4 Queries: Negligible (only on player movement)

Zone transition checks: 10,000 distance checks = 0.5ms
Physics simulation:     300 Z1 NPCs = 1-2ms

Total NPC system: ~3ms per frame (18% of 16.67ms budget)
```

### 5.3 Edge Cases & Performance

**Edge Case 1: Player Rapidly Teleports**
```
Problem: If player teleports 10km instantly, suddenly 85,000 NPCs need updates
Solution: Stagger zone recalculation over 10 frames instead of 1
  Distribute recalc = 8,500 NPCs per frame
  Each NPC calc = 0.0001ms
  Total = 0.85ms (acceptable)
```

**Edge Case 2: Mass Death Event (Massive Combat)**
```
Problem: Kill 100 NPCs instantly → 500 related NPCs affected
Solution:
  Immediate: Despawn bodies, play death animations
  Delayed: Queue notification system over 10 frames
  Per-frame cost: 50 notifications = 5ms
  Consequence spread: Use event queue, not immediate cascade
```

**Edge Case 3: NPC Schedule Conflict**
```
Problem: Important NPC has two quests at same time
Solution: Quest priority system
  questPriority = mainlineQuest > sideQuest > schedule
  If conflict detected:
    - Cancel lower priority quest
    - NPC follows higher priority
    - Quest giver notified of cancellation
    - Lower quest goes into "suspended" state
```

---

## 6. Content & Data

### 6.1 Schedule Type Examples

**Worker (Most Common - 40,000 NPCs)**
```yaml
name: "Standard Worker"
workHours: "8:30 AM - 5:00 PM"
lunchTime: "12:00 PM - 1:00 PM"
commute: 30 min each direction
weekendActivity: "relax at home, visit bar 40%"
variants: ["construction_worker", "office_worker", "warehouse_worker"]
```

**Merchant (5,000 NPCs)**
```yaml
name: "Shop Owner"
businessHours: "9:00 AM - 6:00 PM"
closedDays: "Sunday"
lunchTime: "1:00 PM - 2:00 PM (leave shop staff)"
backupLocation: "storage room"
weekendActivity: "count money at shop 80%, home 20%"
specialBehaviors:
  - if_inventory_low: "visit supplier 2:00 PM"
  - if_popular: "hire additional staff"
```

**Faction Member (3,000 NPCs)**
```yaml
name: "Gang Member"
headquarters: "gang_base"
patrolRoute: [location1, location2, location3]
scheduledMeetings: "gang meetings Wednesday 8:00 PM"
illegalActivity: "night deliveries 50% chance"
reaction_to_player_theft: "retaliate if caught"
```

**Important Quest NPC (1,000 NPCs)**
```yaml
name: "Marcus - Bartender (Quest Hub)"
baseSchedule: "bar 9:00 AM - 2:00 AM daily"
offerQuests:
  - quest1: "available only 10:00 PM - midnight"
  - quest2: "available only if player has money"
relationshipNPCs: [other_bartenders, suppliers, police_informant]
questOverrides:
  - if_player_completes_quest: "change dialogue and schedule"
```

### 6.2 Procedural Generation

**NPC Name Generation (from seed):**
```
seed = id % 100000
firstNameIndex = seed % firstNames.length
lastNameIndex = (seed / firstNames.length) % lastNames.length
name = firstNames[firstNameIndex] + " " + lastNames[lastNameIndex]

Result: Consistent, reproducible names from ID alone
```

**NPC Appearance (from seed):**
```
seed = appearanceSeed
skinTone = seed % skinTones.length
hairStyle = (seed / skinTones.length) % hairStyles.length
clothing = (seed / (skinTones × hairStyles)) % outfits.length

Result: 95,000 unique-looking NPCs from ~20 appearance components
```

---

## 7. Metrics & Success Criteria

### 7.1 Performance Metrics

| Metric | Target | Acceptable | Fail |
|--------|--------|-----------|------|
| Z1 Frame Time | <1ms | <2ms | >3ms |
| Z2 Update Time | <0.1ms per cycle | <0.2ms | >0.5ms |
| Z3 Update Time | <0.05ms per cycle | <0.1ms | >0.2ms |
| Memory (runtime) | <2MB | <3MB | >5MB |
| Database Queries | <5ms | <10ms | >20ms |
| Zone Transitions/sec | 10-50 | 50-100 | >200 |

### 7.2 Gameplay Metrics

| Metric | Target | Success Indicator |
|--------|--------|-------------------|
| Schedule Consistency | 99.8% | NPCs at expected location 99.8% of time when checked |
| Consequence Propagation | 80% | 80% of relevant NPCs aware of major events within 2 hours |
| Player Interactivity | 95% | 95% of Z1 NPCs respond to player within 1 frame |
| Emergent Events | 5 per hour | Unplanned consequences from player action |
| NPC Diversity (Appearance) | 95% | <5% chance of duplicate-looking NPCs in view |
| Relationship Impact | 100% | Killing one NPC creates measurable consequence chains |

### 7.3 Content Metrics

| Metric | Target |
|--------|--------|
| Unique Important NPCs | 5,000 |
| Schedule Templates | 50-100 (templated for regulars) |
| Locations in City | 500-1,000 |
| Relationship Chains | 10,000+ (procedurally connected) |
| Unique Location Pairs (work/home) | 15,000+ combinations |

---

## 8. Risk Assessment & Mitigation

### 8.1 Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| **Z1 AI exceeds 2ms budget** | Medium | High | Pre-calculate pathfinding over multiple frames; use simplified nav mesh in crowded areas |
| **Database queries lag on startup** | Low | Medium | Lazy-load zones; pre-cache frequently visited areas |
| **NPC spawning causes hitches** | Medium | Medium | Spawn NPCs over multiple frames; use object pooling |
| **Memory leak in zone tracking** | Low | High | Audit zone transitions; use weak references for NPC pointers |
| **Schedule calculation diverges (float precision)** | Low | Low | Use integer-based time calculations; sync to server every hour |

### 8.2 Design Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| **Schedules feel repetitive after 10 hours** | High | Medium | Add random variance (±5 min); add rare special events (1% per day) |
| **Players can't find NPCs they need** | High | High | Implement "last seen" location tracking; rumor system ("Have you seen X?") |
| **Consequence system too punishing** | Medium | Medium | Allow reputation recovery; add forgiveness timers (memories fade) |
| **Quest NPCs stuck in broken state** | Medium | High | Implement schedule reset if NPC unreachable for 1 hour; manual reset option |

### 8.3 Scope Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| **100k NPCs too ambitious** | Low | High | Phase: Start with 10k, scale to 50k, then 100k |
| **Content creation can't keep pace** | High | Medium | Use procedural name/appearance generation; create 10 schedule templates, not 100 |
| **Important NPC relationship complexity spirals** | Medium | High | Cap relationship chains to 5 hops; use template relationships |

---

## Appendix A: Example Timeline

**Day 1, 7:00 AM - Marcus's Schedule (Bartender)**

**Status: Waking up at home**
```
Current Block: Sleep → Wake
Location: Home (800, 200, 0)
Animation: "waking_up"
Time until next block: 30 min
Nearby Z1 NPCs: 0 (player is across town)
Zone: Z4 (dormant)
```

**Day 1, 8:30 AM - Commute to Work**

**Status: Walking to bar**
```
Current Block: Commute
Location: interpolated between home and bar
Progress: 50% (15 minutes into 30-min commute)
Current Position: (900, 250, 0)  ← Halfway between home (800,200) and bar (1000,300)
Animation: "walk_brisk"
If Player Nearby (Z1): Marcus continues walk, says "Gotta get to work!"
Zone: Z2 (10-second updates)
```

**Day 1, 9:00 AM - Arrived at Bar**

**Status: Opening bar, talking to employees**
```
Current Block: Work - Opening
Location: Bar (1000, 300, 0)
Animation: "talking"
Employee NPCs Near: 2 (arrived same time)
If Player Enters Bar: 
  - Marcus notices player
  - Offers greeting: "Welcome! What'll you have?"
  - Can sell items, offer quests, etc.
Animation switches to: "bartending"
Zone: Z1 (full AI, per-frame updates)
```

**Day 1, 12:00 PM - Lunch Break (Leave Manager in Charge)**

**Status: Leaving bar for lunch**
```
Current Block: Lunch Break - Traveling
Location: interpolated toward restaurant
Previous Location: Bar (1000, 300, 0)
Target Location: Restaurant (950, 400, 0)
Animation: "walk"
Other NPC Changes: Manager_NPC assumes bartender role
Bar still "open" (manager takes over animation)
Zone: Z1 (if player follows) or Z2 (if player stays)
```

**Day 1, 1:00 PM - Back to Work**

**Status: Back at bar**
```
Current Block: Work - Afternoon
Location: Bar (1000, 300, 0)
Animation: "bartending"
Customer Count: 5-10 NPCs at bar (procedurally generated)
If Player Talks: Marcus asks "Learn anything useful while I was gone?" (context-aware)
Zone: Z1 (continuing)
```

**Day 1, 6:00 PM - Closing Bar**

**Status: Last call**
```
Current Block: Work - Closing
Location: Bar (1000, 300, 0)
Animation: "cleaning"
Final Customers: 2-3 lingering NPCs
If Player Drunk: Marcus may refuse to serve or escort out
Zone: Z1 or Z2 depending on player location
```

**Day 1, 10:00 PM - At Home (Could Meet Here for Quest)**

**Status: Evening at home**
```
Current Block: Evening/Leisure
Location: Home (800, 200, 0)
Animation: "reading" or "cooking"
If Quest Active: Marcus might leave home for secret meeting location (quest override)
If No Quest: Marcus stays home, may be visited by other NPCs (friends, suppliers)
Zone: Z3 or Z4 (player far away)
```

---

## Appendix B: Formulas Reference

**Zone Assignment:**
```
zone = max(1, ceil(distance_to_player / 500))
```

**Schedule Block Determination:**
```
currentBlockIndex = floor((worldTime % 86400) / blockDuration)
```

**NPC Position (Transit):**
```
npcPosition = lerp(previousLoc, targetLoc, travelProgress)
where travelProgress = min(1.0, (worldTime - blockStart) / (blockEnd - blockStart))
```

**Awareness Propagation:**
```
awarenessProbability = 1.0 - (1 / (1 + relationshipStrength)) × (1 / (1 + informationAge))
```

**Consequence Spread:**
```
affectedNPCCount = baseCount × (relationshipTier ^ 2) × sqrt(1 / distance)
```

**Weekly Schedule Variation:**
```
if dayOfWeek >= 5: weekendBehavior()
else if dayOfWeek == 4: midWeekBehavior()
else: weekdayBehavior()
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-08-23 | Game Designer | Initial GDD - Complete system design |
| — | — | — | Ready for Technical Design Review |

---

## Sign-Off

- [ ] Game Designer: Approved
- [ ] Technical Director: Approved
- [ ] Producer: Approved
- [ ] QA Lead: Approved

**Next Steps:**
1. Technical Design Review (1 week)
2. Prototype Zone Manager & Schedule Calculation (2 weeks)
3. Implement 5,000 NPC test population (1 week)
4. Performance optimization & profiling (1 week)
5. Full 100k NPC implementation & scaling (3 weeks)
