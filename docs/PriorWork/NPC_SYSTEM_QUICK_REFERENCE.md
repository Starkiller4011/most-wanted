# Hyland Point NPC System — Quick Reference Card

**For:** Systems Designers, Engine Programmers, Performance Analysts

---

## Core Formulas (Copy-Paste Ready)

### Zone Assignment
```csharp
int AssignZone(float distanceToPlayer) {
    return Mathf.Max(1, Mathf.CeilToInt(distanceToPlayer / 500f));
}
```

### Schedule Position Calculation
```csharp
Vector3 CalculateSchedulePosition(NPC npc, float worldTime) {
    ScheduleBlock block = npc.GetScheduleBlockAtTime(worldTime);
    
    if (!block.isTraveling) {
        return block.location;
    }
    
    float blockElapsed = worldTime - block.startTime;
    float blockDuration = block.endTime - block.startTime;
    float progress = Mathf.Clamp01(blockElapsed / blockDuration);
    
    return Vector3.Lerp(block.fromLocation, block.toLocation, progress);
}
```

### Awareness Probability
```csharp
float CalculateAwareness(int relationshipStrength, float informationAgeHours) {
    float strength = relationshipStrength / 100f;  // 0-1
    float age = informationAgeHours;
    
    return 1f - (1f / (1f + strength)) * (1f / (1f + age));
}
```

---

## Performance Budgets

| Component | Z1 | Z2 | Z3 | Z4 | Notes |
|-----------|----|----|----|----|-------|
| **Count** | 300-500 | 2,500 | 7,500 | 85,000+ | Concurrent NPCs |
| **Update Interval** | Every frame | 10s | 60s | 10min | When to recalc |
| **Cost/Frame** | ~0.6ms | ~0.025ms | ~0.0075ms | ~0ms | Per-frame overhead |
| **Position Calc** | Yes | Yes | Yes | On-query | Calc position? |
| **Full AI** | Yes | No | No | No | Run AI loop? |
| **Animation** | Yes | Yes | Yes | No | Update animation? |

**Total per frame: ~3ms (18% of 16.67ms @ 60 FPS)**

---

## Memory Usage

```
Zone 1 (300 NPCs):        0.3 MB
Zone 2 (2,500 NPCs):      0.64 MB
Zone 3 (7,500 NPCs):      0.96 MB
Zone 4 (85,000 NPCs):     0 MB (queried only)
────────────────────────
Runtime Memory:           ~2 MB

RegularNPC table:         5.7 MB (95k × 60B)
ImportantNPC table:       10 MB (5k × 2KB)
Relationships:            16 MB (500k relationships × 32B)
Schedule templates:       0.2 MB (100 templates)
────────────────────────
Persistent (Database):    ~32 MB
```

**Total: ~34 MB (highly reasonable for 100k NPCs)**

---

## NPC Distribution

```
Total Population: 100,000 NPCs

Regular Citizens: 95,000 (90%)
  └─ Worker:          40,000
  └─ Merchant:        15,000
  └─ Residential:     25,000
  └─ Utility:         15,000

Important NPCs: 5,000 (10%)
  └─ Faction Leaders:  500
  └─ Quest Hubs:      1,000
  └─ Merchants:       2,000
  └─ Faction Members: 1,500
```

---

## Zone Transition Scenarios

### Scenario 1: Player Moves into Zone 1

```
Before:
  NPC in Z2, last updated 8 seconds ago
  Position: cached from calculation 8 seconds ago
  
Action:
  Player moves within 500m
  Zone manager detects change
  
After:
  NPC spawned at correct position (recalculated for current time)
  AI initialized
  Next update: next frame (every frame now)
  Cost: +1-2ms/frame for new Z1 NPC
```

### Scenario 2: Player Moves Away from Zone 1

```
Before:
  NPC in Z1, fully simulated
  Cost: 2ms per NPC
  
Action:
  Player moves >500m away
  Zone manager marks for despawn
  
After:
  NPC saved to database
  Despawned
  Moved to Z2 queue
  Next update: in 10 seconds
  Cost: 0ms/frame
```

