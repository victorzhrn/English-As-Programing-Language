# Progressive MVP Implementation Guide

> Purpose: Transform ideas into shippable products through progressive layers with consistent architecture. Each layer delivers value independently while maintaining a coherent technical foundation. Stack decisions are minimal and pragmatic.

---

## Part A: Vision (The Destination)

### 1. Product Identity
**Strategy:** Write this like a movie poster tagline - memorable and action-oriented.

* **One-liner:** [Active verb] + [specific user] + [concrete outcome]
* **The pain:** [Describe frustration in user's own words - max 2 sentences]
* **NOT doing (MVP):** [3-5 things to actively ignore]

**Example format:** "Generates writing prompts for blocked fiction writers to restart their creative flow"

---

### 2. Value Moment
**Strategy:** Define the exact moment users realize this solves their problem. Be specific enough that anyone could recognize it.

* **The "aha" happens when:** [User does X and sees Y]
* **User's reaction:** [What they think/feel/do immediately after]
* **Observable signal:** [What we can measure/detect]

**Example:** "Aha happens when user sees a prompt and immediately starts typing. Reaction: 'Oh, I can write about that!' Signal: Types 50+ words within 2 minutes"

---

### 3. User Journey (States, Not Screens)
**Strategy:** Describe emotional/functional states, not UI elements. Maximum 5 states.

```
Curious → Trying → Experiencing → Satisfied → Returning
```

* **Entry state:** [How user arrives - confused/hopeful/skeptical?]
* **Success path:** [Minimum steps to value - aim for 3]
* **Recovery path:** [One way to fix any error]

**Rule:** Must include zero-input path (value without typing anything)

---

### 4. Success Criteria
**Strategy:** Pick ONE metric that proves the idea works. Ignore vanity metrics.

* **North Star:** [Choose: Activation rate OR Time-to-value OR Repeat usage]
* **Target:** [Specific number with reasoning]
* **How to measure:** [Manual is fine - spreadsheet/console/observation]

**Example:** "60% of users write 50+ words within 3 minutes of seeing first prompt"

---

### 5. Behavioral Contracts
**Strategy:** Describe what happens, not how it's built. Write it like explaining to a friend.

**Core behavior:**
* When: [User provides X]
* Then: [System delivers Y]
* Quality: [What makes Y good]

**Example:** 
"When user describes their genre and mood, system provides 3-5 creative prompts. Each prompt is specific, actionable, and different from others."

---

### 6. Design Principles
**Strategy:** Rules that anyone could follow, regardless of tools. No pixel specs.

* **Interaction:** [How it should feel - snappy/calm/playful]
* **Language:** [How it should speak - friend/expert/assistant]
* **Visual:** [How it should look - minimal/rich/serious]

**Example:** "Feels like a patient writing coach. Uses encouraging language. Visually calm with lots of white space."

---

## Part B: Technical Foundation (The Blueprint)

### System Architecture
**Strategy:** Define boundaries that stay consistent across all layers. This is your north star for code organization.

**Folder Structure:**
```
/app        → User interface & state (framework-specific)
/domain     → Core logic & rules (framework-agnostic)
/adapters   → External connections (databases, APIs, services)
/shared     → Common utilities & types
```

**Separation Rules:**
- Domain never knows about app or adapters
- App orchestrates by calling domain operations
- Adapters are swappable (mock → real is a config change)
- Shared has no dependencies

**Progressive Application:**
| Layer | Uses | Implementation |
|-------|------|----------------|
| 0-1 | /app only | Pure UI with hardcoded data |
| 2 | /app + /domain | Real logic, mock adapters |
| 3 | + /adapters | Real external connections |
| 4 | Polish /app | UI improvements only |

---

### Tech Stack Decision Framework
**Strategy:** Choose the minimal stack that delivers value. Add complexity only when proven necessary.

**Stack Selection Matrix:**

| If Your Product... | Choose This Stack | Why |
|-------------------|-------------------|-----|
| **Needs to work everywhere** | HTML + Vanilla JS | No build step, instant deploy |
| **Has complex interactions** | React/Vue + Vite | Component reusability, hot reload |
| **Requires server logic** | Next.js or Remix | Full-stack in one place |
| **Is data-heavy** | SvelteKit + SQLite | Reactive data, simple DB |
| **Is a mobile app** | React Native or PWA | Cross-platform from web code |
| **Is an internal tool** | Retool or Streamlit | Ship in hours, not days |

**Language Defaults:**
- **Frontend:** TypeScript (catch errors early, better AI assistance)
- **Backend:** Node.js (same language throughout)
- **Alternative:** Python if ML/data processing is core

**Database Decision Tree:**
```
Need persistence? → No → Use in-memory state
                 ↓ Yes
Multiple users? → No → Use localStorage/SQLite
               ↓ Yes  
Complex queries? → No → Use PostgreSQL/MySQL
                ↓ Yes
Scale concerns? → No → Still use PostgreSQL
               ↓ Yes
Don't build an MVP that needs scale
```

**Hosting Quick Picks:**
| Complexity | Platform | Deploy Time |
|------------|----------|------------|
| Static site | Vercel/Netlify | 2 minutes |
| Full-stack app | Railway/Render | 5 minutes |
| Need cron/queues | Fly.io | 10 minutes |
| Internal only | Local/ngrok | 1 minute |

**What to AVOID for MVPs:**
- Microservices (monolith is fine)
- Kubernetes (unless you have DevOps)
- GraphQL (REST is simpler)
- Blockchain (unless it's core to value)
- Native mobile (PWA first)
- Custom auth (use Clerk/Auth0)

**Progressive Stack Enhancement:**
- Layer 0-1: Pure HTML/CSS/JS
- Layer 2: Add minimal framework if needed
- Layer 3: Add backend only if necessary
- Never add tech for future possibilities

---

### Core Operations (Ports)
**Strategy:** Define every operation as a contract. Implementation details come later.

**Operation Definitions:**
Write each operation as: Name (Verb+Noun) → Input → Output → Purpose

**Example Format:**
1. **Generate[Thing]**
   - Accepts: User context (preferences, history, constraints)
   - Returns: Collection of generated items
   - Purpose: Core value creation
   - Mock (L0-1): Returns 3 hardcoded examples
   - Real (L2+): Calls actual generation logic

2. **Validate[Input]**
   - Accepts: User-provided data
   - Returns: Success/failure with specific feedback
   - Purpose: Ensure quality before processing
   - Mock (L0-1): Always returns valid
   - Real (L2+): Applies business rules

3. **Store[Result]** (Only if persistence needed)
   - Accepts: Processed result to save
   - Returns: Confirmation with identifier
   - Purpose: Enable return visits
   - Mock (L0-2): Console log only
   - Real (L3+): Actual database

---

### Data Shapes & Entities
**Strategy:** Describe the "what" not the "how". Use examples instead of schemas.

**Core Entity Blueprint:**
For each entity, define:
- **Identity:** What makes one unique
- **Required:** What it must have to exist
- **Optional:** What it might have
- **Behavior:** What it can do

**Example Entity Description:**
```
WritingPrompt:
- Identity: Unique ID (generated)
- Required: Prompt text, category, created timestamp
- Optional: Difficulty level, word count target, genre tags
- Behavior: Can be favorited, shared, remixed
- Relationships: Belongs to a session, can have many responses
```

**Data Flow Description:**
```
User Input → Validation → Processing → Result → Optional Storage
                ↓                         ↓
            Error Path              Display to User
```

---

### Implementation Contracts
**Strategy:** Define what each layer hands off to the next. No implementation details.

**Mock → Real Transition Points:**
```
Layer 0-1 Mock Contracts:
- getAllItems() → always return same 3 items
- processInput() → return success regardless
- saveResult() → log to console

Layer 2+ Real Contracts:
- getAllItems() → fetch/generate based on input
- processInput() → apply actual business logic
- saveResult() → persist to chosen storage
```

**Quality Guarantees:**
- Every operation has timeout (3 seconds default)
- Every external call has fallback behavior
- Every response matches expected shape
- Every error has user-friendly message
- Empty states guide action with examples
- Loading states follow: <1s none, 1-3s spinner, 3s+ message

---

### Storage Architecture (If Needed)
**Strategy:** Only define if Layer 3 is planned. Keep minimal.

**Storage Decisions:**
- **Scope:** [User-specific / Global / Session-only]
- **Duration:** [Permanent / 30 days / Session]
- **Location:** [Browser / Server / Cloud]

**Entity Storage Map:**
| Entity | Store In | Why | Retention |
|--------|----------|-----|-----------|
| [User preferences] | Browser | Fast access | Until cleared |
| [Generated results] | Server | Sharing | 30 days |
| [Analytics] | None | Not needed for MVP | N/A |

**Migration Strategy:**
- Layer 0-2: Everything in memory
- Layer 3: Add minimal persistence
- Future: Migrate as needed

---

## Part C: Progressive Layers (The Journey)

### Layer 0: Static Demo (30 minutes)
**Strategy:** Prove the concept visually. Everything fake but looks real.

**Start with:** Nothing
**Build exactly:** Clickable mockup with hardcoded content
**Success when:** 
- [ ] Can click through entire happy path
- [ ] Shows the value moment (even with fake data)
- [ ] Takes <1 minute to experience

**Mock data to use:**
```
Always show same 3 results regardless of input:
1. [Specific example that shows best case]
2. [Specific example that shows variety]
3. [Specific example that shows edge case]
```

**Handoff to Layer 1:** HTML/components with placeholder data marked clearly

---

### Layer 1: Interactive Mock (1 hour)
**Strategy:** Make it respond to user input using simple logic. Still no real processing.

**Start with:** Layer 0's visual structure
**Build exactly:** Input handling and conditional display
**Success when:**
- [ ] User input changes what appears
- [ ] Different inputs show different mock responses
- [ ] Empty state guides user what to do (e.g., "Try searching for [example]")
- [ ] Error state offers retry ("Something went wrong. [Try this]. [Retry]")
- [ ] Loading states visible when appropriate (<1s: none, 1-3s: spinner, 3s+: message)

**Interaction rules:**
```
If input contains [keyword A] → Show mock set A
If input contains [keyword B] → Show mock set B  
If input empty → Show invitation to start with example
If input invalid → Show friendly error with specific suggestion
Default → Show mock set C
```

**Handoff to Layer 2:** Working UI ready for real logic integration

---

### Layer 2: Real Logic (2 hours)
**Strategy:** Implement actual problem-solving in /domain. Keep data in memory only.

**Start with:** Layer 1's interactive shell
**Build exactly:** Core algorithm/API/computation in domain layer
**Success when:**
- [ ] Real operations defined in Part B are working
- [ ] Produces unique results based on input
- [ ] Quality meets "good enough" bar
- [ ] Handles edge cases gracefully
- [ ] Performance acceptable (<3 seconds)

**Implementation focus:**
```
Create in /domain:
- Core operations (Generate, Validate, Process)
- Business rules and logic
- Pure functions, no side effects

Keep using mock adapters for:
- Storage (just console.log)
- External services (return fake data)
```

**Quality bar:**
```
Results must be:
- [Quality criterion 1 - e.g., "relevant to input"]
- [Quality criterion 2 - e.g., "different each time"]
- [Quality criterion 3 - e.g., "actionable"]
```

**Handoff to Layer 3:** Fully functional app that forgets everything on refresh

---

### Layer 3: Persistence (1 hour) - OPTIONAL
**Strategy:** Swap mock adapters for real ones. Many MVPs don't need this.

**Start with:** Layer 2's working logic
**Build exactly:** Real adapters to replace mocks
**Success when:**
- [ ] Mock adapters replaced with real implementations
- [ ] Data persists across sessions
- [ ] External services connected (if needed)
- [ ] Can share results with others (if applicable)

**Adapter implementation:**
```
Replace mock adapters with:
- Real storage adapter (database/localStorage)
- Real API adapters (external services)
- Keep fallbacks for when external systems fail

What to store (minimal):
- User's work/results
- Essential preferences
- Skip: Analytics, detailed logs
```

**Handoff to Layer 4:** Complete functionality ready for polish

---

### Layer 4: Polish (30 minutes)
**Strategy:** Make it presentable for real users. Fix embarrassing issues only.

**Start with:** Layer 3's complete functionality
**Build exactly:** Minimum viable polish
**Success when:**
- [ ] No broken states visible
- [ ] Loading states prevent confusion
- [ ] Errors are friendly and helpful
- [ ] Looks intentional, not broken

**Polish priorities:**
```
1. Fix: Broken layouts on mobile
2. Add: Loading indicators
3. Improve: Error messages
4. Smooth: Jarring transitions
5. Skip: Animations, fancy features
```

---

## Part D: Handoff Contracts

### Between Each Layer
**Strategy:** Define clear boundaries to prevent scope creep.

| From → To | Handoff Package | Success Signal |
|-----------|-----------------|----------------|
| Vision → Layer 0 | Part A + B of this document | "I understand what to build and how to structure it" |
| Layer 0 → 1 | HTML/Components + mock data structure | "I can see the flow" |
| Layer 1 → 2 | Working UI + defined ports from Part B | "I know where to implement domain logic" |
| Layer 2 → 3 | Functional app + adapter interfaces | "I know what adapters to build" |
| Layer 3 → 4 | Complete app with real adapters | "I know what to polish" |

---

## Quick Reference Card

### What This Document Contains:
- **Part A:** Vision & goals (what we're building)
- **Part B:** Technical foundation & stack (how we'll build it)
- **Part C:** Progressive build layers (step-by-step execution)
- **Part D:** Handoff contracts (boundaries between layers)
- **Quick Reference:** Success criteria & decision points

### What This Document Is:
- A progressive build plan with consistent architecture
- A series of shippable checkpoints
- A contract between vision and implementation
- A blueprint that prevents refactoring

### What This Document Is NOT:
- A complete specification
- A technical architecture
- A final design

### When to Stop:
- Layer 0: If nobody understands the value
- Layer 1: If interaction feels wrong
- Layer 2: If logic doesn't solve the problem
- Layer 3: If persistence isn't needed
- Layer 4: If it's good enough

### Success Looks Like:
- Architecture defined before coding (Part B)
- Something usable after 30 minutes (Layer 0)
- Something interactive after 90 minutes (Layer 1)  
- Something real after 4 hours (Layer 2)
- Something complete after 5 hours (Layer 3)
- Something shippable after 5.5 hours (Layer 4)

---

## Template Usage Notes

**For the Document Author:**
1. Fill sections top-to-bottom
2. Part B (Technical Foundation) is crucial - don't skip
3. Be specific - use real examples not placeholders
4. Cut ruthlessly - if unsure, leave it out
5. Write in plain English - no technical jargon

**For the Implementer:**
1. Read Part A once completely
2. Study Part B before starting any code
3. Build one layer at a time (Part C)
4. Stop and ship at any layer
5. Don't read ahead - avoid premature optimization

**Remember:** Perfect is the enemy of shipped. Each layer should be the minimum that delivers its specific value.
