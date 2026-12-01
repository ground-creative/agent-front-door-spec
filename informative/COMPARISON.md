# Comparison

_Informative._ One page, because it is the first question every reviewer asks.

|                                | What it solves                                         | What it does not                                                          | Relationship to this spec                                                       |
| ------------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Scraping a website**         | nothing structural — it reads what is already public   | token cost, bot walls, silent breakage, no business control               | the thing this replaces                                                         |
| **Custom API per integration** | one service, one caller                                | carries over to nobody; every integration is new work                     | compatible: the backend behind a webhook can be any API                         |
| **OpenAPI**                    | describing an HTTP API's operations and schemas        | discovery of the business, sessions, progress, cancellation, who may call | a `link` with `rel: "openapi"` may point at one                                 |
| **MCP**                        | exposing tools to a host over stdio or HTTP            | a business naming itself, discovery by domain, a conversation with turns  | `vireo-mcp` is an adapter; a host that speaks this protocol natively needs none |
| **A2A Agent Cards**            | a well-known document describing an agent's interfaces | routing to a non-HTTP endpoint; sessions with explicit turn semantics     | overlapping intent; different discovery and session model (see below)           |
| **A2A plus an external gateway** | agent-to-agent messaging without changing the app    | the gateway itself: executor, task store, backend mapping, deployment     | heavier integration than a webhook; see the comparison below                    |
| **AID**                        | a DNS TXT record naming an endpoint and its protocol   | runtime communication, sessions, framing, task execution                  | discovery only; complementary (see below)                                       |
| **DAWN**                       | IETF work on how agents are discovered                 | everything after discovery, by charter                                    | discovery only; complementary (see below)                                       |
| **`llms.txt`**                 | a curated list of pages for a model to read            | anything enforceable; no conversation, no state, no identity              | a link could point at one                                                       |
| **A registry / directory**     | a place to be listed                                   | independence from the operator of the registry                            | explicitly rejected (`D-3`)                                                     |

## Versus A2A: direct, gateway, or Vireo

The question that matters for an endpoint operator is not "which protocol wins" but
"how much work stands between my existing service and something an agent can talk
to".

> **Why build and maintain an A2A gateway when Vireo already gives you the gateway?**
>
> One Go daemon handles discovery, manifest delivery, protocol communication,
> session envelopes, progress, and cancellation—while a small HTTP bridge connects
> your existing application with zero changes to your core codebase.

| Dimension                              | A2A Direct Integration                          | A2A External Gateway                     | Vireo + Portico (`portico/1`)                                                              |
| :------------------------------------- | :---------------------------------------------- | :--------------------------------------- | :----------------------------------------------------------------------------------------- |
| **Existing application changes**       | Usually yes                                     | No                                       | **No changes to existing code; one new HTTP handler added**                       |
| **Separate gateway**                   | No                                              | Must be assembled & deployed             | **Already exists (`vireo` daemon)**                                                        |
| **Protocol server implementation**     | SDK integration inside app                      | SDK-based gateway service                | **Existing Go daemon**                                                                     |
| **Backend integration**                | A2A Executor                                    | A2A Executor / adapter                   | **Small HTTP JSON webhook**                                                                |
| **Discovery**                          | Agent Card (`/.well-known`, registry, or direct URL) | Agent Card (`/.well-known`, registry, or direct URL) | **DNS SRV (`_portico._tcp`) + digest-verified manifest**                                    |
| **Session / task handling**            | Required in integration                         | Required in integration                  | **Daemon manages client-scoped session envelopes & lifecycle**                             |
| **Streaming & cancellation**           | A2A streaming / task lifecycle                  | A2A streaming / task lifecycle           | **Built-in Portico progress frames & cancel**                                    |
| **Core application migration**         | Avoidable with gateway                          | Avoidable                                | **Not required**                                                                           |

Two cells need a precise reading:

- **"No changes to existing code; one new HTTP handler added."** The bridge is a new
  file *beside* an application, not a change to it: one HTTP endpoint implementing
  the documented webhook contract ([`PROTOCOL.md` §9](../normative/PROTOCOL.md)).
  Existing routes, business logic, data model and framework are untouched.
- **"Built-in Portico progress frames & cancel."** A2A does define streaming
  (`SendStreamingMessage`, `SubscribeToTask` over SSE) and `CancelTask`. The
  difference is where the work sits: with A2A those are behaviours the executor has
  to honour; with Portico the daemon emits `partial` frames (`PROTO-23` … `PROTO-26`)
  and cancels the upstream request context (`PROTO-27` … `PROTO-31`), and the backend
  only writes progress lines alongside its answer.

### What the difference actually is

