# A Character Sheet shows the Build's Equipment as written

A Character Sheet shows the Character's Equipment: its items, what is worn or wielded, its coins and its attuned items, as the Build's `### Equipment` section writes them. `player-wiki.py` finds that section under the Build heading, both headings by their Translation Glossary names, in the Character note as the Player Wiki writes it. It renders the section without interpreting it, as the last card of the sheet's left column, under the Glossary's "Equipment". Each item the Character's wiki page links is a link on the sheet too: to the item's note in the Markdown wiki, and in the site to the page Quartz built for it, found through Quartz's `static/contentIndex.json`. Every other name is plain text.

*Amends [ADR 0019](0019-a-character-sheet-is-a-page-the-player-wiki-writes-from-the-stat-block.md), whose sheet was rendered from the stat block fence alone, and [ADR 0022](0022-a-character-sheet-shows-where-the-character-stands-in-each-campaign.md), whose sheet added only where the Character stands in each Campaign.*

## Why

- **The players want to see what their Character carries** beside what it can do, on the one page they keep open at the table.
- **As written, never interpreted.** The section is the DM's Markdown in the Workspace Language: "Focus Druidico (Bastone Ferrato), impugnato". Rendering it as it stands cannot misread it. Finding two headings by their Glossary names is what the script already does to find the Party State note, which is a much smaller step than the parsing ADR 0019 rejected.
- **From the wiki's own copy of the note**, so the sheet shows exactly what the Character's wiki page shows, and nothing the players could not already read.
- **It cannot drift.** The section is the Build's one record of its items, and the sheet is rewritten from it at every update.
- **Links through Quartz's output, not its internals.** `contentIndex.json` maps each note's `filePath` to the `slug` Quartz gave its page, so DM Realm never repeats how Quartz names pages.

## Considered Options

- **An `equipment` key in the Character's fence.** Rejected: it repeats the Build's list where Obsidian indexes no link ([ADR 0009](0009-a-workspace-writes-statistics-once-as-a-stat-block-or-as-markdown.md)), and every skill that changes the Build's items, a Session's Consolidation included, would have to keep it in step.
- **Interpreting the section** into items, worn or wielded, coins and attunement. Rejected: the DM writes it freely in the Workspace Language, and a script would guess.
- **Item names as plain text.** Rejected: the players want to reach an item's page from the sheet, as they can from the Character's page.
- **The Party treasure, or the charges spent, inside the Equipment card.** Rejected: both are a Campaign's ([ADR 0010](0010-a-characters-spent-resources-are-the-campaigns.md)). The charges stay in each Campaign's Party State block, and the Party treasure stays off the sheet ([ADR 0022](0022-a-character-sheet-shows-where-the-character-stands-in-each-campaign.md)).

## Consequences

- **Only a small Markdown subset is rendered**: list items with one level of nesting, paragraphs, bold and italic. Anything else in the section is shown as plain text, and the report names the Character.
- **A Character with no Equipment section, or an empty one, gets no Equipment card**; the rest of its sheet is unchanged, and the report lists it.
- **The site depends on one more Quartz output.** A link `contentIndex.json` has no entry for becomes plain text, with a note in the report, so a Quartz release that stopped writing the file would cost the sheets their item links and nothing else.
- **Only the Equipment card links.** Attacks, Spellcasting and Features come from the fence, which holds names without links.
