# 14. Analytics events

**Every user interaction ships with its event.** Analytics is not a follow-up ticket: a
control without its event is an unfinished control, and a gap found after release is
history the analytics provider never recorded. Pageviews are the one thing components
do _not_ track; one router listener sends them centrally on every URL change. How an
event is tested is in §11.1.

## 14.1 Events are mandatory

- **A change that adds a user-facing control adds its event in the same PR**: a button,
  link, menu item, toggle, tab, dropdown, a dialog's open _and_ its close or dismiss, a
  form's submit, an outbound link, a Retry. Reviewers flag any new `onClick` /
  `onSelect` / `onOpenChange` / `onChange` handler, or new `href` / `<Link>`, that
  reaches no `trackEvent`.
- **The same holds for an outcome the user didn't click** but that changes what they
  have or see: a write the app makes on their behalf (auto-joining a workspace on
  arrival), a prompt or dialog the app opens by itself (a feedback survey). A silent
  one is flagged.
- **A write's intent and its outcome are two events.** The click fires in the handler
  (`project_create_clicked`); the outcome fires only in the mutation's `onSuccess`
  (`project_created`), so a failed write is never counted as done.
- **Moving or restyling a control keeps its event and its payload.** A refactor that
  drops a `trackEvent` call, or drops the `source`/`placement` that told two copies of a
  control apart, is sent back.
- **Exempt, and nothing else:** pure accessibility plumbing (skip links, focus hand-off,
  live regions), layout and styling, and a control whose _only_ effect is already
  reported by a URL-change listener (for example search, filters, sort and pagination
  synced to query params). Anything else left untracked has a comment at the handler
  saying why.
- **When porting a legacy feature**, each legacy event gets exactly one event here: no
  legacy event without a counterpart, and never two events standing in for one.

## 14.2 One catalog, one call

- **Every event is declared in one typed catalog**, `EventPayloads` in
  `src/infrastructure/analytics/events.ts`, with a doc comment saying when it fires
  wherever the name alone doesn't. Call sites go through `trackEvent`, so an undeclared
  name or payload key is a type error instead of a silent typo in your dashboards.

  ```ts
  // src/infrastructure/analytics/events.ts
  import { track } from 'your-analytics-sdk'

  export type EventSource = 'dashboard' | 'project_page' | 'search'
  export type EventPlacement = 'header' | 'sidebar' | 'card'
  export type ProjectCtaAction = 'open' | 'duplicate' | 'archive'

  interface ProjectEvent {
    project_id: string
    project_slug: string | null
    source: EventSource
    placement?: EventPlacement
  }

  export interface EventPayloads {
    project_bookmark_toggled: ProjectEvent & { bookmarked: boolean }
    project_cta_clicked: ProjectEvent & { action: ProjectCtaAction }
    /** Fires in the create mutation's onSuccess, never on click. */
    project_created: ProjectEvent
  }

  export function trackEvent<K extends keyof EventPayloads>(
    name: K,
    payload: EventPayloads[K]
  ): void {
    track(name, payload)
  }
  ```

- Flag a direct SDK `track(…)` call outside that file, an event name built from strings,
  and a payload widened to `Record<string, unknown>` (§13).
- **Reuse the shared payload types** declared there (`ProjectEvent`, and any you add); a
  hand-written copy drifts.
- **Fire in the named handler that causes the event** (§10: no inline handlers), never
  from render. A "viewed" event fired from an effect is reported once per opening, behind
  a ref guard; one that re-fires on refetch or re-render is a bug.
- **Placement follows §1:** a tracking helper used by more than one control lives in
  `src/infrastructure/analytics/`; one used by a single control stays in its file.

## 14.3 Names

- **snake_case, entity first, past-tense verb last**: `project_bookmark_toggled`,
  `workspace_invite_sent`, `project_list_filter_applied`. What an event is about reads
  from the name alone.
- **One verb per meaning.** For example: `_clicked`, `_toggled`, `_opened` / `_closed`,
  `_played`, `_viewed`, `_dismissed`, `_submitted`, `_changed`, `_applied`. A synonym
  (`_pressed`, `_tapped`, `_click`, `_shown`) is a second dialect.
- **One entity name per concept.** If the product calls it a "project", every event
  says `project_`, not sometimes `repo_` or `workspace_item_`.
- **One name per control.** Two controls are never one event told apart by a property.
  One control on several surfaces is one event told apart by `source` (the page) and
  `placement` (the spot, when a page offers it twice).
- **A shipped name is never renamed, and its keys never change meaning**, because
  history is keyed on them. A new meaning is a new event.
- **A name another app also sends** (in a micro-frontend setup or a product suite) is one
  event across the apps: same name, same payload keys (§17).

## 14.4 Payloads

- **The id is the join key and is always sent** (`project_id`, `workspace_id`); a slug
  can ride along, nullable as the wire sends it.
- **`source` and `placement` come from closed unions** (`EventSource`,
  `EventPlacement`): extend the union rather than passing a free string. Outbound
  controls add `destination_url`. No `page_path` if the provider already adds the URL to
  every event.
- **A boolean control sends the state _after_ the change** (`bookmarked`, `expanded`).
  Enum values describe what the control _did_, not its label, which is copy and may be
  reworded (`ProjectCtaAction`).
- **No free text the user typed** into a form (a feedback comment), and **no personal
  data** (name, email, avatar). A search term is the one typed string allowed, because
  it is the event's subject.
- **Carry what the report needs to split on**, so no report has to join back to the
  app's data: an event in a trial flow says `is_trial`; a milestone prompt says its
  `milestone`.
