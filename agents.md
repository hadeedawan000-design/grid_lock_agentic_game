# Grid Lock: Agentic Game Engine Architecture Specification

This document details the production-grade agentic design, communication schemas, and model interaction layers powering **Grid Lock**. The architectural framework integrates the frontend Flutter UI with the cloud-based **Google Gemini 2.5 Flash API** using a custom **Antigravity Service** courier layout.

---

## 1. High-Level System Architecture Overview

The Grid Lock agentic engine utilizes a client-side courier model, where the Flutter UI operates as a reactive state machine and offloads cognitive, adversarial, and procedural generation tasks to **Gemini 2.5 Flash** in real-time. 

```
┌──────────────────────────────────────────────────────────┐
│                    Flutter Frontend UI                   │
│  (ArcadeScreen, PuzzleScreen, MemoryScreen, Provider UI)  │
└───────────▲──────────────────────────────────┬───────────┘
            │                                  │ Game State
  Structured│JSON Response                     │ Payloads
            │                                  ▼
┌───────────┴──────────────────────────────────────────────┐
│                    AntigravityService                    │
│   (HTTP Transport, Prompt Courier, Fallback Algorithms)  │
└───────────▲──────────────────────────────────┬───────────┘
            │                                  │ Secure API
  Raw JSON  │Response                          │ POST Requests
            │                                  ▼
┌───────────┴───────────────────────────────────────────────────────────┐
│                    Google Gemini 2.5 Flash API                        │
│  - Endpoint: https://generativelanguage.googleapis.com/...            │
│  - Configuration: responseMimeType: "application/json", temp: 0.4     │
└───────────────────────────────────────────────────────────────────────┘
```

### The Antigravity Service Courier Layout
1. **State Courier Dispatch**: The application gathers current gameplay parameters (grid dimensions, player coordinate layers, obstacle masks, and session stats) and sends them to the `AntigravityService` as structured Dart arguments.
2. **Contextual Instruction Formatting**: The `AntigravityService` merges the state payload with highly optimized system instructions (system prompts specifying the grid constraints, game physics, and rules).
3. **Structured JSON Output Constraints**: Every API call specifies `"responseMimeType": "application/json"` in the `generationConfig`. This forces Gemini to output clean, programmatically parseable JSON matching our designated runtime contract.
4. **Algorithmic Resilience Fallbacks**: If network latency spikes, API quotas are reached, or internet connectivity is lost, the service catches the exception and immediately invokes a high-speed local mathematical fallback algorithm to calculate moves, generate sequences, or drop traps instantly.

---

## 2. Core Agentic Systems Reference

### 🕹️ Agent 1: The Arcade Mode Game Director

* **Behavioral Profile**: *Dynamic Hazard Deployment*
* **Design Philosophy**: The Game Director behaves like a classic Dungeon Master. It evaluates player strategies, tracks player position histories, and dynamically places traps to pressure the player without making the game physically impossible. It adjusts trap scaling and power-up spawn rates depending on the difficulty phase and gameplay personality settings.

#### AntigravityService Interface Signature
```dart
static Future<Map<String, dynamic>> sendGameState({
  required List<int> playerPos,
  required List<List<int>> cubePositions,
  required List<List<int>> corruptedTiles,
  required double survivalTime,
  required int phase,
  required String personality,
  required bool scannerActive,
});
```

#### Input Payload Schema
```json
{
  "playerPos": [2, 4],
  "cubePositions": [[1, 1], [5, 6]],
  "corruptedTiles": [[0, 2], [3, 4]],
  "survivalTime": 42.5,
  "phase": 3,
  "personality": "Aggressive",
  "scannerActive": false
}
```

#### Prompt Engineering & Constraints
The Agent is supplied with an $8 \times 8$ grid coordinate system ($0$ to $7$). It is strictly instructed never to place laser traps directly on existing collectible cubes or spawn a power-up on an illegal, active hazard tile.

#### Structured Output Contract
```json
{
  "tiles": [[3, 5], [2, 3]],
  "reasoning": "Targeting surrounding player escapes based on aggressive pursuit.",
  "spawnPowerUp": true,
  "powerUpTile": [0, 5]
}
```

#### Dynamic Resiliency Fallback
If the API fails, the `_fallbackArcade` routine activates, selecting 2 to 3 random grids adjacent to the player (while ignoring player coordinates, active traps, and cube positions) and using a local double-random distribution for power-up placement.

