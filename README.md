# PawKolo

**An iOS community for pet parents in Kyiv**  ·  SwiftUI  ·  iOS 17+  ·  Ukrainian interface  ·  Pilot 0.5

A family can join a neighborhood group once, arrange a walk for one dog and book a checkup for a cat. Switching the active pet changes the services on screen. It leaves group membership, authorship and moderation rights intact.

## Who acts on what?

```mermaid
flowchart TD
    P["Pet parent"] --> G["Community groups"]
    P --> H["Household"]
    P --> R["Business reviews"]
    H --> D["Dog"]
    H --> C["Cat"]
    D --> W["Friendships and walks"]
    C --> V["Species-specific services"]
```

## Inside the app

| Area | What a parent can do |
| --- | --- |
| Home | Explore dog-friendly places and dog parks, discover events and browse partner cards. |
| Community | Search services, read the feed, connect pets, arrange walks and create open or private groups. |
| Adoption | Browse shelter profiles, save animal listings, request a meeting and follow the response. |
| Calendar | Review the household schedule and resolve conflicts between visits and confirmed walks. |
| My pets | Edit a parent profile, manage multiple pets and explore the three partner workspaces. |

## How a private group works

```mermaid
flowchart TD
    A["Find a group"] --> B{"Access type"}
    B -->|Open| C["Read posts and join freely"]
    B -->|Private| D["Request membership"]
    D --> E{"Founder or admin review"}
    E -->|Decline| F["Group summary only"]
    E -->|Approve| G["Member access"]
    C -->|Join| G
    G --> H["Post photos, comment and react"]
```

| Role | Scope |
| --- | --- |
| Founder | Edits the group, manages administrators and can delete the group. |
| Administrator | Reviews requests, moderates posts and comments, and removes ordinary members. |
| Member | Contributes to discussions and can remove their own content. |
| Visitor | Can discover both group types. Private discussions and membership lists stay hidden until approval. |

## Partners

A business can assign multiple employees to a service. An independent professional publishes their own availability. A shelter manages animal profiles, responds to inquiries and closes a listing when an animal finds a home. Business reviews belong to the authoring parent, with one editable rating per provider.

## Engineering notes

SwiftUI views use a Swift domain model shared with an optional local HTTPS test room. Tests exercise membership changes, revoked privileges, comment ownership and calendar conflicts. The pilot uses sample data and switchable test identities. Bookings, reviews and shelter conversations stay on the test device.

**Project status** · Private prototype. This repository contains product documentation. The implementation is maintained privately. No public booking or adoption requests are sent.

[Explore PawKit Studio, the companion toolkit for pet businesses](https://github.com/kseniia-pskn/PawKit-Studio-Showcase)