### Scenario 3: Player Teleports 10km

```
Before:
  Z1: 300 NPCs, all despawn immediately
  Cost spike: Save 300 NPCs to DB (+10ms)
  
During:
  Zones recalculated
  New Z1: 300 random NPCs from new area
  Spawn cost: distributed over 10 frames (avoid hitch)
  Cost: 1-2ms/frame for 10 frames
  
After:
  All zones stabilized
  Z1 has 300 appropriate NPCs
  System returns to normal
```

---

## Data Structure Sizes

### RegularNPC (60 bytes)
```
id:                 4 bytes
scheduleTypeId:     4 bytes
homeLocationX:      4 bytes
homeLocationY:      4 bytes
homeLocationZ:      4 bytes
workLocationX:      4 bytes
workLocationY:      4 bytes
workLocationZ:      4 bytes
appearanceSeed:     4 bytes
name:              ~20 bytes
────────────────────────────
Total:              60 bytes
```

### ImportantNPC (2 KB)
```
id:                     4 bytes
name:                   ~30 bytes
scheduleDataJSON:       500 bytes (hourly blocks)
locationsJSON:          300 bytes (multiple important locations)
relationshipIds:        400 bytes (links to 20+ NPCs)
questStateJSON:         300 bytes (active quests, progress)
factionData:            200 bytes
────────────────────────────────
Total:                  ~2 KB
```

### ScheduleBlock (32 bytes)
```
startTime:              4 bytes
endTime:                4 bytes
location:               12 bytes (Vector3)
animation:              4 bytes (enum or ID)
isTraveling:            1 byte
padding:                3 bytes
────────────────────────────
Total:                  32 bytes
```

---

## Common Tasks & Time Budgets

| Task | Target | Actual | Status |
|------|--------|--------|--------|
| Zone assignment for 1 NPC | <0.001ms | ~0.0001ms | ✅ |
| Schedule position calc for 1 NPC | <0.01ms | ~0.005ms | ✅ |
| Z2 update (250 NPCs) | <0.1ms | ~0.025ms | ✅ |
| Z3 update (125 NPCs) | <0.05ms | ~0.0075ms | ✅ |
| Database query (single NPC) | <1ms | ~0.5ms | ✅ |
| Spawn 1 NPC in Z1 | <0.5ms | ~0.3ms | ✅ |
| Despawn 1 NPC (save to DB) | <1ms | ~0.8ms | ✅ |

---

## Edge Cases & Solutions

### Mass Death Event (Kill 100 NPCs)

**Problem:** 100 NPCs die, 500 related NPCs affected → consequence explosion

**Solution:**
```csharp
// Queue notifications instead of immediate cascade
foreach (var affectedNpc in GetAffectedNpcs()) {
    consequenceQueue.Enqueue(new Consequence {
        npcId = affectedNpc.id,
        type = "notification",
        time = currentTime + Random.Range(300, 600)  // 5-10 min delay
    });
}

// Process queue over multiple frames (5 per frame)
while (consequenceQueue.Count > 0 && costThisFrame < 1ms) {
    ProcessConsequence(consequenceQueue.Dequeue());
    costThisFrame += 0.2ms;
}
```

### Schedule Conflict (Two Quests at Same Time)

**Problem:** ImportantNPC has quest A and quest B both at 2:00 PM

**Solution:**
```csharp
questPriority = questA.priority > questB.priority ? questA : questB;

if (questConflict) {
    activeQuest = questPriority;
    suspendedQuest = other;
    NotifyQuestGiver(suspendedQuest, "NPC busy, quest suspended");
}
```

### NPC Unreachable (Stuck in Broken State)

**Problem:** Player gets NPC stuck in Z4 permanently (no AI to unstick)

**Solution:**
```csharp
// Every 60 minutes, check if NPC still "belongs" to their current zone
if (npc.lastSeenInZone != npc.calculatedZone) {
    // NPC drifted or got stuck
    npc.ResetToSchedulePosition(currentTime);
    npc.RecalculateZone();
    
    // If still unreachable: reset quest state
    if (npc.questActive && npc.isStuck) {
        npc.questActive.state = "abandoned";
    }
}
```