---

### 🧩 Agent 2: The Puzzle Mode Interceptor

* **Behavioral Profile**: *Adversarial Matrix Navigation*
* **Design Philosophy**: The Interceptor functions as an intelligent defender block on a tighter, high-stakes coordinate space. It continuously processes pathing heuristics to cut off routes between the player and target tiles, shifting from defensive blocking to direct pursuit depending on the current level difficulty.

#### AntigravityService Interface Signature
```dart
static Future<Map<String, dynamic>> getPuzzleMove({
  required List<int> playerPos,
  required List<int> agentPos,
  required List<List<int>> targets,
  required int level,
  required List<List<int>> obstacles,
});
```

#### Input Payload Schema
```json
{
  "playerPos": [1, 2],
  "agentPos": [3, 3],
  "targets": [[0, 0], [4, 4]],
  "level": 4,
  "obstacles": [[2, 2], [3, 1]]
}
```

#### Prompt Engineering & Constraints
The agent is situated inside a $5 \times 5$ grid ($0$ to $4$). It evaluates surrounding coordinate vectors to calculate optimal, legal movements (1 step orthogonally or diagonally per tick) while avoiding static obstacle matrices.

#### Structured Output Contract
```json
{
  "agentMove": [2, 3],
  "reasoning": "Positioning diagonally to block the shortest path to the bottom-right target."
}
```

#### Dynamic Resiliency Fallback
Upon a transport timeout, the system uses a localized Manhattan Distance Heuristic algorithm:
1. Calculates $\text{Distance} = |X_{\text{target}} - X_{\text{agent}}| + |Y_{\text{target}} - Y_{\text{agent}}|$ for all available targets.
2. Identifies the nearest target to defend.
3. Steps one cell towards that target, clamped securely between $0$ and $4$ on both axes.

---

### 🧠 Agent 3: The Memory Mode Pattern Creator

* **Behavioral Profile**: *Adaptive Cognitive Training Sequence Builder*
* **Design Philosophy**: Rather than throwing purely random sequences at the player, the Pattern Creator functions as an adaptive trainer. It monitors historical accuracy parameters. If a player is highly precise, it expands sequence length and increases rendering speeds to push cognitive limits; if accuracy drops, it softens the pace and designs clean visual shapes (like diagonals or squares) to guide recall.

#### AntigravityService Interface Signature
```dart
static Future<Map<String, dynamic>> getPattern({
  required List<List<int>> previousSequence,
  required int currentLength,
  required double playerAccuracy,
});
```

#### Input Payload Schema
```json
{
  "previousSequence": [[0, 0], [1, 2], [2, 4]],
  "currentLength": 4,
  "playerAccuracy": 0.85
}
```

#### Prompt Engineering & Constraints
Operating on a $5 \times 5$ matrix, the agent synthesizes unique, non-overlapping visual patterns. It must dynamically adjust its output `speed` scalar—a lower value signifies faster flash rendering intervals.

#### Structured Output Contract
```json
{
  "sequence": [[0, 1], [2, 2], [4, 3], [1, 0]],
  "speed": 0.65,
  "reasoning": "High precision detected. Accelerating flash interval and increasing pattern complexity."
}
```

#### Dynamic Resiliency Fallback
If the network is unavailable, the local engine falls back to a procedural pseudorandom sequence generator, compiling a set of non-repeating coordinates of the requested size (`currentLength`) with a baseline rendering speed of `0.8` seconds.

---

## 3. Production Safety, Error Boundaries & Speed Optimization

To ensure a seamless, high-framerate gameplay loop in a live production environment, the `AntigravityService` implements three critical safety patterns:

1. **Tight Connection Timeouts**: All outbound API requests are locked to a strict **4-second network timeout**. This prevents long HTTP hangs and ensures the UI thread quickly receives control back.
2. **Deterministic Data Cleaning**: A dedicated parser, `_cleanMarkdownJSON`, automatically strips any markdown code blocks (e.g., ` ```json `) wrapped around Gemini's response string before passing it to `jsonDecode`. This makes the service highly robust against LLM formatting anomalies.
3. **Graceful Fail-Soft Transitions**: The fallback algorithms are designed to return the exact same schema structure as the LLM. The game engine consumes local data streams without throwing runtime errors or disrupting the visual game rendering loop.
