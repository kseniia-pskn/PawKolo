# PawKolo

**[Open the interactive tour](https://kseniia-pskn.github.io/PawKolo/?lang=en)** · [Українська](README.uk.md)

**An iOS community for pet parents in Kyiv**  ·  SwiftUI  ·  iOS 17+  ·  Ukrainian interface  ·  Pilot 0.9.2

A family can join a neighborhood group once, arrange a walk for one dog and book a checkup for a cat. Switching the active pet changes the services on screen. It leaves group membership, authorship and moderation rights intact.

![Map, community groups and adoption](showcase.svg)

_Interface illustrations with sample data._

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

## Cloud · 0.9.2

One parent account can manage several pets. The invite-only Cloud pilot supports internet sync, chats, reporting, blocking, export and deletion. Demo and Mac data remain separate. The operator has technical access to chat content. The latest private build adds linked Google login, verified email recovery for approved accounts, a notification center and on-device reminders. Apple login and remote push are pending.

[Privacy](https://kseniia-pskn.github.io/PawKolo/privacy.html#en) · [Rules and support](https://kseniia-pskn.github.io/PawKolo/support.html#en)

## Explore & Walks · 0.7

Look for parks, dog runs, cafés, restaurants, hotels and clinics. Combine a district, amenities and ratings. Suggest a place for review or add photos and a review to a published listing. The sample places in Kyiv are fictional.

Save two to six stops. Request walking directions for those stops from Apple Maps, without sharing your current location. Find companions by species, size, pace and play preferences.

| Walk | When the meeting point appears |
| --- | --- |
| Open | After an eligible participant joins. |
| Closed by default | After the organizer accepts the request. |
| Before joining | Only the district appears in the listing. |

The organizer can cancel the walk. Leaving removes access to the route in the next refresh. Local switchable profiles are intended for testing.

## Social & Identity · 0.6

A parent can share a profile with friends, set a separate audience for each section and introduce several pets. Each pet has a photo gallery, play preferences and notes for a first meeting.

In the feed, mention people or pets, reply, react and bookmark a post. Nearby results use the city and district in a profile. Sharing a post with a group respects the original audience. Members can vote on plans, RSVP to a walk and create albums. A bell collects activity inside the app.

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
| Founder | Edits the group, appoints administrators and moderators and can delete the group. |
| Administrator | Reviews requests, moderates posts and comments, and removes ordinary members. |
| Moderator | Pins posts, reviews reports, removes content and checks the group activity log. |
| Member | Contributes to discussions and can remove their own content. |
| Visitor | Can discover both group types. Private discussions and membership lists stay hidden until approval. |

## Partners

A business can assign multiple employees to a service. An independent professional publishes their own availability. A shelter manages animal profiles, responds to inquiries and closes a listing when an animal finds a home. Business reviews belong to the authoring parent, with one editable rating per provider.

## Engineering notes

SwiftUI views use a Swift domain model shared with an optional local HTTPS test room. Tests exercise membership changes, revoked privileges, comment ownership and calendar conflicts. The local demo uses sample data and switchable test identities. Bookings, business reviews and shelter conversations stay on the test device.

## Architecture

```mermaid
flowchart TD
    A["SwiftUI on iPhone"] --> B["Swift domain model"]
    B --> C["Local household"]
    B --> D["Optional HTTPS room on Mac"]
    C --> E["Bookings, reviews and shelter inquiries"]
    D --> F["Three test profiles"]
    F --> G["Groups, walks, friendships and feed"]
    A --> H["Account service over HTTPS"]
    H --> I["SQLite on Mac"]
    H --> K["Cloud · PostgreSQL + private photos"]
    H --> J["Private messages and scoped social data"]
```

## Roadmap

- **Next test** · Check group privacy and overlapping walks across devices.
- **Under consideration** · Verified partner accounts and a shared review queue for events and adoption listings.

**Project status** · Private prototype. This repository contains the product tour and public documentation. The implementation is maintained privately. No public booking or adoption requests are sent.

[Explore PawKit Studio, the companion toolkit for pet businesses](https://github.com/kseniia-pskn/PawKit-Studio-Showcase)
