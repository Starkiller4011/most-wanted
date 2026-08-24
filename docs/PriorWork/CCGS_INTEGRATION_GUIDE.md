# CCGS Integration Guide: Persistent NPC Simulation

This document explains how to integrate the Hyland Point NPC Simulation GDD into your Claude-Code-Game-Studios project.

## Project Structure Setup

After cloning Claude-Code-Game-Studios, set up your project like this:

```
your-game/
├── .claude/
│   ├── agents/                    # Already provided by CCGS
│   ├── skills/                    # Already provided by CCGS
│   ├── hooks/                     # Already provided by CCGS
│   └── rules/
│       ├── src-gameplay.md        # Already provided
│       └── design-gdd.md          # Add this rule
│
├── design/
│   ├── gdd/
│   │   └── hyland-point-npc-simulation.md  # ← Copy the GDD here
│   ├── architecture/              # Technical design docs
│   └── systems/                   # System-specific design
│
├── src/
│   ├── gameplay/
│   │   └── npc/
│   │       ├── NPCZoneManager.cs      # Manages zone-based updates
│   │       ├── ScheduleCalculator.cs  # Calculates positions
│   │       ├── NPCDatabase.cs         # Database interface
│   │       └── NPCData.cs             # Data structures
│   │
│   ├── core/                      # Engine core
│   └── ui/
│
├── docs/
│   └── architecture-decisions/
│       └── adr-npc-simulation.md  # Architecture Decision Record
│
└── tests/
    └── npc-simulation/
        ├── ScheduleCalculatorTests.cs
        ├── ZoneManagerTests.cs
        └── DatabaseTests.cs
```

## Copying the GDD

1. **Place the file in the correct location:**
   ```bash
   cp HYLAND_POINT_NPC_SIMULATION_GDD.md your-game/design/gdd/hyland-point-npc-simulation.md
   ```

2. **File naming convention:** CCGS expects `design/gdd/*.md` files to follow the format:
   ```
   design/gdd/{game-title}-{system-name}.md
   ```

## CCGS Skills to Use

Once the GDD is in place, use these CCGS slash commands to coordinate the team:

### Design Phase
```
/design-review hyland-point-npc-simulation
```
- Reviews the GDD for completeness, consistency, and edge cases
- Checks that all 8 required sections are present
- Validates formulas and success criteria

### Architecture Phase
```
/architecture-decision npc-zone-system
/architecture-decision npc-schedule-calculation
/architecture-decision npc-database-layer
```
- Documents technical decisions for zone-based LOD
- Records why SQLite vs. in-memory storage
- Establishes database schema

### Story Creation
```
/create-epics
```
When prompted, include:
- **Epic 1:** NPCZoneManager Core System (4-6 weeks)
- **Epic 2:** Schedule Calculation Engine (2-3 weeks)
- **Epic 3:** Database Layer & Persistence (2 weeks)
- **Epic 4:** NPC Spawning & Despawning (1-2 weeks)
- **Epic 5:** Quest Override Integration (1-2 weeks)
- **Epic 6:** Performance Optimization & Scaling (2-3 weeks)

### Development Workflow
```
/dev-story "Implement NPCZoneManager for Zone 1 & Zone 2"
/dev-story "Create ScheduleCalculator with position interpolation"
/dev-story "Build NPC database schema and migration"
```

### Testing & QA
```
/qa-plan npc-simulation
/test-setup npc-simulation
```
Should include:
- Zone transition tests (verify NPC spawn at correct position)
- Schedule calculation tests (verify formula accuracy)
- Performance profiling (verify <3ms Z1 budget)
- Emergent gameplay tests (player kills NPC, verify consequences)

### Code Review
```
/code-review src/gameplay/npc/
```
Ensures:
- No hardcoded values (use schedule data)
- Thread-safety for zone updates
- Performance budgets respected

## CCGS Path-Scoped Rules

The GDD enforces these coding standards automatically via `.claude/rules/`:

### Design Rules (`design/gdd/hyland-point-npc-simulation.md`)
✅ Must have 8 sections (High Concept, Mechanics, Interactions, Architecture, Memory, Content, Metrics, Risks)
✅ Must include formulas (Zone assignment, schedule calculation, awareness propagation)
✅ Must document edge cases (mass death, schedule conflicts, quest overrides)
✅ Must include success criteria (performance targets, gameplay metrics)

