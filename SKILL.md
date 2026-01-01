---
name: a2ui
description: Generate A2UI 0.8 protocol compliant UI code. Use when building agent-driven interfaces, generating JSONL messages for surfaceUpdate/dataModelUpdate/beginRendering, creating forms, lists, cards, or any UI components that render across web/mobile/desktop platforms.
---

# A2UI Development Skill

This skill helps you generate A2UI (Agent to UI) protocol compliant code for building rich, interactive user interfaces that AI agents can stream to clients.

## Protocol Version

This skill targets **A2UI Protocol v0.8** (Stable Release).

## Core Concepts

### 1. Message Types

A2UI uses four message types in a JSONL stream:

| Message | Purpose |
|---------|---------|
| `surfaceUpdate` | Define or update UI components |
| `dataModelUpdate` | Populate or update application state |
| `beginRendering` | Signal client to start rendering |
| `deleteSurface` | Remove a UI surface |

### 2. Adjacency List Model

Components are defined as a **flat list** with ID references, not nested trees:

```json
{"surfaceUpdate": {"surfaceId": "main", "components": [
  {"id": "root", "component": {"Column": {"children": {"explicitList": ["header", "content"]}}}},
  {"id": "header", "component": {"Text": {"text": {"literalString": "Welcome"}, "usageHint": "h1"}}},
  {"id": "content", "component": {"Text": {"text": {"path": "/user/name"}}}}
]}}
```

### 3. Data Binding (BoundValue)

Three patterns for binding values:

```json
// Literal only - static value
{"literalString": "Hello"}

// Path only - dynamic from data model
{"path": "/user/name"}

// Both - initialization shorthand (sets default AND binds)
{"path": "/form/email", "literalString": "user@example.com"}
```

## Standard Catalog Components

### Layout Components
- `Row` - Horizontal container with `distribution` and `alignment`
- `Column` - Vertical container with `distribution` and `alignment`
- `List` - Scrollable list with `direction` (vertical/horizontal)
- `Card` - Material card wrapper with single `child`
- `Tabs` - Tab navigation with `tabItems` array
- `Modal` - Dialog with `entryPointChild` and `contentChild`
- `Divider` - Separator with `axis` (horizontal/vertical)

### Display Components
- `Text` - Text display with `usageHint` (h1-h5, caption, body)
- `Image` - Image with `url`, `fit`, `usageHint`
- `Icon` - Icon from standard set (see [components reference](reference/components.md))
- `Video` - Video player with `url`
- `AudioPlayer` - Audio with `url` and `description`

### Input Components
- `Button` - Clickable with `child` and `action`
- `TextField` - Text input with `label`, `textFieldType`
- `CheckBox` - Toggle with `label` and `value`
- `DateTimeInput` - Date/time picker with `enableDate`/`enableTime`
- `MultipleChoice` - Selection with `options` and `maxAllowedSelections`
- `Slider` - Range input with `minValue`/`maxValue`

## Generating A2UI Messages

### Basic Flow

1. **Define components** via `surfaceUpdate`
2. **Populate data** via `dataModelUpdate`
3. **Trigger render** via `beginRendering`

### Complete Example: Simple Form

```jsonl
{"surfaceUpdate": {"surfaceId": "booking", "components": [
  {"id": "root", "component": {"Column": {"children": {"explicitList": ["title", "name_field", "date_field", "submit_btn"]}}}},
  {"id": "title", "component": {"Text": {"text": {"literalString": "Book a Table"}, "usageHint": "h2"}}},
  {"id": "name_field", "component": {"TextField": {"label": {"literalString": "Your Name"}, "text": {"path": "/form/name"}}}},
  {"id": "date_field", "component": {"DateTimeInput": {"value": {"path": "/form/date"}, "enableDate": true}}},
  {"id": "submit_btn", "component": {"Button": {"child": "submit_text", "action": {"name": "submit_booking", "context": [{"key": "name", "value": {"path": "/form/name"}}, {"key": "date", "value": {"path": "/form/date"}}]}}}},
  {"id": "submit_text", "component": {"Text": {"text": {"literalString": "Confirm Booking"}}}}
]}}
{"dataModelUpdate": {"surfaceId": "booking", "contents": [{"key": "form", "valueMap": [{"key": "name", "valueString": ""}, {"key": "date", "valueString": ""}]}]}}
{"beginRendering": {"surfaceId": "booking", "root": "root"}}
```

## User Actions

When a user interacts with a component (e.g., clicks a button), the client sends a `userAction`:

```json
{
  "userAction": {
    "name": "submit_booking",
    "surfaceId": "booking",
    "sourceComponentId": "submit_btn",
    "timestamp": "2025-01-01T10:00:00Z",
    "context": {
      "name": "John Doe",
      "date": "2025-01-15"
    }
  }
}
```

The `context` is populated by resolving all `BoundValue` paths from the action definition.

## Best Practices

1. **Unique IDs**: Every component needs a unique `id` within its surface
2. **Flat Structure**: Use ID references for parent-child relationships
3. **Data Separation**: Keep UI structure in `surfaceUpdate`, dynamic values in `dataModelUpdate`
4. **Path Convention**: Use JSON Pointer format for paths (e.g., `/user/profile/name`)
5. **Progressive Rendering**: Send `beginRendering` only after essential components are defined

## Reference Documentation

For detailed information, see:
- [Component Reference](reference/components.md) - All 16 components with properties
- [Data Binding Guide](reference/data-binding.md) - BoundValue patterns and templates
- [API Integration](reference/api-integration.md) - Event handling and backend connection
- [Schema Reference](reference/schema.md) - JSON Schema for validation

## Examples

- [Form Example](examples/form.md) - Registration and booking forms
- [List Example](examples/list.md) - Dynamic lists with templates
- [Modal Example](examples/modal.md) - Dialog and popup patterns
