# 14. Analytics events

**In short:** a control without its event isn't finished. All events go through one typed
`trackEvent`.

## 14.1 What to track

- **Every control, in the same PR:** buttons, links, tabs, toggles, opening and closing
  dialogs, form submits, retries.
- **Things the app does by itself**, if the user would notice: an auto-join, a survey
  popping up.
- **Click and result are two events:**

  ```ts
  // ❌ counts failed attempts as created
  function createProject() {
    trackEvent('project_created', …)
    mutate(values)
  }

  // ✅
  function trackCreated(project: Project) {
    trackEvent('project_created', { project_id: project.id, project_slug: project.slug, source: 'dashboard' })
  }

  function createProject() {
    trackEvent('project_create_clicked', { source: 'dashboard' })
    mutate(values, { onSuccess: trackCreated })
  }
  ```

- **Keep the event and payload** when you move or restyle a control.
- **Porting a feature?** One new event per old event.

**Don't track**

- pageviews (one router listener sends them),
- accessibility plumbing, layout and styling,
- controls that only change the URL, such as filters, if URL changes are tracked.

Anything else left untracked needs a comment saying why.

## 14.2 One catalog

```ts
// src/infrastructure/analytics/events.ts
import { track } from 'your-analytics-sdk'

export type EventSource = 'dashboard' | 'project_page' | 'search'
export type EventPlacement = 'header' | 'sidebar' | 'card'

interface ProjectEvent {
  project_id: string
  project_slug: string | null
  source: EventSource
  placement?: EventPlacement
}

export interface EventPayloads {
  project_bookmark_toggled: ProjectEvent & { bookmarked: boolean }
  project_create_clicked: { source: EventSource }
  project_created: ProjectEvent
}

export function trackEvent<K extends keyof EventPayloads>(name: K, payload: EventPayloads[K]): void {
  track(name, payload)
}
```

- **Never call the SDK directly**, or build event names from strings.
- **Reuse the shared payload types.**
- **Fire from the named handler**, never during render.
- **"Viewed" events** fire once per opening, behind a ref guard.

## 14.3 Names

- **Pattern:** `entity_thing_verb`, snake_case, past tense: `workspace_invite_sent`.
- **One verb per meaning:** `_clicked`, not also `_pressed` or `_tapped`.
- **One word per entity:** always `project_`, never sometimes `repo_`.
- **One event per control.** Same control in several places? Use `source` and `placement`.
- **Never rename a shipped event** or change what its keys mean. Add a new one.
- **Shared across apps?** Same name, same keys (§17).

## 14.4 Payloads

- **Always send the id:** `project_id`.
- **Use fixed lists** for `source` and `placement`, not free text.
- **Toggles send the new state:** `bookmarked: true`.
- **Describe the action, not the label.** Labels change.
- **Outbound links add `destination_url`.**
- **Include what reports split on:** `is_trial`, `milestone`.
- **No personal data and no typed text.** Search terms are the only exception.
