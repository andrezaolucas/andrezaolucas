# AgenzAi · Deploying AI agents into a team inbox

I built AgenzAi end to end, including the web dashboard, API, messaging integrations and production infrastructure. The platform served three campaign teams using WhatsApp and Telegram for inbound conversations. [Product](https://agenzai.io/) · [Portfolio](https://andrelucas.me/)

## What the teams needed

Campaign staff needed enough context to follow a conversation across shifts. As teams started relying on the inbox, they asked for conversation assignment and a record of who responded. I used that feedback to prioritize inbox workflows over features customers rarely used.

## How I handled conversation context

Long conversations were summarized, and important facts were maintained in structured profiles. When someone repeated information in a different way, the system used similarity to find candidate records and a model check to decide whether the message repeated a fact or supplied an update. Operators could compare the saved information with the original messages in the dashboard.

```mermaid
flowchart TD
    A[Inbound WhatsApp or Telegram message] --> B[Conversation history and summary]
    B --> C[Agent context]
    B --> D[Review candidate updates to stored facts]
    D --> E[Structured profile]
    E --> C
    B --> F[Operator inbox]
    E --> F
```

## What changed in production

After an outage, I moved the service to a multi-server deployment and validated automatic failover. Field teams also used the integrated logistics workflow to deliver more than 10,000 orders of campaign materials. The inbox feedback gave me specific priorities for how operators should pick up and review conversations.
