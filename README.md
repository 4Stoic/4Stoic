<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/vale-header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/vale-header-light.svg">
  <img alt="Vale — build, design, engineer" src="./assets/vale-header-dark.svg" width="1200">
</picture>

# Vale

I build software at the intersection of **product design, engineering and infrastructure**. My focus is on useful web experiences, native applications and the systems that make them reliable.

[Personal site ↗](https://4stoic.me) &nbsp;·&nbsp; [Nevlu ↗](https://nevlu.net) &nbsp;·&nbsp; [Avolet ↗](https://avolet.ca) &nbsp;·&nbsp; [Elvani ↗](https://elvani.app)

---

## Selected work

### [Nevlu](https://nevlu.net)
A software studio focused on websites, web applications and custom software. The goal is thoughtful design, reliable engineering and products that feel like they belong together.

### [Avolet](https://avolet.ca)
Website delivery and ongoing growth: building, improving and automating digital workflows. Designed around clear access boundaries and dependable service.

### [Elvani](https://elvani.app)
A collection of Discord tools for moderation, support, identity and service status. Built around the communities that actually use them.

These are active development projects. Public website links are not claims that the full applications have launched.

---

## How I build

**Design with intent.** Purposeful typography, coherent navigation, fluid interactions and usable accessibility.

**Engineer for reliability.** Clear boundaries, repeatable actions, useful failure states and measurable tests.

**Keep the workflow honest.** Separate what is working locally, what has been reviewed, and what is actually live.

<details>
<summary><strong>A small engineering example</strong></summary>

An original, standalone sketch of an activity-publishing boundary. This is not private product source or a claim of production behavior.

```ts
type Activity = {
  id: string;
  kind: "build" | "review";
  expiresAt: number;
};

type State = {
  paused: boolean;
  lastEventId?: string;
  current?: Activity;
};

function publish(state: State, event: Activity, now: number): State {
  if (state.paused || event.id === state.lastEventId) return state;
  if (!["build", "review"].includes(event.kind)) return state;
  if (!Number.isFinite(event.expiresAt) || event.expiresAt <= now) return state;
  return { ...state, lastEventId: event.id, current: { ...event } };
}

function visible(state: State, now: number): Activity | null {
  if (state.paused || !state.current) return null;
  return state.current.expiresAt > now ? state.current : null;
}
```

This illustrates pause, expiry and immediate duplicate handling. Production requires authentication, runtime validation, durable idempotency, revisions and concurrency control.

</details>

### Technology

Rust · TypeScript · Node.js · React · Python · SQLite · Docker · Discord integrations

### Elsewhere

[Personal site ↗](https://4stoic.me) — the cinematic side of Vale.
