# AI Customer Support Agent for an Online Store

An AI support agent that handles the most common ecommerce tickets: order status, returns and damaged items. It hands anything it shouldn't decide to a person.

**Live demo:** https://npiper13.github.io/ai-support-agent-demo/

![Support agent and helpdesk queue](media/screenshot.jpg)

## What it does

- **Order lookup.** "Where is order 1042?" The agent looks up the order and replies with the carrier, tracking number and delivery estimate.
- **Return policy check.** Before starting a return, it checks the 30-day window. If the order is eligible, it starts the return. If it's outside the window, it explains why instead of guessing.
- **Escalation.** Damaged or wrong items go to a person as high priority, with a summary of the issue.
- **Helpdesk queue.** Every conversation is logged as a ticket marked *Resolved by AI* or *Needs a human*, so the team sees what happened.

## How it's built

The agent is a language model with four tools:

| Tool | Purpose |
|---|---|
| `lookup_order` | Read order status, items and tracking |
| `check_return` | Apply the 30-day return policy to a delivered order |
| `start_return` | Create the return and send the label |
| `escalate` | Hand off to a person with a priority and summary |

The model only answers from tool results and the store's product and policy data. It never invents order details.

In production, the tools connect to Shopify (orders), a helpdesk such as Gorgias, Zendesk or Help Scout (tickets), and email or SMS for labels and updates.

**This demo** runs fully in the browser with mock orders in rules mode, so you can try every path without an API key. Try the suggested prompts or type your own.

## Run it locally

Open `index.html` in a browser. There's no build step.

## Video

[Watch the 30-second walkthrough](media/demo.mp4)

---

*Northline Supply is a fictional store. All orders, products and policies are sample data.*

Built by **Nicky P.** · AI automation & product engineer
