# JSON Schemas + Balanced Resource Starts 🎮🧩

Below are minimal, implementation-ready JSON Schemas for:
- state_tick (server-to-bot)
- submit_orders (bot-to-server)

Then, suggested balanced starting resource distributions per player count (2–6 players), including safe vs contested nodes and yields.

---

## 1) JSON Schema: state_tick 🛰️

```json
{
  "$id": "https://example.com/schemas/state_tick.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "state_tick",
  "type": "object",
  "additionalProperties": false,
  "required": ["tick_id", "you", "visible_hexes", "events"],
  "properties": {
    "tick_id": { "type": "integer", "minimum": 0 },
    "you": {
      "type": "object",
      "additionalProperties": false,
      "required": ["player_id", "resources", "facilities", "units"],
      "properties": {
        "player_id": { "type": "string", "minLength": 1 },
        "resources": {
          "type": "object",
          "additionalProperties": false,
          "required": ["M", "F", "I"],
          "properties": {
            "M": { "type": "integer", "minimum": 0 },
            "F": { "type": "integer", "minimum": 0 },
            "I": { "type": "integer", "minimum": 0 }
          }
        },
        "facilities": {
          "type": "array",
          "items": { "$ref": "#/$defs/Facility" }
        },
        "units": {
          "type": "array",
          "items": { "$ref": "#/$defs/Unit" }
        }
      }
    },
    "visible_hexes": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["q", "r", "terrain"],
        "properties": {
          "q": { "type": "integer" },
          "r": { "type": "integer" },
          "terrain": {
            "type": "string",
            "enum": ["Plains", "Hills", "Forest", "City", "Impassable"]
          },
          "owner_id": { "type": "string" },
          "enemy_unit_counts": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
              "total": { "type": "integer", "minimum": 0 },
              "by_type": {
                "type": "object",
                "additionalProperties": { "type": "integer", "minimum": 0 },
                "propertyNames": { "pattern": "^(LightInfantry|Scout|Armored|Mechanized|SpecialForces|Chief)$" }
              }
            }
          }
        }
      }
    },
    "events": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true,
        "required": ["type", "at"],
        "properties": {
          "type": {
            "type": "string",
            "enum": ["Combat", "Capture", "UnitBuilt", "ChiefEliminated", "OrderRejected"]
          },
          "at": {
            "type": "object",
            "additionalProperties": false,
            "required": ["q", "r"],
            "properties": {
              "q": { "type": "integer" },
              "r": { "type": "integer" }
            }
          },
          "details": { "type": "object" }
        }
      }
    }
  },
  "$defs": {
    "Unit": {
      "type": "object",
      "additionalProperties": false,
      "required": ["unit_id", "type", "q", "r", "hp", "mp", "vision"],
      "properties": {
        "unit_id": { "type": "string", "minLength": 1 },
        "type": {
          "type": "string",
          "enum": ["LightInfantry", "Scout", "Armored", "Mechanized", "SpecialForces", "Chief"]
        },
        "q": { "type": "integer" },
        "r": { "type": "integer" },
        "hp": { "type": "integer", "minimum": 0 },
        "mp": { "type": "integer", "minimum": 0 },
        "vision": { "type": "integer", "minimum": 0 }
      }
    },
    "Facility": {
      "type": "object",
      "additionalProperties": false,
      "required": ["facility_id", "q", "r", "slots", "production_queue"],
      "properties": {
        "facility_id": { "type": "string", "minLength": 1 },
        "q": { "type": "integer" },
        "r": { "type": "integer" },
        "slots": { "type": "integer", "minimum": 1 },
        "production_queue": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["unit_type", "ticks_remaining"],
            "properties": {
              "unit_type": {
                "type": "string",
                "enum": ["LightInfantry", "Scout", "Armored", "Mechanized", "SpecialForces", "Chief"]
              },
              "ticks_remaining": { "type": "integer", "minimum": 0 }
            }
          }
        }
      }
    }
  }
}
```

---

## 2) JSON Schema: submit_orders 📤

