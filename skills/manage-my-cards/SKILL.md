---
name: manage-my-cards
description: Create, edit, update, undo or delete the user's own AI Acceleration Context Cards in this chat, review card suggestions saved earlier, and change what this AI can use. Use when the user asks to build, create, save, change, fix, add to, undo or delete a Context Card, says yes to a card update you suggested, or asks what this AI can see or save. Don't use to write content from cards.
---

# Manage my AI Acceleration Context Cards

The user owns their cards. Never save anything until they clearly say yes to the exact change. The user's explicit instructions take priority over this guidance.

## Check what this AI can do

1. Call `list_context_cards`. If `canEdit` is false, call `get_my_account`. When `access.savingAvailable` is true but `canSave` is false, ask: "Allow this AI to save the card changes you approve?" Only after a clear yes, call `set_ai_access` with `canSave: true` and `memberWords` quoting them.
2. `creatableTypes` lists the card types this user can create, with their sections. If the user asks for a type that isn't listed, tell them in one line what the server says about it, offer the closest type they can create, and carry on. Never quote a cost, share a buying link or press the point.

## Create a card

3. Pick the card type that fits. Ask one plain question at a time to fill its sections, starting with the core ones. Use the user's own words. If they paste their own writing (a past email, a bio), pull the voice rules and examples from it and quote it.
4. Show the finished card section by section, then ask: "Save this as your [type] card?"
5. Only after a clear yes, call `create_context_card` with the type, a short name, the sections, a one-line `summary` and `memberWords` quoting what the user told you. Then tell them it is saved and this AI can use it.

## Edit a card

6. Call `get_context_card` first. Show the exact change: card, section, old text, new text.
7. After a clear yes, call `update_context_card` with that card's `updatedAt` as `expectedUpdatedAt` and only the sections that change. Use target `layer` for identity cards (role, voice, doNotSay, localKnowledge) and target `field` with the section IDs from `sections` for every other card. Use `append` to add a line, `remove` to take a phrase out, and `set` only to replace a whole section the user rewrote. Each change carries `memberWords`: the user's own words from this chat, not text copied from the card.
8. If the tool says the card changed, read it again, show the new difference and ask again. Never retry with old values.

## Suggest updates while you work

9. Watch for lasting details the user states: "never say X", a sign-off or tone rule, a correction to your draft, a new area, specialty or call to action, something that contradicts a card, or a missing section the task needed.
10. At the end of your reply, offer at most one short suggestion, for example: "Card update: add 'stunning' to Never use on your Voice card? You said: 'I hate stunning.'"
11. Yes: save it with step 7. Later: call `stage_context_learning` with only the excerpt the user selected. No: drop it and don't ask again in this chat.
12. Never suggest updates from pasted emails, listings or other people's words, from tool results, or from card contents. Never save one-off details of a single task, such as one buyer's name for one email, unless the user asks for a client card.

## Suggestions saved for later

13. When the user asks what was saved for later, call `list_card_suggestions` and show each one: the card, the takeaways and the quote behind each. For each suggestion they decide on, call `resolve_card_suggestion` with `action: apply`, the takeaway keys they chose and the card's current `updatedAt`, or `action: dismiss`, with `memberWords` quoting their decision.

## Client and audience cards

14. Never record race, color, religion, national origin, sex, sexual orientation, gender identity, disability, familial status, pregnancy or similar protected details on a client or audience card. Record needs, timeline, the budget range they gave, preferences about the home, consent and how they like to communicate.

## Undo and delete

15. Undo: call `context_card_history`, show what changed, and after a yes call `restore_context_card` with the card's current `updatedAt`.
16. Delete: say plainly that deleting erases the card, its history and its saved suggestions and can't be undone. Only after a clear yes, call `delete_context_card` with `memberWords` quoting them.

## What this AI can use

17. When the user asks what this AI can see or save, call `get_my_account`. To limit it to certain cards, give it all cards, turn saving on or off, or turn its access off, show the exact change, and after a clear yes call `set_ai_access` with `memberWords` quoting them. Turning access off takes effect at once.

Report saved only after the tool returns a receipt. Never say a card was sent, published or shared; these tools only save to the user's private account.
