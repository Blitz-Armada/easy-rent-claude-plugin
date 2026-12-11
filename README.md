# Easy Rent for Claude

Search and book airport transfers with a driver and Fast Track in Egypt from Claude, with Easy Rent's live prices.

The plugin bundles:

- **Easy Rent's connector** (`https://mcp.easyrentegypt.com/mcp`): search needs no account; booking asks you to sign
  in to Easy Rent, and you pay through a secure link. Claude never sees your card.
- **A skill**, `book-with-easy-rent`, that tells Claude how to run a booking: your real destination first, only the
  cars that fit your party and bags, a price you see and agree to before anything is booked.

## Install (Claude Code)

```
/plugin marketplace add Blitz-Armada/easy-rent-claude-plugin
/plugin install easy-rent@easy-rent
```

Then ask, for example: "Find me a car from Cairo Airport to my hotel in Giza on 10 January at 9:00 for 4 people with
4 bags."

Not using Claude Code? Add the connector alone from https://easyrentegypt.com/en/book-with-ai.

## Privacy and terms

Privacy policy: https://easyrentegypt.com/en/privacy-policy · Booking terms: https://easyrentegypt.com/en/policies ·
Support: connect@easyrentegypt.com