A2A's SDKs supply request handlers, task-store interfaces and route helpers. The
work that remains is the executor, the mapping onto the operator's own backend, and
running the resulting service. Vireo removes that layer: the daemon already speaks
the wire protocol, holds sessions and talks to a backend over one JSON webhook
(`internal/upstream`), forwarding `{"partial": …}` lines as `partial` frames and
cancelling the upstream request context when the caller sends `cancel`.

The session boundary is the other half of it. Vireo manages **envelopes** — client
identity, metadata, turn count, summary, lifecycle. It does not store conversation
content: what the agent actually said stays in the backend, in whatever store that
backend already uses.

### Where A2A goes further

Portico is smaller by design, and that cuts both ways. A2A already specifies file
and structured-data parts, push notifications, gRPC and REST bindings, per-language
SDKs, JWS-signed Agent Cards and a set of enterprise authentication schemes.
Portico has none of those today. The claim on this page is about integration cost
for an endpoint exposing a conversational agent, not about breadth of capability.

This does not argue that Portico replaces A2A. A manifest can carry a `link` whose
`rel` names an A2A Agent Card, and an organisation can publish both.

## Versus AID

AID — Agent Identity & Discovery — publishes a DNS TXT record at `_agent.<domain>`,
a single semicolon-delimited string of `key=value` pairs. The fields that matter
here are `p=` (a protocol hint, such as `mcp` or `a2a`), `a=` (an authentication
hint) and `k=` (an optional unpadded base64url Ed25519 public key).

`k` drives AID's proof-of-key-association: the endpoint reached at the discovered
URI signs a bound response with the matching private key, and the client verifies
it. That is real security functionality, and it is worth being precise about what it
proves. AID's own specification lists what it does not: that a user authorised an
action, that a token is valid, that a policy engine approved a request, that a key
change is continuous with the previous key, or that the endpoint consents to serve
as the agent for the queried domain. Domain binding addresses the last of those when
a client requires it.

AID is a discovery and endpoint-proof layer. Runtime communication, session state,
message framing and task execution are delegated to the protocol the endpoint
advertises — MCP, A2A, OpenAPI, or whatever `p=` names. AID does not define a
session and does not define framing.

Portico answers a different part of the same question:

- **Discovery.** AID uses a TXT record at `_agent.<domain>`; Portico resolves an SRV
  record at `_portico._tcp.<domain>`, which names host, port and transport before
  any HTTP request exists.
- **Description.** AID carries a handful of fields in the record. Portico carries a
  manifest — agents, capabilities, links, limits — delivered inside the connection
  and digest-verified (`sha256`) so a client can confirm it received the document
  the endpoint published.
- **Communication.** AID stops at discovery. Portico continues into `portico/1`:
  TLS 1.3 with ALPN, sessions, messages, progress and cancellation.

The two are compatible in intent. An endpoint could publish an AID record and serve
Portico, and a manifest could carry a `link` pointing at whatever AID advertises.

## Versus DAWN

DAWN is the IETF working group **Discovery of Agents With Names** (charter
`charter-ietf-dawn-01`). Its concern is how a client discovers public properties of
an AI resource so it can then select, invoke or communicate with it.

The charter scopes discovery to three deployment contexts: within a local network,
within an organisation, and between cooperating parties with trust relationships
over the public Internet. It requires only the *minimum public discovery
information* — type, reachability, communication protocol, services — and says the
working group will consider DNS and mDNS as bases to build on.

It is equally explicit about what it does not cover. Out of scope for the initial
charter phase:

- exchange of capability information beyond the minimum public discovery
  information, i.e. catalogs of capabilities;
- **all communication beyond the initial discovery process**;
- AI resource indexing and searching across the wider Internet;
- identity management of AI agents, tools and skills;
- trust management and trust evaluation beyond secure content exchange between
  DAWN parties.

The third of those is the interesting one for this comparison. Portico's session
layer is exactly what DAWN excludes: turns, progress, cancellation, and a defined
end. That is not a criticism — it is a division of labour. DAWN is defining how
discovery works across a much broader set of deployment contexts than one domain,
and it has produced no adopted protocol document yet; the charter's protocol
milestone is December 2027.

## Repository scenarios: what each path costs

The table above is an architecture argument. This section is the same argument
walked through three shapes of existing service — a booking service, an e-commerce
storefront and an agent runtime — to show where the work actually lands.

**This is a design-time walkthrough, not a measured comparison.** It is derived from
reading both architectures, not from a timed run on these repositories. No timings,
line counts or percentages are claimed. A measured comparison would be a fair thing
to ask for; it is not what this page is.

### Path A — A2A behind an external gateway

