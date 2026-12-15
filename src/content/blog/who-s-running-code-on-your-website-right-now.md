---
title: Who's running code on your website right now?
description: script-auditor is a tool for keeping your website secure by constantly watching and auditing the third party scripts.
pubDate: 2026-12-15
updatedDate: ''
heroImage: ../../assets/blog/1280px-Les_collecteurs_d'impôts_-_Marinus_van_Reymerswale_-_Musée_du_Louvre_Peintures_RF_1989_6.jpg
imageCredit: "Painting: Les collecteurs d'impôts — Marinus van Reymerswale, Musée du Louvre, Paris (RF 1989 6)."
imageAlt: Painting called Les collecteurs d'impôts by Marinus van Reymerswale
tags:
  - security
  - script-auditor
---

If you've worked on a modern website, you know how this goes. Marketing wants a tag manager. Analytics needs its snippet. Then come the consent banner, the ad bidders, a chat widget, maybe an embedded game or two. Each one is a \<script> tag pointing at someone else's server. Before long, a big share of the JavaScript your visitors run wasn't written by your team and never went through your deployment pipeline.

Most of the time that's fine. It's simply how the web works now. But it means the code running on your site can change at any moment without you shipping anything. A vendor pushes an update on a Tuesday afternoon, and every visitor gets it right away.

That leads to two problems:

- First, you mostly don't know what's loaded. Ask a team how many third-party scripts run on their homepage and what each of them does, and you'll usually get a shrug. The list grows quietly over the years, and nobody owns the full picture.
- Second, and much more serious: if one of those vendors gets compromised, the attacker's code runs on your pages. It has the same access as your own code to forms, cookies, login fields and payment inputs. Your users could be handing data to an attacker for days before anyone notices.

## Web supply chain attacks

This second problem is why I built script-auditor. Attackers have learned that they don't need to breach your servers. They only need to breach a server you already trust. This is called a web supply chain attack, and Magecart-style card skimming is the best-known version. We've seen it a worrying number of times this year. With LLMs making it easier to write convincing, well-hidden malicious code, I don't expect that to slow down.

The usual defences don't fully cover it. A Content Security Policy tells the browser which hosts it may load scripts from, but a hacked script comes from the vendor's usual host, so it passes. Subresource Integrity pins a script to an exact hash, which doesn't work for scripts vendors update all the time. Tools that only tell you "this file changed" aren't much help either, because these files change every day for harmless reasons. You end up with alert fatigue and stop reading the alerts.

So the real question isn't whether a script changed. It's whether the change is a routine update or something that should worry you. I wanted the websites I manage to get an answer to that question quickly.

## What script-auditor does

script-auditor visits your website on a schedule (hourly by default, as a GitHub Action) the way a real visitor would. It opens your pages in a real Chromium browser, accepts the consent banner, and scrolls down so lazy-loaded embeds show up. Then it records every script the page runs from a host outside your own domains.

Each run is compared with the previous one. A lot of differences are just noise, like timestamps or request IDs baked into a script, or a switch back to a version it has already seen, and those are absorbed silently. What's left are real changes: a new script, a new host, or a script whose content actually changed.

Each of those changes goes to an LLM for review. The model doesn't get a raw file dump. The auditor prepares the evidence first: a diff of the formatted code (or the riskiest parts of a brand-new script), a count of risky patterns like eval, encoded strings, cookie and storage access, keystroke listeners and injected scripts, and a list of any hosts the code newly talks to. The model then gives its verdict: benign, suspicious or malicious.

If the verdict is suspicious or worse, or a script shows up from a host you've never seen, you get a Slack message. If you turn on issue tracking, it also opens a GitHub issue for that exact version of the script, so a person can look at it, mark it as checked and close it. Nothing is waved through on the model's word alone. The LLM's job is to sort the haystack so the right needle reaches a human quickly.

Along the way it also fixes the first problem. It can publish a small status site that lists which scripts run on which page, with each script's versions, verdicts and history. You finally have an inventory you can point to.

## Where does the project stands now?

script-auditor is at version 0.1.0. Right now it works with OpenAI, or any endpoint that speaks the OpenAI Responses API, and it sends notifications to Slack. Both are areas I'd like to expand.

It's free and open source. If you run a website that loads third-party code (which is probably every website), give it a try. Open an issue for anything you'd like to see improved, report bugs when you hit them, or send a pull request. I'd love to hear how it works on your sites.