### Code Rules (`src/gameplay/npc/**`)
✅ No magic numbers—all values from schedule data
✅ Formulas must match GDD exactly
✅ Zone calculation must use `distance / 500m` formula
✅ Must respect <3ms per-frame budget for Z1
✅ All schedule data immutable after NPC spawn

### Database Rules (`design/gdd/` + `src/core/`)
✅ RegularNPC table < 60 bytes per record
✅ ImportantNPC table < 2KB per record
✅ Relationships use IDs, not object references
✅ Queries must complete in <10ms

## Connecting to Slash Commands

When you run `/help` in Claude Code, the system reads from `docs/workflow-catalog.yaml`. To make the NPC system discoverable:

Add this to your workflow catalog (ask the system to `/create-epics` and it will guide you):

```yaml
phase_3_architecture:
  - skill: "architecture-decision"
    for: "NPCZoneManager temporal LOD system"
    outcome: "Zone-based update architecture document"
    
  - skill: "architecture-decision"
    for: "NPC Schedule Calculation engine"
    outcome: "Mathematical formulas and interpolation logic"

phase_4_development:
  - skill: "dev-story"
    for: "Zone manager update loop"
    estimate: "5 story points"
    depends_on: ["npc-gdd-review", "architecture-decision"]
    
  - skill: "dev-story"
    for: "Schedule position calculation"
    estimate: "3 story points"
    depends_on: ["zone-manager"]
```

## Customization Points

### 1. Population Size
The GDD assumes 100k NPCs (95k regular + 5k important). Adjust:
- Section 2.1 (Regular/Important split)
- Section 5.1 (Memory calculations)
- Section 6.2 (Appearance generation algorithm)

```yaml
# Reduce to 50k NPCs for smaller scope:
Regular Citizens: 47,500
Important NPCs: 2,500

# This reduces memory from 2MB → 1MB runtime
# And database from 32MB → 16MB persistent
```

### 2. Schedule Granularity
The GDD uses 7 blocks for regular NPCs, 168 (hourly) for important ones. Adjust:
- Section 2.4 (SimpleSchedule blocks)
- Section 2.5 (ImportantSchedule blocks)

```yaml
# For faster iteration, start with 3 blocks:
- "Sleep" (8 hours)
- "Work/Activity" (8 hours)
- "Leisure" (8 hours)

# Expand to 7 blocks once system is proven
```

### 3. Zone Distances
The GDD uses 500m, 2km, 5km zones. Adjust to your game's scale:
- Section 2.2 (Zone distances)
- Section 4.1 (UpdateZone intervals)

```yaml
# For dense urban game:
Z1: 0-300m (streaming distance)
Z2: 300m-1km (10s updates)
Z3: 1km-3km (60s updates)
Z4: 3km+ (10min updates)

# For sparse wilderness:
Z1: 0-1km
Z2: 1km-5km (10s updates)
Z3: 5km-15km (60s updates)
Z4: 15km+ (10min updates)
```

### 4. Quest Integration
The GDD includes quest override system. Adjust:
- Section 3.2 (Quest Schedule Changes)
- Section 4.3 (Database schema for quest tracking)

```yaml
# Link to your quest system:
- questSystemPath: "src/narrative/quest-system/"
- npcModificationInterface: "INPCQuestModifier"
- scheduleOverrideDuration: "until questComplete()"
```

## Testing Against GDD

Create tests that verify the GDD's success criteria:

### Test 1: Schedule Consistency (Section 7.2)
```csharp
[Test]
public void NPCAtExpectedLocation_99_8Percent_Success() {
    // For 1000 NPCs checked at random times
    // Verify 998+ are at location predicted by CalculateSchedulePosition()
    
    var correctCount = 0;
    for (int i = 0; i < 1000; i++) {
        var npc = GetRandomNPC();
        var expectedPos = npc.CalculateSchedulePosition(worldTime);
        var actualPos = npc.position;
        
        if (Vector3.Distance(expectedPos, actualPos) < 1.0f) {
            correctCount++;
        }
    }
    
    Assert.GreaterOrEqual(correctCount, 998);
}
```

