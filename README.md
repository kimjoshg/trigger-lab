# Trigger Lab

A browser tool for testing Zendesk trigger changes before they go live, and for learning how triggers work.

## The problem

Zendesk triggers run in order, and one can change what the next one sees. A small edit can send VIP tickets to the wrong team, wipe tags or email customers twice. Trigger Lab shows those effects on sample tickets first.

## What it does

- **Test a change.** Edit or reorder triggers, then see which tickets would end up different, which safety checks fail and which small fixes would help. There are six made-up companies to practice on.
- **Learn triggers.** Ten lessons, each with a real mistake to fix, plus a short quiz.
- **Conditions and actions.** A searchable guide, checked against Zendesk's help pages in December 2026.

You can also load your own triggers as JSON. Files stay in your browser and are not uploaded.

## How it works

Everything is in one file, `index.html`. It uses plain JavaScript, with no build step and no server. The simulator follows Zendesk's documented behaviour: triggers run from top to bottom, and when one changes the ticket, the list starts again and skips triggers that already fired.

To run it, open `index.html` in a browser.

## Limits

- Some conditions and actions are not simulated. The guide marks them, and triggers that use an untested condition are skipped instead of guessed.
- Word rules match whole words only.
- Automations, macros and webhooks are not run. Test important changes in a Zendesk sandbox too.

## About

Designed by Kim Joshua Guzman and built with Claude. [linkedin.com/in/kimjoshg](https://www.linkedin.com/in/kimjoshg/)

All companies, triggers and tickets are made up. This is an independent project, not made or endorsed by Zendesk.
