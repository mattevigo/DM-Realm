# DM Realm

A general-purpose way to run D&D 5th-edition campaigns (2014 or 2024 rules) as Markdown notes, in the style of "DM Workspace" but usable by any DM, for any setting, in any language.

## Language

### Workspace

**DM Realm**:
The Claude Code plugin whose skills set up and maintain Workspaces. It is installed once and serves any number of Workspaces; none of its files live in a Workspace.
_Avoid_: Template repo, framework

**Workspace**:
One DM's collection of notes, organised into Scopes, set up once in a single Workspace Language, and worked on in Obsidian (Obsidian opens it as its vault).
_Avoid_: Vault, repo, project

**Workspace Language**:
The language chosen at Setup; every folder name, file name, frontmatter key and generated note in the Workspace is written in it, except the keys an Obsidian plugin reads, which stay English ([ADR 0006](docs/adr/0006-keys-a-plugin-reads-stay-in-english.md)), and the Workspace Config and dot-folders such as `.obsidian/`, which are never translated. Fixed after Setup. DM Realm's documentation and the official sources are in English; the agent translates from them into the Workspace Language.
_Avoid_: Locale

**Edition**:
The D&D rules a Workspace follows — 2014 or 2024 — chosen at Setup and fixed once the first official rules material is imported into Reference. It decides which official rules material is Reference (Adventures and Setting lore are not tied to an Edition), the default folder names, and which Official Translations apply.
_Avoid_: Ruleset, version, 5e/5.5e

**Off-Edition Material**:
Official rules material of the Edition the Workspace did not choose, as the Trusted Source dates its book. It enters only to fill a gap — something needed by name that the Edition has no version of — never in bulk, is always marked, and a player option (spell, feat, class, species…) needs the DM's informed consent first.
_Avoid_: Legacy, cross-edition content

**Workspace Config**:
The file recording the Workspace Language, the Edition, whether game statistics are stat blocks, and the names of the top-level folders, written by Setup from the DM's answers. It is the only DM Realm file in a Workspace, and its presence is what makes a folder a Workspace.
_Avoid_: Settings, preferences

**Setup**:
The one-time act that turns the documented, language-neutral structure into concrete folders named in the Workspace Language and prepares the Workspace for Obsidian. It starts by asking the DM for the Workspace Language, and is conducted in that language from then on; it then asks for the Edition.
_Avoid_: Init, bootstrap, install, configure the environment

**Official Translation**:
The publisher's own translation of a game term into the Workspace Language, as printed in the books of the Workspace's Edition. Always preferred; when none exists, the term is translated as faithfully as possible instead.

**Translation Glossary**:
The single Workspace note recording, for each game term, the translation chosen and whether it is an Official Translation or a fallback, so every note translates it the same way.

### Official data

**Trusted Source**:
The 5etools data and its images, as published in its public source and image mirrors at one release: the only source from which official material is imported, translated and researched. Official material it does not contain cannot be Reference or an official Adventure's content.
_Avoid_: The books, compendium, SRD, 5e.tools website

**Source Cache**:
The local copy of the Trusted Source that DM Realm keeps outside every Workspace and shares among them, pinned to one release and refreshed only when the DM asks. It holds only the English data and its images; a Workspace's translation choices live in its Translation Glossary.
_Avoid_: Download, mirror, local data

**Import**:
Bringing official material from the Trusted Source into the Workspace as notes, translated into the Workspace Language: one entry, into Reference or into an Adventure, or one Part of an Adventure. It is the only way official material enters a Workspace.
_Avoid_: Download, copy, Transfer (which is only for Characters)

**Research**:
Answering the DM's question about official material — a rule, an entry, an Adventure's or a Setting's text — from the Trusted Source, in the Workspace Language, rules material in the Workspace's Edition, naming book and page, and naming the House Rules that change it. It changes nothing in the Workspace; bringing the material in is an Import.
_Avoid_: Consultation, lookup, Import