### Test 2: Zone Performance (Section 5.2)
```csharp
[Performance]
public void ZoneManager_UpdateZ1_UnderBudget() {
    // Zone 1 with 300 NPCs must update in <2ms
    var stopwatch = System.Diagnostics.Stopwatch.StartNew();
    
    zoneManager.UpdateZone(zoneIndex: 1, playerPos: testPos);
    
    stopwatch.Stop();
    Assert.Less(stopwatch.ElapsedMilliseconds, 2);
}
```

### Test 3: Schedule Calculation Accuracy (Section 6.1)
```csharp
[Test]
public void SchedulePosition_TravelingBlock_InterpolatesCorrectly() {
    // NPC traveling from (0,0,0) to (10,0,0) over 30 minutes
    // At 15 minutes (50% complete), should be at (5,0,0)
    
    var fromLoc = new Vector3(0, 0, 0);
    var toLoc = new Vector3(10, 0, 0);
    var currentBlock = new ScheduleBlock {
        location = toLoc,
        startTime = 0,
        endTime = 1800,  // 30 minutes
        isTraveling = true
    };
    
    var position = npc.CalculateSchedulePosition(worldTime: 900);  // 50% through
    Assert.AreEqual(new Vector3(5, 0, 0), position, 0.1f);
}
```

## Recommended Implementation Order

1. **Week 1-2: Core System**
   - [ ] Implement NPCData structures
   - [ ] Build NPCZoneManager basic loop
   - [ ] Test zone assignment formula

2. **Week 2-3: Schedule Engine**
   - [ ] Implement CalculateSchedulePosition()
   - [ ] Create schedule block interpolation
   - [ ] Test with simple 3-block schedule

3. **Week 3-4: Database Layer**
   - [ ] Set up SQLite schema
   - [ ] Implement RegularNPC/ImportantNPC tables
   - [ ] Test persistence

4. **Week 4-5: Integration**
   - [ ] Wire zone manager to game loop
   - [ ] Implement NPC spawning/despawning
   - [ ] Connect to player movement

5. **Week 5-6: Scale & Optimize**
   - [ ] Expand to full 100k NPCs
   - [ ] Profile and optimize bottlenecks
   - [ ] Implement consequence system

6. **Week 6-7: Polish**
   - [ ] Add quest override system
   - [ ] Implement awareness propagation
   - [ ] Final QA pass

## Using with `/team-` Commands

For coordinated multi-specialist work:

```
/team-npc-system
```

Will coordinate:
- **Systems Designer:** Database schema and relationship design
- **Engine Programmer:** Zone manager and memory optimization
- **Gameplay Programmer:** NPC spawning and animation integration
- **Performance Analyst:** Profiling and optimization
- **QA Tester:** Scenario testing and edge case discovery

## Documentation Artifacts to Create

Create these alongside implementation:

1. **Architecture Decision Record (ADR)**
   ```
   design/architecture/adr-001-temporal-lod-for-npc-simulation.md
   ```
   Why zone-based updates instead of continuous simulation?

2. **Technical Specification**
   ```
   design/systems/npc-zone-manager-spec.md
   ```
   Deep dive into NPCZoneManager class design

3. **Performance Profile**
   ```
   docs/performance/npc-simulation-profiling.md
   ```
   Actual measured vs. budgeted costs

4. **Database Migration Guide**
   ```
   docs/database/npc-migration-guide.md
   ```
   How to upgrade NPC population from 10k → 50k → 100k

## Final Checklist

Before declaring the system "Production Ready":

- [ ] GDD signed off by creative director, technical director, producer
- [ ] All 8 GDD sections reviewed and approved
- [ ] Zone assignment formula verified correct
- [ ] Schedule calculation tested with >100 hand-crafted schedules
- [ ] Database persistence tested (save/load multiple times)
- [ ] Performance budget verified (<3ms Z1, <2MB memory)
- [ ] 100k NPC population tested (not just 10k)
- [ ] Consequence propagation system working
- [ ] Quest override system integrated
- [ ] QA has passed all test scenarios from GDD Section 7
- [ ] Documentation complete and reviewed

---

**Ready to start?** Run `/start` in Claude Code and select "Clear design, existing work" when prompted. The system will guide you through the workflow.

For questions about CCGS conventions, see the main README.md in the template repository.
