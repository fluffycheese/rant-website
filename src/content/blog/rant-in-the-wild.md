---
title: "RANT in the Wild: What Happened When Someone Else Actually Used It"
pubDate: 2026-12-08
description: "I deployed RANT for a single new comms cabinet at a multi-building hospitality property. Then a colleague quietly migrated the entire estate, and uncovered what our spreadsheets were hiding."
author: "fluffycheese"
---

Building software for yourself is an easy way to fool yourself. Of course *you* think the interface is intuitive. You wrote it, you know where every button hides, and you unconsciously work around every rough edge without even noticing.

The real test only arrives when the tool meets a messy live environment and someone who had nothing to do with building it actually tries to use it.

Recently, that happened with RANT.

## Starting Small: One New Cabinet

I deployed an on-prem instance of RANT for a real hospitality and tourism property. It isn't a neat single-rack lab. Across the estate there are two server rooms: a core room with seven servers, six switches, firewalls, routers, patch panels and UPSs, and a secondary room with three servers, three switches, patch panels and UPSs. Beyond those, there are four other comms racks dotted around the property, each with their own switches, patch panels and UPSs.

On top of all that, a newly constructed building had just been fitted out with a new comms cabinet containing a switch, a patch panel, an NVR, a UPS and a handful of other kit.

My plan was modest. I wasn't trying to launch a grand documentation overhaul. I just wanted to map out that one new cabinet properly in RANT from day one rather than adding yet another tab to our existing collection of spreadsheets.

RANT's model fitted the layout cleanly: each building or comms area as its own **Site**, each cabinet as a **Comms Rack**, and cross-site **Cable Links** tying the trunks together. (There is already a higher-level grouping sitting in the data model for wrapping multiple Sites under a single venue or client later, which fits multi-building properties like this neatly.)

So I documented the new cabinet, left the instance running, and got on with other work.

## The Part I Didn't Plan For

Anyone who works in IT support develops a healthy scepticism towards new tools. You see plenty of shiny apps and new processes come and go, and most of them create extra admin without making the day job any easier.

One of our first-line support technicians is very much in that camp: practical, focused on getting things fixed, and not the sort of person to chase a new system or rewrite existing documentation just because someone built an app.

I didn't ask them to migrate the old spreadsheets. I didn't assign it as a task or even suggest that RANT should replace what we already had.

Without any prompting or instruction, they took a look at RANT, decided it was a better way to work, and quietly migrated the rest of the property's documentation into it. Completely unaided.

They didn't stop at rack elevations or a basic inventory either. They mapped the full port-to-port **Cable Links** across the entire estate: switches, patch panels, wall ports, wireless access points, and the trunks running between rooms.

As a developer, that meant far more to me than any feature I have shipped so far. When someone with zero investment in the codebase looks at a tool, sees that it actually earns its keep, and chooses to move an entire estate into it on their own time, you know you've built something genuinely useful.

## When Migration Turns Into an Audit

What happened *during* the migration turned out to be just as valuable as the migration itself.

In my [first post about RANT](/blog/why-i-built-rant), I wrote about the fundamental flaw with spreadsheets: every row is an isolated fact. A spreadsheet has no concept of a physical connection. It will happily let one tab say a patch panel port goes to Switch A while another tab claims something completely different, and it will never complain.

Moving everything port-to-port into RANT broke that illusion almost immediately.

Because every **Cable Link** in RANT connects two real **Ports**, old spreadsheet entries that had drifted out of sync stopped making sense in the real world. Contradictions between separate sheets became obvious the moment you tried to model them, prompting physical checks to find out what was actually patched where.

It also highlighted the opposite problem: switch and patch panel ports that were visibly in use, with real cables plugged into them, that had no documented far-end **Device** at all. In a spreadsheet, a missing row or a blank cell blends into the background. Looking at a rack in RANT and seeing live ports leading nowhere stares right back at you.

Those gaps prompted further investigation and turned up ports and endpoints (wall outlets, APs and links) that had quietly gone undocumented for years.

What started as a documentation migration became a proper infrastructure audit. We didn't just move our records out of spreadsheets. We discovered all the places where the spreadsheets had stopped describing the infrastructure we actually had.

## One Click to the OOB Switch

It didn't take long for that work to pay off on a real job.

The new building had a fresh UPS installed that hadn't yet been configured on our out-of-band (OOB) management network. An off-site network engineer needed to know how to reach it so it could be wired into our monitoring and alerting systems.

Under the old setup, that meant opening multiple spreadsheets, cross-referencing patch panel numbers between rooms, and hoping nobody had moved a lead since the sheet was last edited.

Instead, clicking the UPS **Device** in RANT gave the full cross-rack, cross-site trace straight back to the OOB switch in one click:

```text
New Building (Site)
  UPS management port
        ↓
  Patch panel (front → back)
        ↓
  Cross-site trunk (Cable Link)
        ↓
Core Server Room (Site)
  Core patch panel (back → front)
        ↓
  OOB switch port
```

With the full path on screen in seconds, the team had two clean options straight away: hand the remote engineer the exact port path and default IP details so they could reach and configure it remotely, or have someone on site plug a laptop into an easily accessible switch port instead of fighting into an awkward space directly next to the UPS.

That is the exact moment documentation stops being a tidy wall diagram and becomes an operational tool you actually reach for during the working day.

## What Production Use Taught Me

Running RANT against a real multi-site estate surfaced a few minor bugs, nothing that shook the core design. Fundamentally, the small data model held up well under real-world complexity.

What it *did* change is how I think about upgrades.

In [Rebuild, Don't Repair](/blog/rebuild-dont-repair), it is easy to talk cheerfully about disposable systems and starting clean. That feels rather different once a colleague has spent hours carefully tracing and documenting every switch port and wall outlet across a live property.

Right now, our live production instance is sitting behind `main`. We have JSON backups, of course, but I haven't yet fully battle-tested a complex restore and version upgrade with a real estate's worth of cross-site **Cable Links**.

That pushes rock-solid, predictable version migrations and thoroughly tested backup and restore straight to the top of the priority list. When you're the only user, wiping the database and re-seeding is an inconvenience. When your support team actually relies on it at work, protecting their data across upgrades is non-negotiable.

## The Real Test

It is easy to talk about features in a README or show off a clean demo rack. What actually matters is whether a tool makes life easier for the people standing in a comms room trying to figure out where a cable goes.

Seeing RANT quietly earn a place in a real environment, unprompted, and immediately pay back the effort on a live support job is the best validation I could have asked for.

If you are still wrestling with a folder full of slightly-wrong spreadsheets, you can [try the live demo](https://demo-rant.fluffycheese.co.uk) or [check out the source on GitHub](https://github.com/fluffycheese/rant).