**Spell Index**:
A note listing Reference's imported spells by level, each a link: one of every spell, and one per class of the spells whose Classes line names that class. DM Realm writes them again from the spell notes on disk whenever those change; nobody edits them.
_Avoid_: Spell list (a class's), spellbook, catalogue

**Classes line**:
The line closing a spell note in Reference that names the classes whose spell list has the spell: the classes of a core rulebook of either Edition (of those, only the Player's Handbooks have classes), and any other class whose note is in Reference. A class another book adds to the spell's list (a Setting book's own classes) is named only once that class is imported. So it follows what Reference holds, and DM Realm keeps it in step; nobody edits it.
_Avoid_: Spell list, class tags

### Scopes

**Scope**:
The kind of content a note is — Reference, Adventure, Homebrew, World, Character or Campaign — given by the top-level folder it lives in, and deciding what that note may link to.
_Avoid_: Context, category

**Reference**:
Official material imported faithfully from the Trusted Source, with no knowledge of any Campaign. Its rules material is of the Workspace's Edition, with Off-Edition Material only filling a gap; Setting lore comes from any book.
_Avoid_: Compendium

**Homebrew**:
DM-authored game material with mechanics — rules, classes, species, backgrounds, feats, spells, items, monsters — that is not official and is meant to be reused across Campaigns. Homebrew made for a single Campaign belongs to that Campaign instead. Story elements with no mechanics are World.
_Avoid_: Custom, house content

**Adventure**:
A self-contained story for the table — its places, NPCs, encounters and items — kept apart from any Campaign that runs it, so any Campaign may run it. Either an official published one, as its book describes it, or one the DM designs: both are Adventures. What a Campaign changes or adds while running one is that Campaign's own content, never the Adventure's.
_Avoid_: Module, scenario, homebrew adventure

**Part**:
One top-level division of an Adventure: a chapter, an appendix, a dungeon level — as the book divides an official one, or the DM one they design. It is what an Import of an official Adventure brings in, one or more at a time; the whole Adventure is every Part.
_Avoid_: Chapter (which is the Chronicle's), section

**Setting**:
The lore of a game world — geography, pantheon, history. An official Setting is Reference; the DM's own lore is World; how a Campaign has changed it belongs to that Campaign.

**World**:
The story elements the DM invented and reuses across Campaigns — places, NPCs, factions, pantheon, history — of a world the DM invented or added to an official Setting. No mechanics (those are Homebrew) and no table's story (that is a Campaign's).
_Avoid_: Homebrew Setting, lore, Mondo

**House Rules**:
Homebrew changes to the official rules. Those in Homebrew apply to every Campaign in the Workspace; a Campaign's own apply only to it, until Promotion, and win over Homebrew's where both change the same rule.

**Character**:
A player's character, kept apart from every Campaign so it can play in any of them: its identity and its current Build, with no knowledge of what happened at any table. NPCs are never Characters.
_Avoid_: PC, player character, hero, sheet

**Build**:
A Character's game statistics at one moment — species, class and level, abilities, features, spells, equipment. A Character has one current Build; before a level-up or rebuild the current one is kept as a past Build.
_Avoid_: Sheet, version, snapshot

**Equipment**:
The part of a Build that is the Character's own things: each item it carries, with what is worn or wielded, its coins, and which items are attuned. It is the Build's, not a Campaign's: what a Character has spent from an item is Party State's, and so is the treasure the party holds in common.
_Avoid_: inventory, gear, Party treasure (which the party holds in common)

**Character Sheet**:
A Character's Stat block laid out as a page of its own for its player to read in the Player Wiki, in the D&D character sheet's conventions but in DM Realm's own design and the Workspace Language. It shows what the Build allows and the Build's Equipment and, beside them, where the Character stands in each Campaign whose Party State has it, as Party State last recorded it; it never shows the DM's own words in Party State, nor anything the players must not see. It is read-only: nothing is tracked on it. It is never kept in the Workspace: the Player Wiki writes one for every Character it copies, again at every update.
_Avoid_: PDF export, printout, Build (which is the statistics, not their layout)

**Transfer**:
Bringing an existing Character into the Workspace from outside it — another Workspace or an old vault's note — keeping its identity and Build but none of its table's story, and none of its official text, which comes from Reference instead.
_Avoid_: Import (which is only from the Trusted Source), copy, migrate

**Migrate**:
Bringing a whole old vault into a Workspace that Setup already created: its official material imported again from the Trusted Source, its Characters by Transfer, and the DM's own notes carried into the Scopes they belong to, with the vault left as it was. DM Realm has no skill for it yet.
_Avoid_: Import, Transfer (which is one Character), convert

**Campaign**:
One ongoing game with its own party of Characters, Sessions and story; what actually happened at the table, including what happened to its Characters. Set in one world (an official Setting, the DM's World, or both), it may run any number of Adventures — whole or in part, one after another — and may draw on every other Scope. Its party may be empty when it starts.

**Promotion**:
Moving a note made for one Campaign into Homebrew (material with mechanics), World (story elements) or a new Adventure (a plot another table could run) once something outside that Campaign needs it, after the DM confirms, with every mention of the Campaign removed. The Campaign-only homebrew it depends on moves with it.
_Avoid_: Export, share, move

**Template**:
A blank starting note for a kind of content, copied when a new note is created. Not a Scope.

**Stat block**:
The game statistics of a monster, an NPC or a Character as a Fantasy Statblocks fence in its note. A monster's or an NPC's is written once, last in the note, and only in a Workspace that chose stat blocks at Setup; one that did not writes those statistics as Markdown instead. A Character's is always a fence under its heading, derived from its Build. No link lives only in a fence.
_Avoid_: Sheet, statblock note

**Portrait**:
The one picture of a creature, a Character or an item, from which MapForge cuts the Face a Pawn wears: a creature's Stat block names it, an item note's frontmatter does, and a Treasure Pawn wears its item's. By default a monster's or an item's is the first picture of its Description, and a picture elsewhere in a note — in an action, a lair, a map — is never its Portrait; in a note the DM owns, the DM may name another. An item with no picture has none, and is an item to MapForge all the same.
_Avoid_: Face (MapForge's cut of it), token, image

**Item note**:
The note of one piece of equipment or magic item — imported into Reference or an Adventure, or the DM's own in Homebrew or a Campaign. It says it is an item in its frontmatter, picture or not, and names its Portrait when its Description has a picture, so MapForge's Treasury lists it and a Treasure Pawn can be that item. A Weapon Mastery is a property, not an item; which notes are item notes is DM Realm's rule, and MapForge reads only what the note says.
_Avoid_: Treasure (MapForge's Pawn), loot, item stat block

**DM Tools**:
Notes that help the DM run the game — checklists, random tables, prep aids — which sit outside every Scope and may reference anything.
_Avoid_: DM resources, utilities

### Play

**Session**:
One real-world game meeting of exactly one Campaign, with its prep, Live Notes and recap. A Campaign progresses Session by Session.
_Avoid_: Episode

**Side Session**:
A Session of a Campaign played outside its numbered run, often with only some of its Characters. It has no number, and takes its place among the others by its date. A side story that grows its own party and Sessions is another Campaign.
_Avoid_: Spin-off, one-shot, interlude

**Live Notes**:
What the DM writes down while a Session is played, by hand or through MapForge's Table Record, kept word for word afterwards. They are the only source of that Session's recap.
_Avoid_: Development, log, transcript

**Table Record**:
What MapForge, the DM's table tool, records while a Session is played: the moves and comments of the evening, a Character's hit points changed outside a fight, each Long Rest, and each fight turn by turn, with the hit points and conditions it left. It reaches the Session by being written into its Live Notes, after the DM's own words; from then on it is Live Notes like the rest. A Session played without MapForge has none.
_Avoid_: Session Log, Combat Log (MapForge's names for its parts), Live Notes, transcript

**Consolidation**:
Closing a played Session from its Live Notes: its recap and title, its Diary entry, the lasting changes to its Characters' Builds, and the party's spent resources recorded in the Campaign.
_Avoid_: Closing, wrap-up, import

**Party State**:
A Campaign's one note of where its party stands now: each Character's spent resources — everything spent or suffered that a Session can end with still in effect: hit points and temporary hit points, spell slots, Hit Dice, uses of limited features (a class's, a feat's, a species'), the charges spent from its magic items, conditions and exhaustion, Inspiration, active effects (concentration included) that outlast the Session, and death saving throws while at 0 hit points — and the treasure the party holds in common. Around them it may hold the DM's own words, which DM Realm keeps as they are. It keeps no history; it changes at a Session's Consolidation or when the DM asks. A Character's own items — how many, attuned, worn, damaged — and coins are its Build's, not Party State.
_Avoid_: Tracker, ledger, finances

**Current State**:
Where a Campaign's story stands now, a section of its README: the situation the party is in and what it is heading towards, in a few sentences. Before the first Session it is the opening. Each new version replaces the last; it keeps no history, names no Session and holds no numbers, which are the Recaps', the Diary's and Party State's.
_Avoid_: Party State (which is the party's spent resources), summary, status

**Diary**:
A Campaign's one note listing its Sessions in play order, each with a sentence or two and a link to the Session, whose recap holds the detail.
_Avoid_: Journal, log, chronicle (which is the Campaign's told story)

**Idea**:
Story content the agent invents at the DM's request for a Campaign, or for an Adventure the DM designs — a twist, an NPC's next move, an encounter, a room — for the DM to use or drop. It contradicts no rule the table plays by and nothing the Campaign, or the Adventure and its world, has made true, and marks what it invents; it is never a fact of the Campaign until it is played, nor part of the Adventure until the DM keeps it.
_Avoid_: Suggestion, hook, plot idea, advice (which is about running the game)

**Chronicle**:
A Campaign's story told as prose for its players, one Chapter per consolidated Session, in the voice the DM has set for that Campaign.
_Avoid_: Story, tales, saga, Diary (which only lists the Sessions)

**Chapter**:
One Session of a Campaign told as prose in its Chronicle: what the party lived through, faithful to that Session's Live Notes and Recap, with only the telling invented. Not an Adventure's chapter, which is a Part.
_Avoid_: Tale, story

**Voice**:
A Campaign's narration instructions for its Chronicle, in the DM's words, kept only when the DM asks; every Chapter is told in it.
_Avoid_: Style, tone, settings

**Player Wiki**:
A copy of the parts of a Workspace the DM chose — Reference, Homebrew, World, Characters, Campaigns' Chronicles — written outside it for a wiki generator to publish to the players; it holds nothing the players must not see. DM Realm writes it again from scratch when the DM asks, and never changes the Workspace doing so. When the DM chose it at Setup, it is also built as a website with Quartz, which the DM publishes wherever they choose, on their own responsibility.
_Avoid_: Export (which is Promotion's _Avoid_), wiki site, handout
