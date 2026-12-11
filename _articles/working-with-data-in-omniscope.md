---
title: "Working with data and agents in Omniscope"
permalink: /writing/working-with-data-and-agents-in-omniscope/
feed_id: /writing/working-with-data-in-omniscope/
subtitle: "One person, a few agents and the whole data job"
date: 2026-12-11 00:01:00 +0000
eyebrow: "Omniscope · Data work"
series: "Verifiable and private AI analytics"
cluster: ai
cluster_label: "Verifiable and private AI analytics"
article_order: 6
read_time: "4 min"
description: "From the first idea to a map of rents and wages in Portugal, here’s how I work with Muse, Claude and Codex in Omniscope. You can check the numbers too."
social_image: /assets/images/working-with-data-social-v2.jpg
social_image_alt: "Working with data in Omniscope, alongside a tile map of median rents per square metre on new leases in Portugal in 2024."
social_image_width: 1200
social_image_height: 630
social_image_type: image/jpeg
tags:
  - Omniscope
  - data analytics
  - data workflows
  - data storytelling
  - verifiable AI analytics
---

Mini is my Muse assistant. I gave her the name and, yes, she’s a little penguin. I set her up to help me build things in Omniscope and one of those things is this story about the cost of living in Portugal. I can give her an idea, leave her to get the data and build something with it, then get Claude and Codex to check the work. Whenever I want to see what she’s done, I just open the project.

But first, the map. Press Play, or pick rents and move through the years yourself. There are 308 municipalities on it. Click one and you can see the numbers that gave it its colour.

<figure>
  <iframe src="{{ '/assets/embeds/portugal-map.html' | relative_url }}" title="Interactive map of Portugal’s cost of living, 2016–2026" loading="lazy" width="100%" height="780" style="border:0"></iframe>
  <figcaption>Choose a measure, press Play or move through the years manually. Each tile represents a municipality.</figcaption>
</figure>

[Read the Portugal story](https://visokio.com/data-stories/portugal-cost-of-living-2016-2026-lisbon-rents-wages.html) · [Open the Omniscope workflow](https://public.omniscope.me/data+stories/portugal-cost-of-living.iox/)

## Hang on, did rents go up or down?

The first version said new rents in Porto kept going up in 2020. The numbers were there, and you could see them in the project. So where was the problem? The Portuguese statistics office had changed how it measured new rents. We had put 2019 from one series next to 2020 from another. Compare the two years using the same method and Porto’s median rent on new contracts actually **fell 1.5%**.

So let’s try Lisbon from 2020 to 2024. The rent data uses the same method in both years. The median rent per square metre on new contracts went up **41.3%**, and mean gross earnings for people working in Lisbon went up **24.6%**. That’s a comparison I’m happy to use, and if you want to check it, the numbers are in the project. [The rent comparison in the published story](https://visokio.com/data-stories/portugal-cost-of-living-2016-2026-lisbon-rents-wages.html)

## Where do you leave a note for a penguin?

Mini does the digging and builds the workflow. She can get on with it at night. In Omniscope she can pull in the source files, join and clean them, try a calculation and explore the results. She uses MCP for the work the tools cover and goes through the browser for the rest. You end up with a working project you can open in Omniscope, and from there you can build whatever the job calls for. It could be a live report or dashboard somebody can explore, a web page like the Portugal story, a prepared dataset another workflow can use, or a data app people can work in. For Portugal we wanted a story and a map. The next job might just need a table that answers a question.

I bring in Claude and Codex to check the work. They can open the same project through MCP, look at the data and have a go at the calculation themselves. If one of them finds something wrong, it leaves a note with enough detail for Mini to find it. She can fix that bit, reply, and the reviewer can go back in and check. Where do they talk? In a Markdown file next to the project. There’s a line at the bottom that says whose turn it is and an index so they can see which story needs them.

## And where does that leave me?

I still start the Claude and Codex reviews and sometimes set a timer in their sessions so they check back. Mini has her own schedule. I can leave her building, come back to a project I can open, and read the parts of the review where somebody actually found a problem. Whenever I have time, I go through the finished work and publish it. If I’m going to push a story, I do more work on the numbers myself.

I’m pretty pleased with this. There’s a lot of work between having an idea and having a story somebody can actually use. I have help with the whole thing now, from getting hold of the data to making a map, and when I want to get into the details I know where to go. I can open a block in Omniscope, see what went in and what came out, change something and run it again. Mini can run that same block, and so can the reviewers. If we disagree about a number, we can all go and look at the thing that produced it. Then I publish the story on the Visokio site and put the working project on the public Omniscope demo server so somebody else can do the same, get inspired, steal ideas, build a better one. Whatever 😁

Anyway, have a play with the map. If there’s a number you don’t buy, the project is right there.