1. Choose and stand up a gateway implementation.
2. Implement an executor: translate an A2A message into a call on the existing
   service, and translate the result back into A2A parts.
3. Implement or configure a task store, and decide the task lifecycle mapping —
   which existing operations become `WORKING`, `COMPLETED`, `CANCELED`, and what
   happens to a task that must ask for more input.
4. Publish an Agent Card describing the skills, interfaces and security schemes.
5. Decide where the Card and the endpoint are served relative to the website, and
   wire streaming and cancellation through the gateway to whatever the backend can
   actually do.
6. Deploy and operate the gateway as a second service with its own config,
   upgrades and failure modes.

The existing application is unchanged. The integration is the gateway.

### Path B — Vireo

1. Deploy `vireo` with a config naming the domain, port, certificate and agents.
2. Write one HTTP handler that accepts `{agent, session_id, message}` and returns
   `{reply, session}`. This calls the same function the service already calls.
3. If the turn can be slow, write `{"partial": …}` lines; if it can be cancelled,
   respect context cancellation. Both are optional.

The existing application is unchanged. The integration is one endpoint.

### What the comparison shows

Across all three scenarios the shape is identical, and that is the point:

- **Existing application code is untouched** on the Vireo path — the handler sits
  beside the service and calls into it.
- **The bridge is much smaller than a gateway plus executor.** There is no task
  state machine, no executor abstraction and no second deployable to operate.
- **There is less integration code, and therefore less surface to test and
  maintain.** Discovery, framing, sessions, progress and cancellation are the
  daemon's problem, and the daemon has fixtures and a conformance probe behind it.
- **Deployment is one config file and one process**, not an application, a gateway
  and a mapping between them.

What this section does not claim is that the Vireo path is faster in wall-clock
terms for every team, or that an A2A gateway is the wrong choice. If the endpoint
must speak A2A natively — because the counterparties are A2A agents, or because the
work needs file parts, push notifications or gRPC — then A2A is the right protocol
and the gateway is the cost of using it.

## Sources

- A2A Protocol specification — <https://a2a-protocol.org/latest/specification/>
- AID specification — <https://aid.agentcommunity.org/docs/specification>
- AID source and registries — <https://github.com/agentcommunity/agent-identity-discovery>
- IETF DAWN working group — <https://datatracker.ietf.org/wg/dawn/about/>
- IETF DAWN charter — <https://datatracker.ietf.org/doc/charter-ietf-dawn/>
- Reference implementation — <https://github.com/ground-creative/vireo>

## Versus MCP

MCP is a way for a host to call tools. It assumes both sides are already connected
and that someone configured the server. It does not answer "which businesses exist
for this domain" or "how do I resume yesterday's conversation with the bookings
agent".

This specification is the other half: discovery by domain, a manifest of exposed
agents, and a conversation with explicit turns. An MCP-speaking host reaches it
through an adapter, which is a mapping problem, not a protocol requirement —
`vireo-chat` connects with no MCP in the path at all.

## Versus A2A Agent Cards

Both publish a description of what an agent offers, and both are intended to be
implemented independently. The differences are deliberate:

- **Discovery.** A2A looks for a well-known document over HTTPS, or takes the Card
  from a registry or a direct URL. This spec resolves an SRV record, because the
  endpoint is usually not the website. See
  [Versus A2A](#versus-a2a-direct-gateway-or-vireo) above for what that changes in
  practice.
- **Session semantics.** This spec makes "turn", "progress", "completed", "failed",
  and "abandoned" distinct, normative things. That distinction is the reason the
  session channel is separate from the description. A2A has its own task lifecycle,
  which an integrator maps onto.
- **Scope.** A2A is a broader effort with a different governance story. This is a
  small contract with a written rationale and a conformance ladder.

They can coexist: a manifest can carry a link to an A2A Agent Card, and a business
can publish both.

## Versus OpenAPI

OpenAPI describes operations on an HTTP API: paths, methods, schemas, status codes.
It is excellent at that, and it is not a discovery mechanism. It has no notion of a
business naming itself, of a conversation across turns, of progress inside a turn,
or of who is allowed to call.

A useful pairing: a manifest's `links` say where the published material is, and a
`link` with `rel: "openapi"` says where the machine-readable description of a
specific integration lives.

## Versus `llms.txt` and similar conventions

They are a polite list of pages. They carry no state, no session, no completion
signal, and no way for a business to answer differently to a machine. They reduce
token cost at the margin; they do not make an integration.

## What makes this different in one sentence

The website is a door for a reader; this is a door for a caller — a named endpoint, a
declarative manifest, and a conversation with an explicit end.