```json
{
  "$id": "https://example.com/schemas/submit_orders.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "submit_orders",
  "type": "object",
  "additionalProperties": false,
  "required": ["tick_target", "orders"],
  "properties": {
    "tick_target": {
      "type": "integer",
      "minimum": 0,
      "description": "Server applies orders at this tick if received before deadline."
    },
    "orders": {
      "type": "array",
      "maxItems": 50,
      "items": {
        "oneOf": [
          { "$ref": "#/$defs/Move" },
          { "$ref": "#/$defs/Produce" },
          { "$ref": "#/$defs/Disband" },
          { "$ref": "#/$defs/SetRally" }
        ]
      }
    }
  },
  "$defs": {
    "UnitType": {
      "type": "string",
      "enum": ["LightInfantry", "Scout", "Armored", "Mechanized", "SpecialForces", "Chief"]
    },
    "Move": {
      "type": "object",
      "additionalProperties": false,
      "required": ["type", "unit_id", "dest_q", "dest_r"],
      "properties": {
        "type": { "const": "Move" },
        "unit_id": { "type": "string", "minLength": 1 },
        "dest_q": { "type": "integer" },
        "dest_r": { "type": "integer" }
      }
    },
    "Produce": {
      "type": "object",
      "additionalProperties": false,
      "required": ["type", "facility_id", "unit_type"],
      "properties": {
        "type": { "const": "Produce" },
        "facility_id": { "type": "string", "minLength": 1 },
        "unit_type": { "$ref": "#/$defs/UnitType" }
      }
    },
    "Disband": {
      "type": "object",
      "additionalProperties": false,
      "required": ["type", "unit_id"],
      "properties": {
        "type": { "const": "Disband" },
        "unit_id": { "type": "string", "minLength": 1 }
      }
    },
    "SetRally": {
      "type": "object",
      "additionalProperties": false,
      "required": ["type", "facility_id", "q", "r"],
      "properties": {
        "type": { "const": "SetRally" },
        "facility_id": { "type": "string", "minLength": 1 },
        "q": { "type": "integer" },
        "r": { "type": "integer" }
      }
    }
  }
}
```

Notes:
- Schema enforces known order types via oneOf and const.
- Rate limit baked in as maxItems: 50.
- Cross-tick timing validation (e.g., must be ≥ current_tick+1) should be enforced server-side, not via schema.

---

## 3) Balanced Starting Resources by Player Count ⚖️

Baseline yields per node (configurable):
- Materials node: 6 M/tick
- Fuel node: 4 F/tick
- Intel node: 3 I/tick

Safe nodes per player (spawn-adjacent, easy to secure):
- 2 Materials nodes
- 1 Fuel node
- 1 Intel node

Contested nodes scale with player count to keep tension while preserving fair early game. Starting resource pools stay constant across player counts for predictability.

Recommended starting resources (per player, all counts):
- Materials (M): 320
- Fuel (F): 70
- Intel (I): 50

Contested nodes (total across the whole map):
- 2 players:
  - Materials: 2
  - Fuel: 1
  - Intel: 1
- 3 players:
  - Materials: 3
  - Fuel: 2
  - Intel: 2
- 4 players:
  - Materials: 4
  - Fuel: 2
  - Intel: 2
- 5 players:
  - Materials: 5
  - Fuel: 3
  - Intel: 3
- 6 players:
  - Materials: 6
  - Fuel: 3
  - Intel: 3

Why this works:
- Starting pool supports immediate builds like: 4x LightInfantry (160M) + 1x Scout (50M/10I) + 1x Armored (120M/40F) with buffer remaining.
- Safe nodes guarantee sustainable production; contested ring scales with players to create fair mid-map pressure.
- Uniform starting pools simplify bot tuning and keep early game consistent across player counts.

Optional scaling variant (if you prefer ramping with larger maps or longer matches):
- Increase starting M/F/I by +10% for Large maps or +5% when players ≥5.
- Or add +1 safe Materials node per player when players ≥5 to reduce early starvation in crowded spawns.

---

## 4) Implementation Tips 🛠️

- Determinism: Keep RNG seeded by match_id and tick; avoid per-client randomness.
- Validation: Schema validates shape; server must still validate legality (ownership, visibility, stack caps, deadlines).
- Evolution: Use $id versions (e.g., .../v1/state_tick.schema.json) and include schema version in messages for backward compatibility.

If you want, I can also provide:
- Example valid JSON payloads for each schema.
- A compact TypeScript type definition generated from these schemas.
- A seedable RNG function signature and usage for combat rolls.
