# Mint. — Developer Integration Guide

Practical software for data, automation and business.

Use existing Mint tools through Apify APIs or MCP.
An Apify account and appropriate credentials are required.
Actor execution may incur charges.

## Available tools

### Margin

Calculate resale profit, ROI, selling costs, break-even prices and acquisition limits using your own comparable sales data.

- Store: https://apify.com/mintfactory/mint-margin
- MCP tool: `mintfactory--mint-margin`
- Required inputs: products

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-margin/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "MINT Margin",
  "description": "Analyze user-supplied comparable sales and costs. The example contains synthetic data.",
  "type": "object",
  "properties": {
    "products": {
      "title": "Products",
      "description": "**REQUIRED** Products with explicit costs, currency, fees and comparable historical sales.\nExample values: [{\"id\":\"SYNTHETIC-CDJ\",\"currency\":\"USD\",\"acquisition_cost\":\"750.00\",\"shipping\":\"40.00\",\"refurbishment\":\"20.00\",\"fixed_selling_fee\":\"0.00\",\"other_costs\":\"0.00\",\"fixed_taxes\":\"0.00\",\"selling_fee_percent\":\"13\",\"sale_tax_cost_percent\":\"0\",\"target_profit\":\"150.00\",\"comparable_sales\":[{\"id\":\"S1\",\"currency\":\"USD\",\"price\":\"1000\"},{\"id\":\"S2\",\"currency\":\"USD\",\"price\":\"1100\"},{\"id\":\"S3\",\"currency\":\"USD\",\"price\":\"1150\"},{\"id\":\"S4\",\"currency\":\"USD\",\"price\":\"1200\"},{\"id\":\"S5\",\"currency\":\"USD\",\"price\":\"1300\"}]},{\"id\":\"SYNTHETIC-MIXER\",\"currency\":\"USD\",\"acquisition_cost\":\"900\",\"shipping\":\"30\",\"refurbishment\":\"0\",\"fixed_selling_fee\":\"0\",\"other_costs\":\"0\",\"fixed_taxes\":\"0\",\"selling_fee_percent\":\"10\",\"sale_tax_cost_percent\":\"0\",\"target_profit\":\"100\",\"comparable_sales\":[{\"id\":\"S6\",\"currency\":\"USD\",\"price\":\"950\"},{\"id\":\"S7\",\"currency\":\"USD\",\"price\":\"1000\"},{\"id\":\"S8\",\"currency\":\"USD\",\"price\":\"1050\"}]}]",
      "type": "array",
      "prefill": [
        {
          "id": "SYNTHETIC-CDJ",
          "currency": "USD",
          "acquisition_cost": "750.00",
          "shipping": "40.00",
          "refurbishment": "20.00",
          "fixed_selling_fee": "0.00",
          "other_costs": "0.00",
          "fixed_taxes": "0.00",
          "selling_fee_percent": "13",
          "sale_tax_cost_percent": "0",
          "target_profit": "150.00",
          "comparable_sales": [
            {
              "id": "S1",
              "currency": "USD",
              "price": "1000"
            },
            {
              "id": "S2",
              "currency": "USD",
              "price": "1100"
            },
            {
              "id": "S3",
              "currency": "USD",
              "price": "1150"
            },
            {
              "id": "S4",
              "currency": "USD",
              "price": "1200"
            },
            {
              "id": "S5",
              "currency": "USD",
              "price": "1300"
            }
          ]
        },
        {
          "id": "SYNTHETIC-MIXER",
          "currency": "USD",
          "acquisition_cost": "900",
          "shipping": "30",
          "refurbishment": "0",
          "fixed_selling_fee": "0",
          "other_costs": "0",
          "fixed_taxes": "0",
          "selling_fee_percent": "10",
          "sale_tax_cost_percent": "0",
          "target_profit": "100",
          "comparable_sales": [
            {
              "id": "S6",
              "currency": "USD",
              "price": "950"
            },
            {
              "id": "S7",
              "currency": "USD",
              "price": "1000"
            },
            {
              "id": "S8",
              "currency": "USD",
              "price": "1050"
            }
          ]
        }
      ],
      "items": {
        "title": "Products",
        "description": "**REQUIRED** Products with explicit costs, currency, fees and comparable historical sales.",
        "type": "object"
      },
      "examples": [
        {
          "id": "SYNTHETIC-CDJ",
          "currency": "USD",
          "acquisition_cost": "750.00",
          "shipping": "40.00",
          "refurbishment": "20.00",
          "fixed_selling_fee": "0.00",
          "other_costs": "0.00",
          "fixed_taxes": "0.00",
          "selling_fee_percent": "13",
          "sale_tax_cost_percent": "0",
          "target_profit": "150.00",
          "comparable_sales": [
            {
              "id": "S1",
              "currency": "USD",
              "price": "1000"
            },
            {
              "id": "S2",
              "currency": "USD",
              "price": "1100"
            },
            {
              "id": "S3",
              "currency": "USD",
              "price": "1150"
            },
            {
              "id": "S4",
              "currency": "USD",
              "price": "1200"
            },
            {
              "id": "S5",
              "currency": "USD",
              "price": "1300"
            }
          ]
        },
        {
          "id": "SYNTHETIC-MIXER",
          "currency": "USD",
          "acquisition_cost": "900",
          "shipping": "30",
          "refurbishment": "0",
          "fixed_selling_fee": "0",
          "other_costs": "0",
          "fixed_taxes": "0",
          "selling_fee_percent": "10",
          "sale_tax_cost_percent": "0",
          "target_profit": "100",
          "comparable_sales": [
            {
              "id": "S6",
              "currency": "USD",
              "price": "950"
            },
            {
              "id": "S7",
              "currency": "USD",
              "price": "1000"
            },
            {
              "id": "S8",
              "currency": "USD",
              "price": "1050"
            }
          ]
        }
      ]
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "products"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-margin/schema.json"
}
```

### Forge

Merge, filter, deduplicate and transform supplied JSON datasets with deterministic results.

- Store: https://apify.com/mintfactory/mint-forge
- MCP tool: `mintfactory--mint-forge`
- Required inputs: datasets

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-forge/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "MINT Forge",
  "description": "Transform inline JSON datasets. Each dataset is an array of records.",
  "type": "object",
  "properties": {
    "datasets": {
      "title": "JSON datasets",
      "description": "**REQUIRED** Up to 20 arrays of records, with 10,000 total input rows.\nExample values: [[{\"id\":1,\"price\":100}],[{\"id\":1,\"price\":110},{\"id\":2,\"price\":200}]]",
      "type": "array",
      "prefill": [
        [
          {
            "id": 1,
            "price": 100
          }
        ],
        [
          {
            "id": 1,
            "price": 110
          },
          {
            "id": 2,
            "price": 200
          }
        ]
      ],
      "items": {
        "title": "JSON datasets",
        "description": "**REQUIRED** Up to 20 arrays of records, with 10,000 total input rows.",
        "type": "object"
      },
      "examples": [
        [
          {
            "id": 1,
            "price": 100
          }
        ],
        [
          {
            "id": 1,
            "price": 110
          },
          {
            "id": 2,
            "price": 200
          }
        ]
      ]
    },
    "dedupe_fields": {
      "title": "Deduplication fields",
      "description": "Composite identity fields. First matching record wins.\nExample values: [\"id\"]",
      "type": "array",
      "prefill": [
        "id"
      ],
      "items": {
        "title": "Deduplication fields",
        "description": "Composite identity fields. First matching record wins.",
        "type": "string"
      },
      "examples": [
        "id"
      ]
    },
    "select_fields": {
      "title": "Selected fields",
      "description": "Omit to retain all fields. An empty array retains none.",
      "type": "array",
      "items": {
        "title": "Selected fields",
        "description": "Omit to retain all fields. An empty array retains none.",
        "type": "object"
      }
    },
    "rename_fields": {
      "title": "Rename fields",
      "description": "Map original fields to new names.",
      "type": "object"
    },
    "filters": {
      "title": "Filter rules",
      "description": "AND rules with field, op and value. Operators: equals, not_equals, contains.",
      "type": "array",
      "items": {
        "title": "Filter rules",
        "description": "AND rules with field, op and value. Operators: equals, not_equals, contains.",
        "type": "object"
      }
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "datasets"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-forge/schema.json"
}
```

### Signal

Match job records and identify changes between snapshots.

- Store: https://apify.com/mintfactory/mint-signal
- MCP tool: `mintfactory--mint-signal`
- Required inputs: previous, current

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-signal/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "MINT Signal input",
  "description": "Compare and qualify supplied job listings.",
  "type": "object",
  "properties": {
    "previous": {
      "title": "Previous job listings",
      "description": "**REQUIRED** Previous snapshot. Use an empty array for the first run.",
      "type": "array",
      "prefill": [],
      "items": {
        "title": "Previous job listings",
        "description": "**REQUIRED** Previous snapshot. Use an empty array for the first run.",
        "type": "object"
      }
    },
    "current": {
      "title": "Current job listings",
      "description": "**REQUIRED** Current snapshot of up to 1000 job listings.\nExample values: [{\"id\":\"job-001\",\"title\":\"Automation Engineer\",\"description\":\"Python automation remote APIs\"}]",
      "type": "array",
      "prefill": [
        {
          "id": "job-001",
          "title": "Automation Engineer",
          "description": "Python automation remote APIs"
        }
      ],
      "items": {
        "title": "Current job listings",
        "description": "**REQUIRED** Current snapshot of up to 1000 job listings.",
        "type": "object"
      },
      "examples": [
        {
          "id": "job-001",
          "title": "Automation Engineer",
          "description": "Python automation remote APIs"
        }
      ]
    },
    "required_terms": {
      "title": "Required terms",
      "description": "Up to 50 explicit text matching criteria.\nExample values: [\"Python\"]",
      "type": "array",
      "default": [],
      "prefill": [
        "Python"
      ],
      "items": {
        "title": "Required terms",
        "description": "Up to 50 explicit text matching criteria.",
        "type": "string"
      },
      "examples": [
        "Python"
      ]
    },
    "preferred_terms": {
      "title": "Preferred terms",
      "description": "Up to 50 explicit text matching criteria.\nExample values: [\"remote\",\"APIs\"]",
      "type": "array",
      "default": [],
      "prefill": [
        "remote",
        "APIs"
      ],
      "items": {
        "title": "Preferred terms",
        "description": "Up to 50 explicit text matching criteria.",
        "type": "string"
      },
      "examples": [
        "remote",
        "APIs"
      ]
    },
    "excluded_terms": {
      "title": "Excluded terms",
      "description": "Up to 50 explicit text matching criteria.\nExample values: [\"unpaid\"]",
      "type": "array",
      "default": [],
      "prefill": [
        "unpaid"
      ],
      "items": {
        "title": "Excluded terms",
        "description": "Up to 50 explicit text matching criteria.",
        "type": "string"
      },
      "examples": [
        "unpaid"
      ]
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "previous",
    "current"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-signal/schema.json"
}
```

### Context

Prepare text for RAG and AI workflows with deterministic chunks, exact source offsets and content fingerprints.

- Store: https://apify.com/mintfactory/mint-context
- MCP tool: `mintfactory--mint-context`
- Required inputs: documents

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-context/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "MINT Context input",
  "description": "Prepare caller-supplied text documents for AI and retrieval workflows.",
  "type": "object",
  "properties": {
    "documents": {
      "title": "Source documents",
      "description": "**REQUIRED** Documents containing unique string IDs and text. Maximum 2 million characters across all documents.\nExample values: [{\"id\":\"document-001\",\"text\":\"MINT Context prepares source text for AI retrieval workflows. Each chunk retains source provenance.\"}]",
      "type": "array",
      "prefill": [
        {
          "id": "document-001",
          "text": "MINT Context prepares source text for AI retrieval workflows. Each chunk retains source provenance."
        }
      ],
      "items": {
        "title": "Source documents",
        "description": "**REQUIRED** Documents containing unique string IDs and text. Maximum 2 million characters across all documents.",
        "type": "object"
      },
      "examples": [
        {
          "id": "document-001",
          "text": "MINT Context prepares source text for AI retrieval workflows. Each chunk retains source provenance."
        }
      ]
    },
    "chunk_size": {
      "title": "Chunk size",
      "description": "Maximum characters per chunk.\nExample values: 2000",
      "type": "integer",
      "default": 2000,
      "prefill": 2000,
      "examples": [
        2000
      ]
    },
    "overlap": {
      "title": "Chunk overlap",
      "description": "Overlapping characters. Must not exceed half the chunk size.\nExample values: 200",
      "type": "integer",
      "default": 200,
      "prefill": 200,
      "examples": [
        200
      ]
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "documents"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-context/schema.json"
}
```

### Delta

Detect additions, removals and changes across datasets.

- Store: https://apify.com/mintfactory/mint-delta
- MCP tool: `mintfactory--mint-delta`
- Required inputs: previous, current

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-delta/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "MINT Delta comparison",
  "description": "Compare two JSON snapshots.",
  "type": "object",
  "properties": {
    "previous": {
      "title": "Previous dataset",
      "description": "**REQUIRED** Previous JSON records.\nExample values: [{\"sku\":\"CDJ\",\"price\":1200,\"stock\":4},{\"sku\":\"MIXER\",\"price\":900,\"stock\":2},{\"sku\":\"SYNTH\",\"price\":300,\"stock\":1}]",
      "type": "array",
      "prefill": [
        {
          "sku": "CDJ",
          "price": 1200,
          "stock": 4
        },
        {
          "sku": "MIXER",
          "price": 900,
          "stock": 2
        },
        {
          "sku": "SYNTH",
          "price": 300,
          "stock": 1
        }
      ],
      "items": {
        "title": "Previous dataset",
        "description": "**REQUIRED** Previous JSON records.",
        "type": "object"
      },
      "examples": [
        {
          "sku": "CDJ",
          "price": 1200,
          "stock": 4
        },
        {
          "sku": "MIXER",
          "price": 900,
          "stock": 2
        },
        {
          "sku": "SYNTH",
          "price": 300,
          "stock": 1
        }
      ]
    },
    "current": {
      "title": "Current dataset",
      "description": "**REQUIRED** Current JSON records.\nExample values: [{\"sku\":\"CDJ\",\"price\":1100,\"stock\":3},{\"sku\":\"MIXER\",\"price\":900,\"stock\":2},{\"sku\":\"SAMPLER\",\"price\":500,\"stock\":5}]",
      "type": "array",
      "prefill": [
        {
          "sku": "CDJ",
          "price": 1100,
          "stock": 3
        },
        {
          "sku": "MIXER",
          "price": 900,
          "stock": 2
        },
        {
          "sku": "SAMPLER",
          "price": 500,
          "stock": 5
        }
      ],
      "items": {
        "title": "Current dataset",
        "description": "**REQUIRED** Current JSON records.",
        "type": "object"
      },
      "examples": [
        {
          "sku": "CDJ",
          "price": 1100,
          "stock": 3
        },
        {
          "sku": "MIXER",
          "price": 900,
          "stock": 2
        },
        {
          "sku": "SAMPLER",
          "price": 500,
          "stock": 5
        }
      ]
    },
    "key_field": {
      "title": "Record identifier",
      "description": "Unique top-level record key.\nExample values: \"sku\"",
      "type": "string",
      "default": "id",
      "prefill": "sku",
      "examples": [
        "sku"
      ]
    },
    "ignore_fields": {
      "title": "Ignored fields",
      "description": "Top-level fields excluded from comparison.",
      "type": "array",
      "default": [],
      "items": {
        "title": "Ignored fields",
        "description": "Top-level fields excluded from comparison.",
        "type": "object"
      }
    },
    "include_unchanged": {
      "title": "Include unchanged records",
      "description": "Return unchanged records as well.",
      "type": "boolean",
      "default": false
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "previous",
    "current"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-delta/schema.json"
}
```

### Pulse

Compare website snapshots and detect changes.

- Store: https://apify.com/mintfactory/mint-pulse
- MCP tool: `mintfactory--mint-pulse`
- Required inputs: previous, current

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-pulse/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "MINT Pulse input",
  "type": "object",
  "properties": {
    "previous": {
      "title": "Previous snapshot",
      "description": "**REQUIRED** Array of objects containing url and text. Maximum 100 pages per snapshot.\nExample values: [{\"url\":\"https://example.com/pricing\",\"text\":\"Starter plan\\n$19/month\\n10 projects\"},{\"url\":\"https://example.com/docs\",\"text\":\"API documentation\"}]",
      "type": "array",
      "prefill": [
        {
          "url": "https://example.com/pricing",
          "text": "Starter plan\n$19/month\n10 projects"
        },
        {
          "url": "https://example.com/docs",
          "text": "API documentation"
        }
      ],
      "items": {
        "title": "Previous snapshot",
        "description": "**REQUIRED** Array of objects containing url and text. Maximum 100 pages per snapshot.",
        "type": "object"
      },
      "examples": [
        {
          "url": "https://example.com/pricing",
          "text": "Starter plan\n$19/month\n10 projects"
        },
        {
          "url": "https://example.com/docs",
          "text": "API documentation"
        }
      ]
    },
    "current": {
      "title": "Current snapshot",
      "description": "**REQUIRED** Array of objects containing url and text. Maximum 100 pages per snapshot.\nExample values: [{\"url\":\"https://example.com/pricing\",\"text\":\"Starter plan\\n$29/month\\n20 projects\"},{\"url\":\"https://example.com/docs\",\"text\":\"API documentation\"}]",
      "type": "array",
      "prefill": [
        {
          "url": "https://example.com/pricing",
          "text": "Starter plan\n$29/month\n20 projects"
        },
        {
          "url": "https://example.com/docs",
          "text": "API documentation"
        }
      ],
      "items": {
        "title": "Current snapshot",
        "description": "**REQUIRED** Array of objects containing url and text. Maximum 100 pages per snapshot.",
        "type": "object"
      },
      "examples": [
        {
          "url": "https://example.com/pricing",
          "text": "Starter plan\n$29/month\n20 projects"
        },
        {
          "url": "https://example.com/docs",
          "text": "API documentation"
        }
      ]
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "previous",
    "current"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-pulse/schema.json"
}
```

### Sync

Reconcile inventory snapshots and detect conflicts.

- Store: https://apify.com/mintfactory/mint-sync
- MCP tool: `mintfactory--mint-sync`
- Required inputs: previous, current, target

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-sync/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "MINT Sync reconciliation",
  "description": "Compare three snapshots without external writes.",
  "type": "object",
  "properties": {
    "previous": {
      "title": "Previous source snapshot",
      "description": "**REQUIRED** Previous source snapshot as JSON records.\nExample values: [{\"id\":\"SKU-001\",\"price\":100}]",
      "type": "array",
      "prefill": [
        {
          "id": "SKU-001",
          "price": 100
        }
      ],
      "items": {
        "title": "Previous source snapshot",
        "description": "**REQUIRED** Previous source snapshot as JSON records.",
        "type": "object"
      },
      "examples": [
        {
          "id": "SKU-001",
          "price": 100
        }
      ]
    },
    "current": {
      "title": "Current source snapshot",
      "description": "**REQUIRED** Current source snapshot as JSON records.\nExample values: [{\"id\":\"SKU-001\",\"price\":95}]",
      "type": "array",
      "prefill": [
        {
          "id": "SKU-001",
          "price": 95
        }
      ],
      "items": {
        "title": "Current source snapshot",
        "description": "**REQUIRED** Current source snapshot as JSON records.",
        "type": "object"
      },
      "examples": [
        {
          "id": "SKU-001",
          "price": 95
        }
      ]
    },
    "target": {
      "title": "Observed destination snapshot",
      "description": "**REQUIRED** Observed destination snapshot as JSON records.\nExample values: [{\"id\":\"SKU-001\",\"price\":100}]",
      "type": "array",
      "prefill": [
        {
          "id": "SKU-001",
          "price": 100
        }
      ],
      "items": {
        "title": "Observed destination snapshot",
        "description": "**REQUIRED** Observed destination snapshot as JSON records.",
        "type": "object"
      },
      "examples": [
        {
          "id": "SKU-001",
          "price": 100
        }
      ]
    },
    "key_field": {
      "title": "Record identifier",
      "description": "Unique top-level identity field.\nExample values: \"id\"",
      "type": "string",
      "default": "id",
      "examples": [
        "id"
      ]
    },
    "fields": {
      "title": "Managed fields",
      "description": "Optional projection including the identity field. Omit to compare full records.",
      "type": "array",
      "items": {
        "title": "Managed fields",
        "description": "Optional projection including the identity field. Omit to compare full records.",
        "type": "object"
      }
    },
    "allow_deletes": {
      "title": "Simulate deletes",
      "description": "Enable proposed deletion simulation only.",
      "type": "boolean",
      "default": false
    },
    "complete_source_snapshot": {
      "title": "Complete source snapshot",
      "description": "Explicit declaration required for deletion simulation.",
      "type": "boolean",
      "default": false
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "previous",
    "current",
    "target"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-sync/schema.json"
}
```

### Guard

Validate datasets and identify invalid records.

- Store: https://apify.com/mintfactory/mint-guard
- MCP tool: `mintfactory--mint-guard`
- Required inputs: records, rules

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-guard/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "Dataset validation",
  "description": "Validate user-supplied JSON records against explicit field rules.",
  "type": "object",
  "properties": {
    "records": {
      "title": "Records",
      "description": "**REQUIRED** JSON records to validate.\nExample values: [{\"id\":\"SKU-001\",\"price\":100},{\"id\":\"SKU-002\",\"price\":-5}]",
      "type": "array",
      "prefill": [
        {
          "id": "SKU-001",
          "price": 100
        },
        {
          "id": "SKU-002",
          "price": -5
        }
      ],
      "items": {
        "title": "Records",
        "description": "**REQUIRED** JSON records to validate.",
        "type": "object"
      },
      "examples": [
        {
          "id": "SKU-001",
          "price": 100
        },
        {
          "id": "SKU-002",
          "price": -5
        }
      ]
    },
    "rules": {
      "title": "Validation rules",
      "description": "**REQUIRED** Field rules: required, nullable, type, nonempty, minimum and maximum.\nExample values: {\"id\":{\"required\":true,\"type\":\"string\",\"nonempty\":true},\"price\":{\"required\":true,\"type\":\"number\",\"minimum\":0}}",
      "type": "object",
      "prefill": {
        "id": {
          "required": true,
          "type": "string",
          "nonempty": true
        },
        "price": {
          "required": true,
          "type": "number",
          "minimum": 0
        }
      },
      "examples": [
        {
          "id": {
            "required": true,
            "type": "string",
            "nonempty": true
          },
          "price": {
            "required": true,
            "type": "number",
            "minimum": 0
          }
        }
      ]
    },
    "identity_fields": {
      "title": "Identity fields",
      "description": "Optional fields forming a unique identity.",
      "type": "array",
      "default": [],
      "items": {
        "title": "Identity fields",
        "description": "Optional fields forming a unique identity.",
        "type": "object"
      }
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "records",
    "rules"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-guard/schema.json"
}
```

### Price

Detect price changes and purchasing opportunities.

- Store: https://apify.com/mintfactory/mint-price
- MCP tool: `mintfactory--mint-price`
- Required inputs: previous, current

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-price/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "Price opportunity analysis",
  "description": "Compare two customer-supplied product snapshots.",
  "type": "object",
  "properties": {
    "previous": {
      "title": "Previous snapshot",
      "description": "**REQUIRED** Product records with id, price, currency and in_stock.\nExample values: [{\"id\":\"SKU-001\",\"price\":100,\"currency\":\"USD\",\"in_stock\":true}]",
      "type": "array",
      "prefill": [
        {
          "id": "SKU-001",
          "price": 100,
          "currency": "USD",
          "in_stock": true
        }
      ],
      "items": {
        "title": "Previous snapshot",
        "description": "**REQUIRED** Product records with id, price, currency and in_stock.",
        "type": "object"
      },
      "examples": [
        {
          "id": "SKU-001",
          "price": 100,
          "currency": "USD",
          "in_stock": true
        }
      ]
    },
    "current": {
      "title": "Current snapshot",
      "description": "**REQUIRED** Product records with id, price, currency and in_stock.\nExample values: [{\"id\":\"SKU-001\",\"price\":80,\"currency\":\"USD\",\"in_stock\":true}]",
      "type": "array",
      "prefill": [
        {
          "id": "SKU-001",
          "price": 80,
          "currency": "USD",
          "in_stock": true
        }
      ],
      "items": {
        "title": "Current snapshot",
        "description": "**REQUIRED** Product records with id, price, currency and in_stock.",
        "type": "object"
      },
      "examples": [
        {
          "id": "SKU-001",
          "price": 80,
          "currency": "USD",
          "in_stock": true
        }
      ]
    },
    "minimum_drop_percent": {
      "title": "Minimum price drop percentage",
      "description": "Minimum percentage decrease required for an opportunity.\nExample values: 5",
      "type": "integer",
      "default": 5,
      "examples": [
        5
      ]
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "previous",
    "current"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-price/schema.json"
}
```

### Ads

Compare advertising snapshots and detect changes.

- Store: https://apify.com/mintfactory/mint-ads
- MCP tool: `mintfactory--mint-ads`
- Required inputs: previous, current

API execution endpoint:

```text
POST https://api.apify.com/v2/acts/mintfactory~mint-ads/runs
```

Submit a JSON payload matching the input schema.
Use an Authorization Bearer header with your own token.
Inspect the returned run and its output contract.
Do not assume a successful HTTP request means a successful run.

Input schema:

```json
{
  "title": "Advertising snapshots",
  "description": "Supply comparable normalized advertising exports.",
  "type": "object",
  "properties": {
    "previous": {
      "title": "Previous snapshot",
      "description": "**REQUIRED** Previous scopes and advertisements.\nExample values: {\"scopes\":[{\"source\":\"meta\",\"advertiser_id\":\"brand-001\",\"coverage_id\":\"all-us-ads-v1\"}],\"ads\":[{\"source\":\"meta\",\"advertiser_id\":\"brand-001\",\"ad_id\":\"ad-001\",\"headline\":\"Summer Collection\",\"cta\":\"Shop Now\"},{\"source\":\"meta\",\"advertiser_id\":\"brand-001\",\"ad_id\":\"ad-002\",\"headline\":\"Free Shipping\"}]}",
      "type": "object",
      "prefill": {
        "scopes": [
          {
            "source": "meta",
            "advertiser_id": "brand-001",
            "coverage_id": "all-us-ads-v1"
          }
        ],
        "ads": [
          {
            "source": "meta",
            "advertiser_id": "brand-001",
            "ad_id": "ad-001",
            "headline": "Summer Collection",
            "cta": "Shop Now"
          },
          {
            "source": "meta",
            "advertiser_id": "brand-001",
            "ad_id": "ad-002",
            "headline": "Free Shipping"
          }
        ]
      },
      "examples": [
        {
          "scopes": [
            {
              "source": "meta",
              "advertiser_id": "brand-001",
              "coverage_id": "all-us-ads-v1"
            }
          ],
          "ads": [
            {
              "source": "meta",
              "advertiser_id": "brand-001",
              "ad_id": "ad-001",
              "headline": "Summer Collection",
              "cta": "Shop Now"
            },
            {
              "source": "meta",
              "advertiser_id": "brand-001",
              "ad_id": "ad-002",
              "headline": "Free Shipping"
            }
          ]
        }
      ]
    },
    "current": {
      "title": "Current snapshot",
      "description": "**REQUIRED** Current scopes and advertisements.\nExample values: {\"scopes\":[{\"source\":\"meta\",\"advertiser_id\":\"brand-001\",\"coverage_id\":\"all-us-ads-v1\"}],\"ads\":[{\"source\":\"meta\",\"advertiser_id\":\"brand-001\",\"ad_id\":\"ad-001\",\"headline\":\"Winter Collection\",\"cta\":\"Shop Now\"},{\"source\":\"meta\",\"advertiser_id\":\"brand-001\",\"ad_id\":\"ad-003\",\"headline\":\"New Product Launch\"}]}",
      "type": "object",
      "prefill": {
        "scopes": [
          {
            "source": "meta",
            "advertiser_id": "brand-001",
            "coverage_id": "all-us-ads-v1"
          }
        ],
        "ads": [
          {
            "source": "meta",
            "advertiser_id": "brand-001",
            "ad_id": "ad-001",
            "headline": "Winter Collection",
            "cta": "Shop Now"
          },
          {
            "source": "meta",
            "advertiser_id": "brand-001",
            "ad_id": "ad-003",
            "headline": "New Product Launch"
          }
        ]
      },
      "examples": [
        {
          "scopes": [
            {
              "source": "meta",
              "advertiser_id": "brand-001",
              "coverage_id": "all-us-ads-v1"
            }
          ],
          "ads": [
            {
              "source": "meta",
              "advertiser_id": "brand-001",
              "ad_id": "ad-001",
              "headline": "Winter Collection",
              "cta": "Shop Now"
            },
            {
              "source": "meta",
              "advertiser_id": "brand-001",
              "ad_id": "ad-003",
              "headline": "New Product Launch"
            }
          ]
        }
      ]
    },
    "include_unchanged": {
      "title": "Include unchanged advertisements",
      "description": "Include unchanged records in detailed results.",
      "type": "boolean",
      "default": false
    },
    "waitSecs": {
      "type": "integer",
      "minimum": 0,
      "maximum": 45,
      "default": 30,
      "description": "Max seconds (0\u201345, default 30) to cap the wait for the Actor run to reach terminal state. For long-running Actors the response returns at the cap with the current run status; follow `nextStep` to poll via get-actor-run. Set to 0 to fire-and-forget."
    }
  },
  "required": [
    "previous",
    "current"
  ],
  "$id": "https://apify.com/mcp/mintfactory--mint-ads/schema.json"
}
```

## Security and billing

- Keep API tokens in your secret manager.
- Never commit credentials to a repository.
- Review current Actor pricing before execution.
- Do not enable automatic retries without cost controls.
- Use only data you are authorized to process.

These are API integration references, not certified
GitHub Actions or tested CI workflows.

Mint. — Turning capability into capital.