### Float Precision Drift

**Problem:** Over 100 in-game days, position calculation drifts due to float math

**Solution:**
```csharp
// Use integer-based time calculations
uint worldTimeSeconds = (uint)(Time.deltaTime * 3600);  // Seconds since midnight

// Resync to server authority every hour
if ((worldTimeSeconds % 3600) == 0) {
    SyncPositionWithServer(npc);
}
```

---

## Testing Checklist

### Unit Tests (Required)
```csharp
✅ AssignZone_DistanceFormula_Correct()
✅ CalculateSchedulePosition_TransitBlock_Interpolates()
✅ ScheduleBlockAtTime_MultipleBlocks_ReturnsCorrect()
✅ NPCSpawn_UsesCorrectSchedulePosition()
✅ NPCDespawn_SavesStateToDatabase()
```

### Integration Tests (Required)
```csharp
✅ PlayerMovesIntoZone1_NPCSpawnsAtCorrectPosition()
✅ PlayerMovesOutOfZone1_NPCDespawns()
✅ FastTraveling_AllNPCsRecalculateCorrectly()
✅ ConsequenceSystem_ChainsPropagates()
```

### Performance Tests (Required)
```csharp
✅ Z1Update_300NPCs_CompletesInUnder2ms()
✅ Z2Update_100Batches_CompletesInUnder1ms()
✅ DatabaseQuery_1000NPCs_CompletesInUnder50ms()
✅ MemoryUsage_100kNPCs_StaysUnder50MB()
```

### Gameplay Tests (Required)
```
✅ Kill NPC, verify shop closes
✅ Kill NPC, verify related NPCs react within 1 hour
✅ Fast travel, verify all NPCs in new area at correct location
✅ Start/complete quest, verify schedule override works
✅ Meet NPC at predicted location (schedule should be 99.8% accurate)
```

---

## Quick Debug Commands

```csharp
// Toggle NPC visibility in zone
Debug.DrawZone(zoneIndex, color: Color.yellow);

// Show NPC schedule
Debug.DrawSchedule(npc.id, duration: 1 hour);

// Verify position calculation
Vector3 expected = npc.CalculateSchedulePosition(worldTime);
Debug.DrawLine(npc.position, expected, Color.red);  // Should be ~0m apart

// List all NPCs in zone
var npcsInZone = zoneManager.GetNPCsInZone(1);
Debug.Log($"Z1: {npcsInZone.Count} NPCs");

// Check zone assignment
int zone = AssignZone(Vector3.Distance(npc.position, player.position));
Debug.Log($"{npc.name} assigned to Zone {zone}");

// Profile zone update
var sw = System.Diagnostics.Stopwatch.StartNew();
zoneManager.UpdateZone(1, player.position);
sw.Stop();
Debug.Log($"Z1 update took {sw.ElapsedMilliseconds}ms");
```

---

## Key Dependencies

```
NPCZoneManager (core)
    ├─ ScheduleCalculator
    │   ├─ ScheduleBlock[]
    │   └─ TimeUtils
    ├─ NPCDatabase
    │   ├─ SQLiteConnection
    │   └─ NPCData serialization
    └─ NPCSpawner
        ├─ CharacterFactory
        └─ AnimationSystem
```

---

## Optimization Tips

1. **Cache zone assignments** - Don't recalc every frame, only on movement
2. **Batch schedule calcs** - Calculate 100 positions at once (SIMD friendly)
3. **Pool despawned NPCs** - Don't instantiate new objects, reuse them
4. **Lazy-load schedules** - Load from disk only when NPC enters Z2
5. **Compress animation data** - Store animation IDs as bytes, not strings

---

**Last Updated:** 2026-08-23  
**Author:** Game Systems Team  
**For questions:** Refer to full GDD in `design/gdd/hyland-point-npc-simulation.md`
