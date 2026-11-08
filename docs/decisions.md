# Decisions

Numbered, settled, owner-approved. Cite the `O-#` when something rests on one. A decision here
outranks inference; if one looks wrong, propose the change rather than working around it.

Same convention as Rapport's `R-#` and `N-#`.

---

## O-1 — Overture is downstream and owns no mechanism (2026-09-22)

Same rule as Chemistry. It reads the relationship store, writes to it through Rapport's API, and
keeps none of the machinery. If something it needs looks useful to a third mod, that thing belongs
in Rapport.

Carried over from `fo4-rapport/docs/relationship-and-personas.md` N-1.

## O-2 — The player picks through the VANILLA dialogue menu (owner, 2026-09-22)

Not a custom HUD prompt, not a contextual inference from what the player is doing. A real
conversation: you talk to someone and the registers are the options.

**Why this was not obvious.** The player's half was the open question — Fallout 4 voices its
protagonist, we cannot match that actor, and a custom line would leave the player silent with the
camera on their still face. That is what made a custom prompt look safer.

**O-3 removes the objection**, so the vanilla menu wins on every other count: it is what players
already know, it gets the dialogue camera, and it needs no invented UI.

## O-3 — XDI is a HARD requirement (owner, 2026-09-22)

Overture refuses to run without [Extended Dialogue Interface](https://www.nexusmods.com/fallout4/mods/27216).

**Not for the option count.** There are exactly four dialogue slots and Overture has exactly four
registers, so vanilla fits — see `player-topic-shape.md`.

**For the player's half.** XDI makes unvoiced player lines a first-class case and hot-patches the
dialogue camera to stay on the NPC. Without it the player's line is silent *and* the camera cuts to
a motionless face, which is the difference between a mod and a broken mod for every user who
installs it. Shipping a vanilla fallback would mean every bug report comes from someone without XDI.

It also leaves room for a fifth register later, which vanilla's four slots would not.

**Trap:** `XDI_AllowPlayerVoice` is nonfunctional. Do not build on it.

Linked, never bundled — its author asks for that.

## O-4 — Register to slot mapping is tone-faithful (owner, 2026-09-22)

| slot | register | |
| --- | --- | --- |
| `PTOP` positive | `charm` | fancy words, patience, a compliment |
| `NETO` neutral | `offer` | caps, a gift, something material |
| `NTOP` negative | `blunt` | crude, direct, explicit |
| `QTOP` question | `linger` | say little, stay, simply be present |

**Field names corrected 2026-09-23; the decision is unchanged.** This table first had `NTOP` neutral and
`NETO` negative, the way the names read. Measured through XDI's optionIDs, and named so by xEdit, `NTOP`
is the NEGATIVE slot and `NETO` the NEUTRAL one (`dialogue-route.md`; `tools/make_overture_esp.py`
`SLOTS`). The owner's decision -- the crude option where the aggressive one lives, the material one in
the neutral slot -- is exactly what the build does.

Each register sits in the slot whose engine meaning it resembles, so the wheel's own colouring and
position work for us rather than against us. The crude option lands where the aggressive one
normally lives; `linger` takes the question slot because it is the non-committal one.

Rejected: an escalation ramp ordered by explicitness (consistent, but fights the engine's
semantics), and a split putting `offer` in the question slot (defensible per slot, not learnable as
a pattern).

## O-5 — Six core voices first, and partial coverage is safe (owner, 2026-09-22)

Render six core settler voice types before widening. **Verified behaviour**: a voice type with no
audio file still shows the subtitle — never silence, never a wrong voice — because our lines carry
no voice-type condition, so the engine looks the audio up under the speaker's own type and finds
nothing. That makes partial coverage a scope choice rather than a risk.

At 6,406 characters the whole bank costs ~38,400 characters across six voices.

## O-6 — The vulgar persona says it out loud (owner, 2026-09-22)

The owner approved every persona's lines except `vulgar`, and was right to. The spec calls `blunt`
"crude, direct, explicit" and this persona's defining trait is the absence of euphemism — and all
32 of its lines had been written in euphemism, which made it the romantic persona in a bad mood.

Rewritten twice. The second pass exists because the first still hedged in the `land` cells, which
are the moment the player said something crude and this persona liked it, and therefore should carry
the most explicit lines in the bank.

**The rule for any future line in this persona: it names something.** A line that could be spoken by
the romantic persona in a bad mood is not a vulgar line.

Refusals and farewells stay deliberately tamer — someone turning you down is not obliged to be
filthy about it, and the contrast is characterisation.

## O-7 — The trigger is talking to them, in normal dialogue (owner, 2026-09-22)

The approach opens when the player talks to an eligible NPC (E), as part of normal dialogue. No hotkey,
no menu, no verb: the `approach` addon verb is a DEV tool and never ships as the trigger.

**Mechanism, verified 2026-09-23:** the greeting carries `ALFA` (Forced Alias), so the engine puts
whoever speaks it into the scene's alias -- vanilla's own generic-greeting shape
(`WorkshopVendorGreetingsGeneric`). Verified on Whitechapel Charlie and on Harold Roach, a generic ghoul
drifter, with the alias empty and nobody named. See `dialogue-route.md`, "O-7's mechanism".

## O-8 — Who, how often, and in what order (owner poll, 2026-09-23)

- **Who:** adults Rapport has a persona for -- humans and ghouls -- minus the player's CURRENT
  companion, anyone in combat, and anyone already in a quest scene.
- **How often:** once per NPC per game day. The first conversation of the day opens the approach; after
  that, their normal dialogue until tomorrow.
- **Order:** the approach first, then their own dialogue takes over (the hand-back verified the same
  night).

Rejected: companions included; strangers excluded until met (GetTalkedToPC); every conversation;
at random; their own dialogue first (impossible for any NPC with a dialogue scene of their own).

**Built and verified 2026-09-23** as the greeting's own conditions on the speaker -- nothing in a script
decides it. Once a day is an actor value of ours (`OvertureNextApproachDay`), stamped `floor(today)+1`
when the scene begins and compared against the live `GameDaysPassed` global. Six trials, no verb: a ghoul
and a human open it, a robot and the current companion get their own dialogue, a second talk the same
day gets theirs, and `approach reset` reopens it. `dialogue-route.md`, "O-8 at runtime".

Two readings of the owner's words, made without asking and recorded here so they can be overturned:
"adults Rapport has a persona for" is `ActorTypeNPC` minus `ActorTypeSynth` (gen-1/gen-2 synths
excluded; a gen-3 synth is in, because to these conditions it is a human), and "companion" means the CURRENT one
(`GetPlayerTeammate`) -- a dismissed companion standing in a settlement is approachable by Overture
until the companion module (N-7) claims them.

**The companion reading was REVISED the same night** (design review, 2026-09-23): "companions" now means
anyone who has EVER been one (`HasBeenCompanionFaction`, which recruitment adds and nothing removes --
CORRECTED by wave 3: vanilla adds it already when a companion becomes AVAILABLE, so available companions
count too; recorded as a reading there). The
owner's option read "minus companions", and tonight's brief says companions get a module "unlike other
npcs"; the narrower reading let a dismissed Ivy be approached as a stranger at priority 100, in subtitles
over her own voice. One condition on the greeting, reversible; the morning poll asks the owner to confirm.

## O-9 — Overture is narrated, through Rapport's Narrator (owner, 2026-09-23)

In the owner's words: *"we definitely need a narrator here as we have for chemistry"* -- to let players
know, *"in not vibe destroying way"*, what is happening and how when they act.

- **Through Rapport's Narrator**, not Overture's own notifications (O-1; Rapport's roadmap 11: "one module
  narrates all of them"). Rapport 0.2.1 has `NarrateLine(first, second, headline, numbers)` for it, with
  its own MCM switch ("addon moments", on by default) and the Narrator's numbers switch for the second
  line.
- **One line per conversation**, when the scene has really ended. Never one per reply: the NPC's own reply
  already says it in their voice, and a notification on every line is what would break the mood.
- **What it says:** what the player's words did, plus a hint at what to do next: another way, another day,
  somewhere without an audience, indoors or after dark, more time. **Never the persona's name.** The README's
  rule ("you are never told who they are") still holds. How much the hints may give away is a morning poll
  (methodology §13, #16).
- **Nothing on a yes.** Rapport's own line already says who and why as the scene starts. A yes that never
  found a free scene slot does get a line ("said yes, but the moment passed"), so it doesn't vanish without
  a word.

Built 2026-09-23 (`Approach.psc`: `Narrate`, `TalkLine`; the conversation it speaks for is `Conversation`, from `OnBegin` to `Finish`). The line table is in methodology §5b.

## O-10 — The nameless get a name when the player first approaches them (owner, 2026-09-23)

In the owner's words: *"generate persistent names for NPC if they didn't have names before in moment
player approach them"*, *"if it's not very hassle"*.

- **Rapport owns it** (O-1): `Rapport:Core.Introduce(actor)` in 0.2.1. It works for any mod, not only
  Overture.
- **Who counts as nameless:** someone whose name is a LABEL, carried by five or more NPC records,
  not all of them Unique (Raider, Settler, Drifter, Resident). A Unique NPC counts only when that name
  comes from their template, not their own record. Never the player, never anyone who has ever been a
  companion, and never someone who already has a custom name (the player's own rename, another mod's).
  Settled by measurement the same day, in two steps. The Unique flag alone left TrainBar.esp's thirteen
  Third Rail patrons nameless: they're flagged Unique and all called "Drifter". Then a three-record
  label rule caught Preston Garvey, Magnolia, Curie, Shaun and Nora. At five records, not all Unique,
  plus the template test, the list (263 labels on this load order) holds no personal name that would
  be renamed. A count works in every language, where a list of label words would not.
- **Persistent:** the name is derived from the form id, so the same person always gets the same name and
  the name costs the save nothing. The save keeps only WHO was introduced. A death forgets them: a dead
  stranger's id can go to somebody new once the body is cleaned up, and a stranger must never walk in
  already named.
- **When:** at the first approach, as the scene begins. The conversation's Narrator line opens with it
  ("Her name is Dottie Flynn.").

Built 2026-09-23. **Not yet run in game.** The open question is whether the game keeps a custom name on an
actor through a save by itself. Rapport puts it back either way, and its log says which happened.

## O-11 to O-26 — The morning poll (owner, 2026-09-23 ~13:20)

The sixteen questions of methodology §13, asked in four rounds. Each is settled; the methodology
section named is where it gets built.

| # | question | answer |
| --- | --- | --- |
| O-11 | how much may the Narrator hint (O-9) | **hint, never label**, as built: what worked, what didn't, what to try; never the persona's name |
| O-12 | after the first yes | **a lover state**: lovers skip the flirt and open at the proposition (§5a) |
| O-13 | exceptions to once a day (O-8) | **both**: the "not here" follow, and "not now" leaves the day unstamped |
| O-14 | bond tiers (§5a) | **yes**: partners, engine friends and the fallen-out get their own greeting and entry stage |
| O-15 | the player's lover is spoken for, to Chemistry | **yes, behind an MCM switch**; amends Chemistry's C-4 and C-9 (noted there) |
| O-16 | a player's request outranks Chemistry | **yes, a priority lane** in Rapport (its roadmap item 12) |
| O-17 | does R-14 cover the player's own blood kin | **yes, same as NPCs**: flagged, never refused (vanilla: Father, the adult Shaun) |
| O-18 | renumber to fit ESL before voicing | **yes, now**: ids into 0x800-0xFFF |
| O-19 | the companion model (§11) | **B-lite + C + D** |
| O-20 | animate Ivy's fade through Rapport | **ON by default** (not the recommended "off"), switchable; still after a player scene is proven end to end |
| O-21 | dismissed companions | **confirmed**: anyone who has ever been a companion stays out of the stranger approach |
| O-22 | must a companion be romanced first | **their own gates first**: romanced where they have romance, their affinity gates where they don't |
| O-23 | who starts things with a companion | **the player can start too** (not the recommended "moments only"): a player option as well as the moments |
| O-24 | may intimacy move a companion's own affinity | **no, for now**: only Rapport's store moves |
| O-25 | which companions | **the strangers' rule**: adult humans and ghouls. Cait, Danse, Deacon, Hancock, MacCready, Piper, Preston, X6-88, Ivy, Curie once a synth, and the DLC's Gage and Old Longfellow; not Codsworth, Strong, Nick Valentine, robot Curie or Dogmeat |
| O-26 | companion persona pins | **the owner reviews a proposed table**: "U will give me proposition table and I will review" |

**Built the same afternoon, NOT YET RUN IN GAME:**
- Overture 85aabab: O-18's light plugin.
- Rapport 02bfdd6 and Overture 1cb437b: O-16's priority lane.
- Rapport e248fe0 and Chemistry 8d30da6: O-15's lovers.
- The lover state and the "not now" day (O-12, O-13's second half, O-14's lover tier), in the commit
  that adds this line.

## O-27 to O-30 — Lovers, and the day after "not now" (owner poll, 2026-09-23 ~15:30)

Asked after the microscope pass found the lover state as first built was wrong in two ways. First, a
faithful spouse became an automatic yes once the bond tier reached 0.75. Second, Rapport's world-wide
lovers flag was written on a promise (the yes), on a trigger nobody had approved.

| # | question | answer |
| --- | --- | --- |
| O-27 | what makes an NPC the player's lover to the WORLD (Chemistry's "spoken for", affairs against the player) | **a bond of 0.75 AND at least one scene together**, the methodology's original section 7 idea, not the first yes (the recommendation was "the first scene that happens"). Their conversations skipping the flirt after a yes (O-12) stays as it is |
| O-28 | can someone stop being the player's lover | **yes, when they fall out** (bond at -0.25 or below). Not by the player's choice, not "never" |
| O-29 | several lovers | **jealousy now** (not the recommended "fine for now"): the persona table section 11 planned for companions applies to stranger lovers too. Romantic and reticent take it badly (a bond event against the player), the mercantile shrugs, the vulgar likes hearing it |
| O-30 | after "not now" or "not here", where the rest of the day reopens | **at the proposition** (recommended): no flirt replayed, no bond paid twice. Until the follow (O-13) is built, "not here" gets the same same-day invitation |

What the microscope pass changes without a poll, because the recorded rules already answered it:
- **Faithfulness >= 0.8 refuses whatever the bond** (methodology section 7). A lover, or someone whose
  conversation opens at the proposition, only skips the flirt. The verdict's rules are the same for everyone.
- **"Stage reached" stays 0-3.** The proposition opening gets its own markers: said yes before (O-12),
  the lover tier (O-14), and invited back today (O-30).

**Built the same evening, NOT YET RUN IN GAME** (the commit that adds this line; methodology 5a, 5b, 8).
Four readings made while building it, each reversible, recorded so they can be overturned:
- **A falling-out ends the yes's opening too.** O-28 was asked about Rapport's lovers flag. Overture's own
  "said yes, opens at the proposition" is the same lover state seen from the conversation, so the fallen-out
  tier clears it at the next conversation's end.
- **The fallen-out still get the stranger's approach.** O-14's table had Overture stay out for them. The
  tier is only refreshed when a conversation ends, so a greeting that shut them out would never see the
  bond recover any other way. It waits for the fallen-out lines -- and the cold line needs a script of its
  own that refreshes the tier each time it is said (Overture:Reply's shape), which lifts the lockout.
  (Corrected by microscope pass 2: the first version of this said the lockout could not be avoided.)
- **Jealousy counts only what happened after they became lovers**, once per conversation, however many
  scenes there were. Scenes with the player's engine spouse count like any other.
- **Lovers to the world are checked when a conversation opens and when it ends**, and -- since
  microscope pass 2 -- the moment a scene with the player is recorded: Rapport's bridge sends
  `OnPlayerSceneRecorded`, so "a couple now" is said at the scene, not a day later.

Microscope pass 2 (the same evening) settled four more, also reversible:
- **A proposition that can only be refused is never offered on a marker's strength.** The design review's
  rule and O-27..O-30's "a lover only skips the flirt" disagreed for a faithful spouse at a bond of 0.75:
  every visit would have opened at a proposition that could only be refused, and each refusal cost bond.
  Now someone spoken for and faithful enough to always refuse is never the lover tier, an old yes stops
  opening at the proposition once they are faithfully taken (as at a falling-out), and a refusal where
  even the right words would have been refused costs nothing. Both rules hold.
- **On a yes, the Narrator still says a lover's news** -- a couple now, a sting or a thrill -- which
  Rapport's scene-start line cannot know. O-9's "nothing on a yes" was about what that line already says.
- **O-27's line is the world's news**: "Word gets around - you and X are a couple now." Lover greetings
  began at the first yes, so "lovers now" would have announced what the player took to be true already.
- **"A yes starts a scene" is an MCM setting, like the numbers.** A global's value is frozen into every
  save, and this is the one switch whose default is meant to change once stage 4 is proven.

## O-31 to O-34 — After the second microscope pass (owner poll, 2026-09-23 ~19:45)

| # | question | answer |
| --- | --- | --- |
| O-31 | a lover's conversation is four propositions, and three of them were refused (the persona already solved) | **any register answers** (recommended): for someone who said yes or is at the lover tier, all four propositions get the real verdict, in their own voice. An invitation (O-30) keeps the rule that only their register answers |
| O-32 | "not here" in a room that is always public (the Third Rail), with no follow built | **keep it, and build the follow once stage 4 is proven** (recommended). The hint points at the place ("Catch them alone") |
| O-33 | jealousy as a bond change and a Narrator line only | **their own jealous lines** (not the recommended same-day "not tonight"): the lover says it, in their own voice. Lines to write (DRAFT) and review before voicing |
| O-34 | Rapport's Narrator names the player in the third person, Overture says "you" | **"you" for the player** (recommended): every Narrator line about the player's own moment says "you" |

**Built the same evening, NOT YET RUN IN GAME:**
- O-31: every register's stage-3 topic carries each persona's verdict sets for a lover, gated on the lover
  markers; the refusal is gated on NOT being one, so exactly one group can pass. Existing ids kept.
- O-33 (the commit that adds this line, and Rapport 46d9777): at a scene with someone, each other lover reacts
  and a marker picks their jealous greeting, two DRAFT lines per persona, for the owner's review before
  voicing. The Narrator's line stays, after the greeting.
- O-34 (Rapport aeacc91): "You and Dottie are inseparable now", "A first time for you and Dottie".
- O-32 needs nothing now: the follow waits for stage 4.

Readings made while building O-8, O-30 and O-33, each reversible:
- **The day stamp never closes before 2.4 game hours after a conversation begins** (O-8). The stamp
  also closes the hand-back's re-greet, and "tomorrow" at midnight left a conversation that crossed it
  open to re-opening itself. So after a talk at 23:50, the NPC opens again at 02:14, not 00:00.
- **"Not now" and "not here" reopen an hour of game time later** (O-30: the rest of the day). "Ask again
  later" means later, and the instant the dialogue closed looked broken. The invitation lasts the rest of
  the reply's day, and never less than two game hours after it reopens: a "not now" at 23:50 still has a
  later.
- **"Not here" hints at the place**: "Catch them alone." (O-32: until the follow, the place is what the
  player can change.)
- **Jealousy happens at the scene** (O-33): the bond moves when the lover hears, which is when a scene
  with someone else is recorded, and the lover says it at the next conversation. Still once per
  conversation. A lover the game had not loaded at that moment reacts when their next conversation
  opens, without the greeting.

## O-19 to O-26, built — the companion module (2026-09-23, late evening)

**Built, NOT YET RUN IN GAME** (the commit that adds this section). It follows O-19 (B-lite + C + D), O-20
to O-25 as answered, and methodology 11:
- `papyrus/Overture/Companions/`: Registry, the three adapters, Feeders (B-lite), Moments (C) and
  IvyNative (D), on their own quest `0x855`.
- A sixth phase in the approach scene, the companion's own, with a four-option wheel.
- Two runs of companion greetings: the companion's moment, and the player's start.
- Five actor values, Desire `0x851` among them. It is published, and fo4-anatomy reads it.
- Ten MCM numbers and the O-20 switch.
- 26 DRAFT lines, subtitles only (`voice/companion-lines.json`).

O-26's persona pins still wait for the owner's review of the proposed table. Until then a companion
answers in the persona Rapport gives them.

**Measured while building it** (and why each reading below stands on something):
- **A vanilla companion's talk menu is a GREETING.** Every `COM<Name>Talk` quest's talk scene is started by
  a GREE INFO carrying `TSCE` (and `0x08`, requires player activation), in a dialogue quest of priority 30.
  Overture's greeting, at 100, is chosen first while its conditions pass, and theirs takes over after the
  hand-back. That is methodology 11's C, checked against Fallout4.esm, not assumed.
- **Who has a romance is in the game's own data.** `CompanionActorScript.InfatuationRomanticMessage`
  (optional) is filled on exactly the seven romanceable companions (Cait, Curie, Danse, Hancock,
  MacCready, Piper, Preston). It is empty on X6-88, Deacon, Gage, Old Longfellow and the non-humans. O-22's
  "romanced where they have romance" reads that property, so no hard-coded list is needed.
- **Ivy's fade is phase 1, not 3.** Decompiled from her `CompanionIvy - Main.ba2`:
  - `Favor_Sex` (0059BC): `StartSex()` at phase 1's begin (black a second later), `EndSex()` at phase 3's
    begin, `GrantFavor()` as phase 3 ends.
  - ~~`Favor_Sex_Talk` (00627B) is a second, separate way in~~ **CORRECTED by wave 3:** nothing starts it.
    The "seven INFOs" are its own lines jumping within it, and no record in her plugin or in 1,046
    installed plugins, nor any of her 603 scripts, names it. Orphaned content, not counted.
  - The first draft's "phase 3" came from a string table and was wrong.
- **`OnPhaseBegin` counts from 1**: the phase trails of the staged scene in `docs/dialogue-route.md` read
  1-2-5 and 1-2-3-4-5, which only a 1-based count can produce (wave 3's evidence; a missing "phase 0" in
  one log was weaker).
- **O-23's sneaking test is vanilla's own, but not proven as a way in.** The 11 base-game INFOs that ask
  `IsSneaking` of `PlayerRef` are hellos, idles and persuasion lines, and none is a greeting on activation.
  Whether talking to one's companion while sneaking opens a greeting at all is a game test (methodology 12).

**Readings made while building it**, each reversible:
- **One scene, not two.** A companion's conversation runs through the approach scene's own sixth phase,
  which the stranger phases refuse to a current companion. The verdict, the hold on Rapport's slot, the
  request and the Narrator are all the stranger's own, already built. A second scene would have been a
  second copy of all of them.
- **The companion wheel is "Later." plus three propositions.**
  - "Later." takes the offer's neutral slot: "Name your price for the night" is not a thing to say to
    someone who travels with you.
  - Registers decide nothing for a companion. Every proposition reaches the same answer, decided by their
    own state and their wanting (O-22, B-lite).
- **"Later.", or the wheel left without an answer, spends nothing.** No bond moves, the moment closes, and
  the day's stamp comes down to an hour ahead, the same as after "not now" (O-30). "Not here" and "not now"
  keep the moment open for another place or another hour.
- **O-22's gate for companions without a romance is their top affinity level** (`fAffinityGate`, 1 =
  Infatuation). That is parity with romance, which vanilla ties to that level: the romance's own message is
  CompanionActorScript's `InfatuationRomanticMessage`. MCM tunes it down to Friend.
- **The feeders count only for a companion an adapter claims** (vanilla, Ivy). The engine fallback vouches
  for nothing (C6), and a mod companion's days are not Overture's to count.
- **A companion's jealousy needs a romance, or Rapport's lovers.** This is the companion side of O-29's
  "counts only after they became lovers". The sting is `fJealousySting`, one number with the strangers'
  jealousy. The vulgar's wanting rises, and the mercantile shrug.
- **Ivy's scene counts** (D.1): `Favor_Sex`, once its phase 3 has begun (wave 3; `Favor_Sex_Talk` has no
  way in). It gives the bond Rapport's own 15%. Rapport has no call for an outside scene yet (proposed:
  `RecordExternalScene`), so her scene COUNT is lost. Until then O-27's "a scene together" cannot come from
  her fades, only from ones Rapport played.
- **D.3 acts on the measured phase** (reworked by wave 3, below: anchored at her phase 2). It lifts her
  fade with her `EndSex()`, pauses her scene, and runs Rapport's. It does this only with "A yes starts a scene" on: that
  switch stays off until a player scene is proven, which is how O-20's "still after a player scene is
  proven end to end" holds.

## Microscope wave 3 — the companion module (2026-09-23, night)

Five lenses (Papyrus runtime, records, the verdict and its rules, judgment, Ivy) reviewed 6315326. The
records came out clean: the plugin is byte-identical to the builder, and stranger and companion lines
cannot cross. The code did not. **Fixed the same night, NOT YET RUN IN GAME:**

- **CRITICAL, three lenses: every companion verdict came out "refused".** `Adapter.Refuses` counted
  `IsInScene()`, and the verdict is taken while the companion stands in Overture's own scene. A scene of
  THEIR OWN still refuses: `GetCurrentScene()` is compared with Overture's. CompanionVerdict traces
  both, so the first game test shows it.
- **A moment asked once per recruitment, then never again.** It opened only on an edge of wanting,
  nothing re-armed it, and after a scene wanting stayed over most bars. Now:
  - a moment is OWED when they want it and the last one's cooldown (`fMomentCooldown`, 2 game days) is
    over;
  - it OPENS at the first poll where they are private, the day's stamp is open, and the answer would
    not be a refusal by nature or the romantic's "not now" (methodology 2: an invitation that can only
    be refused is never made);
  - the Narrator hints at it once (DRAFT wording, O-11);
  - "not here" and "not now" keep it past the hour they reopen at.
- **Their affinity levels drained the bond.** Rapport moves a bond up by a(1-b) and down by a(1+b), and
  every crossing counted, so a companion hovering at a threshold slid toward fallen-out without a word.
  Now each positive level counts ONCE, the first time it is reached, as vanilla's own threshold scenes
  fire once (`fThresholdUp` 0.05 → 0.08). Disdain and Hatred are the only falls, once per fall, re-armed
  at Neutral.
- **Wanting (Desire, published to fo4-anatomy) had no meaning worth showing.** It rose for everyone,
  forever. Its contract is now in companions/README.md:
  - it builds only while their own gates are open, and only on a day spent together (following, loaded);
  - it goes to 0 after a scene together and when they stop being the companion;
  - Ivy gets none: she keeps arousal of her own, and anatomy reads hers.
- **The store is fed at day scale**: once a game day, only while together; fights one a day, near the
  player. It used to be every 20 s, a Rapport.log line each time, overwriting the pair's last reason.
- **Their own state counts in full (C2).** Vanilla's `TemporaryAngerLevel` and an affinity below Neutral
  refuse, whatever their romance: `CA_IsRomantic` is never cleared once set. A romance declined for good
  (`CA_IsRomanceableNow` -1) closes the door, so no moment ever opens on "win them over first".
- **Methodology 2's order** in CompanionVerdict: their state, then faithfulness, then their romance or
  affinity, then wanting. A faithful spouse used to hear "not yet" (+0.02, and a promise it could not
  keep). A spoken-for companion's bar rises with faithfulness, as everyone's does.
- **Nothing happened, nothing spent.** "Later.", the wheel left, a "..." fallback, and a refusal no words
  could have changed all leave the day open. Every other end stamps it again, so a reply that ends late
  still spends it.
- **Jealousy.**
  - A companion's reaction is counted in whole scene counts, not float hours that lose precision in an
    old save.
  - It uses the same table as strangers (sting, thrill, and for the vulgar wanting too), and the
    Narrator says it.
  - The strangers' jealousy path now leaves anyone who has EVER been a companion to the module: it only
    moves their count on. A dismissed companion-lover's jealousy is not modelled.
- **The master switch reaches the module**, and **Approach starts the companions quest** if a save has
  it stopped.
- **Ivy (D):**
  - D.1 counts only `Favor_Sex`, and only once her phase 3 has begun. The flag is set before anything
    can yield, because her last phase's end and her scene's end arrive together.
  - D.3 was reworked. It now anchors at her phase 2 (the sex itself, with a 12.5 s timer), not on a clock
    from phase 1. It holds Rapport's slot through the wait and checks again after it. It resumes when
    OUR request is no longer in flight (`InFlightRequest`), with a cap. It asks Rapport's own record
    whether the scene happened (`PairSceneCount`) and puts her fade back before her scene resumes.
    Exactly one of D.1 and Rapport counts every scene, and nothing she wrote for the dark plays in
    daylight.
  - Overture's own yes waits while her fade holds the player. Her ids are validated once per load,
    including that her scene belongs to her quest.
  - `Adapter.Notify` is gone: calling her `FlirtEvent`/`DenyEvent` would move her own irritation, which
    O-24 rules out.
- **Records.**
  - The greetings require `CA_WantsToTalk == 0` live, so their own queued conversation always goes first.
  - The sneaking condition's parameter 3 is -1, as vanilla writes it.
  - Each persona's jealous greeting run now has its own Random End fence. This was an O-33 bug from before
    this module.
  - Two actor values were added: `0x857` for the fall, and `0x858` for the pair scenes seen.
- **Four DRAFT lines rewritten:** a refusal is said for four reasons and a "not now" for two, so each has
  to be true for all of them. The yeses now promise no walk to a door.

**Corrected by the wave** (the section above now says so):
- `Favor_Sex_Talk` is not a way in. The "seven INFOs" were its own lines jumping within it, and nothing
  in her plugin or any of 1,046 installed plugins starts it.
- `OnPhaseBegin` counting from 1 rests on the phase trails in `docs/dialogue-route.md` (1-2-5,
  1-2-3-4-5), not on a missing "phase 0".

**Readings of the wave** (reversible, recorded here):
- **Available companions count as companions.** Vanilla adds `HasBeenCompanionFaction` when a companion
  becomes AVAILABLE (`SetAvailableToBeCompanion`: Piper, Preston after Concord and the rest), not at
  recruitment. So they never get the stranger approach, and they get the companion module once
  recruited. That is wider than O-21's words, and conservative: companion characters are the game's
  most-voiced people. The code comments that said "on recruitment" were wrong and are corrected.
- **Jealousy of a dismissed companion-lover is not modelled.** The module follows only the current one.
- **For you (the owner's poll):**
  - the O-23 way in: a prompt on the companion, a hotkey, or sneaking;
  - whether a companion's own romance makes you lovers to the world (O-27);
  - "Later." on the negative slot;
  - the bond's bar in a companion's yes.

## O-35 to O-38 — After the third microscope pass (owner poll, 2026-09-23 night)

| # | question | answer |
| --- | --- | --- |
| O-35 | how the player starts a companion's conversation (O-23) | **a prompt on the companion** (recommended): "Ask for a moment" beside their own Talk. It replaces the sneak-and-talk the first build tried, which was unproven (vanilla never greets on a sneaking E, and it may pickpocket) and which stealth players would have met every day |
| O-36 | does a companion's OWN romance make you lovers to the world (O-27) | **yes** (recommended): vanilla's romance success or Ivy's love flag counts as O-27's bond-and-scene does, so Chemistry treats them as spoken for |
| O-37 | where "Later." sits on the companion's wheel | **the neutral slot, as built** (recommended): the stranger wheel's layout, so the player learns one wheel |
| O-38 | does the bond also gate a companion's yes | **no** (recommended): their own gates and their wanting decide. The bond still refuses at fallen-out |

**Built the same night, NOT YET RUN IN GAME:**
- **O-35:** a perk, `OvertureAskPerk` (`0x859`), given to the player on every load.
  - It is an Activate entry point that adds the choice "Ask for a moment", transcribed field for field from
    vanilla's own (CC_PetDogs_PetPerk's "Pet"; the fragment layout also read on RoboticsExpert01 and
    MisterSandman01).
  - It shows only on the current companion, and only when a conversation could open: vouched (the Moment
    value 1 or more), the day's stamp open, their own conversation not waiting, not in combat, Overture on.
  - Its fragment (`Overture:Fragments:AskPerk`) marks them ASKED (the Moment value 3) and activates them
    by default processing. The greeting's second run needs ASKED, so the verified O-7 mechanism opens the
    conversation.
  - The choice sits BESIDE their Talk and never replaces it, which keeps C1's spirit.
- **O-36:** Feeders asks Rapport for lovers as soon as their own romance is done. Rapport refuses and ends
  it at a falling-out (O-28). A reading made while building it: their own story ending (Ivy's breakup)
  does not end it here, because the falling-out rule stays the one way out.
- O-37 and O-38 needed nothing: they are what was built.

**The O-26 table**, owed since the morning, went to the owner with this report for review.

## O-39 — The review: everything approved except the vulgar lines (owner, 2026-09-24)

The owner reviewed the O-26 persona table, the two wordings, and the 62 draft lines (26 companion and 36
stranger), and answered: **"i approve all and vulgar has your usual problems - its not vulgar at all,
where is obsense words where is abuse and naughty shit?"**

| item | answer |
| --- | --- |
| O-26 persona pins | **approved as drafted**: romantic Piper, Preston, Curie; vulgar Cait, Hancock (Ivy already, R-15); reticent Danse, Deacon, X6-88, Longfellow; mercantile MacCready, Gage. Rapport pins them |
| "Ask for a moment" (O-35's prompt) | **approved** |
| Moments' Narrator hint, "{second} keeps glancing your way, like there's something on {their} mind." | **approved** |
| the 62 draft lines | **approved, except the vulgar persona's 11** (O-40) |
| the lover and jealous greetings' contractions (the rest of the bank has none: 0 of 128) | **kept**. A reading: "approve all" covered the lines as they were shown, contractions included |

## O-40 — The vulgar persona swears, degrades and gets filthy (owner poll, 2026-09-24)

O-6's rule ("it names something") is the floor, and the second time drafts only met the floor, the owner
sent them back. **The test for every vulgar line now: it swears, it insults or degrades the one it talks
to, and it says something specifically dirty.** A line missing one of the three needs a reason.
Consensual throughout: the degradation is dirty talk from someone who wants it.

| # | question | answer |
| --- | --- | --- |
| O-40a | the 11 rewritten drafts (6 voiced stranger lines, 5 companion subtitles) | **record them** (recommended) |
| O-40b | the 32 older vulgar lines O-6 approved: only 7 swear, and none insults the player | **rewrite all 32** (recommended), shown to the owner before anything is recorded |
| O-40c | male and female versions, so the persona can say cock, pussy and tits | **yes** (recommended): each version is shown only to the speakers (and players) it fits |

**Why O-40c needed a question.** Every bank line is voiced in three female and three male voice types, and
the player may be either sex, so a line with no condition has to fit anyone. That is why the drafts
stayed with fuck, slut, whore, ass and mouth. It also exposed a defect in the approved bank:
`ov_vulgar_greet_01`, "You going to keep staring at my tits, or say something?", is RECORDED in the three
male voices too. The poll said male settlers speak it, and that was wrong. The plugin uses none of the
bank's 24 `greeting`, `farewell` and `returning` lines (the voice registry names 0 INFOs for them), so the
line has never played in game. Corrected to the owner the same night.

**Measured before the rewrite:** of the persona's 32 approved lines, 7 contain an obscene word, and the
only insults are "Completely useless" and "that desperate look".

**Applied the same night (O-40b and O-40c).** The owner approved the 74-line draft: "Yeah I agree".
- **The lines:**
  - the 32 older lines, rewritten to O-40's rule;
  - 32 new stranger lines, a female and a male version in each of the persona's 16 cells the plugin
    speaks: stages 1 and 2 five cells each, stage 3's five verdicts, and the jealous greeting;
  - 10 companion answers, a female and a male version for each verdict.
- **Voice constraints:** a gendered line is recorded only in its own sex's three voices. Voiced lines keep
  the bank's no-contraction style, with no hyphen, compound or digit (the STT gate).
- **The plugin** went from 393 INFOs to 491. 98 are new:
  - 10 at stage 1 and 10 at stage 2;
  - 46 at stage 3, where O-31's lover sets repeat each answer in every register, and a refusal seven times;
  - 30 companion answers and 2 jealous greetings.
- **Nothing existing moved:** none removed, and no existing id moved, so every voice file keeps its name.
  50 existing INFOs changed text: the 26 rewritten lines the plugin speaks, repeated across branches.
- **Deploy:** the new INFOs mean NEW voice files, which need the owner's Vortex Deploy.
- **Still unused:** the 6 `greeting`, `farewell` and `returning` lines are rewritten and recorded, and the
  plugin still does not use them.
- **Builder:** O-40c's support is `tools/make_overture_esp.py` `sex_conditions` / `variant_ids` /
  `fenced_order`, checked by `tools/check_gendered.py`. That check caught one builder bug before
  anything shipped: the jealous greetings' cap counted gendered lines against the plain range.
- **Recording:** 288 takes, 24,084 characters.
  - 286 matched their words on the first pass: 284 on eleven_v3, and 2 needed eleven_multilingual_v2.
  - The other 2 failed all 6 attempts: MaleBoston and MaleRough on `ov_vulgar_offer_miss_m1`.
- **One word changed after the owner's OK, for that reason.** "...your lips wrapped round my cock" became
  "...wrapped AROUND my cock". The meaning is the same. The male voices say "around": a diagnostic take
  transcribed v3 as "around", and only v2 managed "round", once. The line's three male takes were all
  re-recorded on the new words, verbatim first time.

## O-41 — Any companion on the game's framework gets the full module (owner poll, 2026-09-24)

The owner asked for an audit: is the companion module compatible with any custom companion, not
only the ones written for? "we made SPECIFIC code exactly for ivy bc its my favourite but we wont
make it for all custom companions in the world obviously". Six sonnet gatherers, the owner's install.

**What the audit found:**
- **Safe with anything, verified.**
  - Overture.esp has one master, Fallout4.esm, and no record names a companion.
  - Ivy is reached only by string (`CastAs`, `CallFunction`) behind `IsPluginInstalled`, so Overture
    builds and runs without her.
  - Every property read is guarded against None.
- **But inert for every custom companion.** Adapters are asked Ivy, then vanilla (official masters
  only), then the engine fallback. On the fallback:
  - affinity is unknown and there is no romance, so the gate is always "not won";
  - the player's companion option needs an adapter's vouch, and moments never open;
  - they are never counted.
  - Heather, Dr Cabbage, Leer, Frost and Hosea, all on this install, got nothing at all.
- **The reads are standard.** Everything the vanilla adapter reads is the framework's own
  bookkeeping (CA_Affinity through ModAffinity, CA_IsRomantic, CA_WantsToTalk,
  CA_IsRomanceableNow, TemporaryAngerLevel), which any companion on CompanionActorScript keeps.

| # | question | the owner's answer |
| --- | --- | --- |
| O-41 | what custom companions on the framework get | **full, like vanilla ones** (not the recommended "reads + player may ask, no moments of ours") |
| O-41b | measure the dismissed-companion risk (a companion with its own follower system reached by the stranger approach) | **yes, measure it** (recommended) |

**Built:**
- `VanillaAdapter.Claims` is any actor carrying CompanionActorScript. `KindOf` says "vanilla" or
  "framework" for the traces.
- This REVERSES the design review of 2026-09-23, which kept mod companions out for fear of
  doubling their own content. The owner chose the content.
- **Ivy never falls through.** If her adapter turns itself off (an update moved one of her forms),
  `IvyAdapter.IsHers` still knows her by plugin and NPC id, and the Registry gives her the engine
  fallback, which opens nothing.
- A companion with a system of its own beyond the framework still needs its own adapter. That is
  the Ivy model, and one written only for a favourite.
- **Not covered:** a companion NOT on CompanionActorScript (a follower system of its own) is still
  inert. Several simultaneous followers (Amazing Follower Tweaks, installed here) see only the
  game's Companion slot; the rest are ignored, which is safe.

**O-41b, measured (the same day).** Eight custom companions on this install were read from their
plugins:
- **All eight are on the game's follower system.** Every one's quests borrow the vanilla Followers quest
  (000289E4, external aliases or scripts).
- **All but Heather list both vanilla companion factions on their own record:** Dr Cabbage, VP25,
  Leer, Frost, Hosea, Audrey, Birdie, Toby and Peterson, at rank -1, so FollowersScript manages them.
  - Heather lists her own hired and dismissed factions. Her core quest borrows the Followers quest, so
    recruitment should still add the vanilla ones at runtime. UNVERIFIED: one in-game check,
    `GetInFaction` 000A1B85 on her after recruiting.
- **The exposure is before recruitment only.** A custom companion not yet met can get the stranger
  approach once a game day, like any quest NPC.
  - Overture's dialogue quest runs at priority 100, above most of their intro greetings: Heather 55-56,
    Frost 45-80, Audrey 30-95; Birdie ties at 100.
  - Once recruited, the game adds HasBeenCompanionFaction and the stranger path is closed for good.
    Nothing to fix now.
- No installed companion with a follower system of its own outside FollowersScript was found.

## O-42 — Amazing Follower Tweaks: every follower is a companion (owner, 2026-09-24)

The owner: "how hard would be make compatible with aft+ multi companion system?", then "u can go
through all of points". Ivy's `AFT_Plus_Ivy.esp` forwards her travel packages and scenes into vanilla
quests and AFT's interjections, and touches no follower slot. The owner: "ivy for ex sit always in slot
1 bc its crucial for her brain and her quests".

**Read from AFT 1.23's own source** (`AmazingFollowerTweaks - Main.ba2` ships it):
- **The faction:** AFT puts EVERY follower in CurrentCompanionFaction on recruit and takes it off
  on dismissal (TweakDFScript SetCompanion / DismissCompanion).
- **The slot:** it rotates the follower system's Companion alias among them every 15 seconds
  (`RotateCompanion`), unless the player locks it. That lock is how Ivy stays in slot 1.
- **The record:** `ActiveCompanions` holds everyone who has EVER been a companion. AFT's own
  comment: never cleaned.

**The bug this found:** the module read the Companion alias every 20 s and took a change for a
dismissal. So with two AFT followers, each one's wanting was wiped several times a minute, and no
moment could ever open.

**Built:**
1. `Registry.CurrentAll()`: ActiveCompanions filtered by CurrentCompanionFaction, plus the alias.
   This uses the game's own collection and faction, with no dependency on AFT. Vanilla: one actor.
   `Current()` stays the alias, for the dev report only.
2. Moments watches every current companion. A companion leaves only on dismissal. Each one keeps
   their own owed flag, window, cooldown and combat, in arrays with new names, so an old save's
   single-companion variables are simply dropped.
3. ONE moment open at a time: the others stay owed.
4. **Fellow companions are not onlookers** (my call, stated to the owner, reversible). Those within
   Rapport's observer radius (900) come back off its count. Otherwise no companion could ever be
   alone with the player while others follow.
- The dialogue records needed nothing. Their conditions test CurrentCompanionFaction on the speaker,
  and AFT keeps that on all its followers.
- **Not covered:** jealousy BETWEEN travelling companions who are both lovers. A game test with AFT
  and two followers is the owner's.
- **Review (sonnet), same day.** No array, save or threading defect was found. Three findings:
  - **Fellow radius:** a copy of Rapport's observerRadius. It is now documented as a copy, and dead
    companions are no longer subtracted.
  - **The dev report** now uses `Moments.Watching()`, so the id it prints and ForceMoment's numbers
    are the same actor's.
  - **"Vanilla never removes CurrentCompanionFaction on dismissal": REFUTED from the records.**
    Fallout4.esm's Followers quest applies the faction as an ALIAS faction (ALFC 00023C01 on
    Companion and DogmeatCompanion), so clearing the alias takes it off. AFT's override of that
    quest carries no alias factions at all and manages the faction by script on every follower, so
    its rotation cannot strip it.

## O-43 — Everyone with a human voice is heard, in the nearest voice we have (owner poll, 2026-09-25)

The owner tried Overture on Mayor McDonough: "there wasnt any lipsync or voices. Neither player or major.
Only subtitles." It was working as designed. The player's lines are text (O-2/O-3), and the Mayor's
unique voice type had no file (O-5). The owner's answer, by poll: "Use our vocal embeddings". They
funded this month's ElevenLabs budget this way:

- **Borrowing, 0 characters.** A dialogue line whose speaker's own voice type has no file is looked up
  again in the nearest same-sex voice Overture ships, measured by fo4-rapport's speaker fingerprints.
  The Mayor's nearest is MaleRough (0.423).
  - This lives in Rapport, as an engine hook (fo4-rapport `src/DialogueVoice.*`), on the one place a
    response's voice file is named.
  - It applies only to plugins listed under voices.json "dialogue" (Overture.esp), and only when the
    file is missing. Vanilla lines, every other mod's lines, and a line whose own file exists are never
    touched.
  - The map is `scripts/voice-dialogue-map.py`. 483 voice types borrow. 135 stay silent, children
    always among them: the same hard rules as the bark map, taken from it.
  - The SetOverrideVoiceType trick Rapport's barks use cannot work here. Held through a conversation,
    it would send the speaker's own vanilla lines to the wrong folder.
- **Five more voices.** The bank is rendered in the five voices most unique voices borrow today:
  MaleGhoul, MaleOld, RaiderMale02, FemaleGhoul and DLC03TrapperMale01 (31/29/29/20/19 voice types).
  That is 860 renders, 51k characters.
- **The player stays text** (O-2/O-3).
- UNVERIFIED in game: that the redirected path plays. The first line with the Mayor settles it. Rapport.log
  says "dialogue voice: ... speaks dialogue lines as MaleRough".

## O-44 — "Not my type": orientation is a hard line, said in character (owner poll, 2026-09-25)

Rapport's R-27 gives every NPC an orientation: straight 70%, bi 20%, gay 10%, derived like a persona.
Romanceable companions are playersexual. Overture's side:
- **A sixth verdict, "not my type".** It is decided first, because no bond, room or moment changes it.
  It costs nothing, and the Narrator says "you're not {their} type. No words and no time will change
  that."
- **The player learns it by asking.** Flirts still land, and nothing is said before the question.
- **Eight lines,** one per persona and player sex (`outcome: nottype`, `player_gender`), in all six core
  voices. The owner approved them as written, 2026-09-25.
- **Companions:** one who is not into the player never opens a moment. If the player asks anyway, it is
  a plain refusal, because the companion wheel has no set for this.

## O-45 — The player speaks, in two designed voices (owner poll, 2026-09-25)

This supersedes the voice half of O-2/O-3: the player's lines stay the menu's text AND are now spoken.
- **The test that made it possible (2026-09-25).** A placeholder file on a player INFO played through XDI.
  The engine builds a path for a player line (`PlayerVoiceMale01\00000902_1.wav`); XDI does not block the
  audio. Its XDI_AllowPlayerVoice keyword is still unused.
- **The voices are DESIGNED, never a clone.** The owner asked about a "slightly different" clone of the
  protagonists' actors. It was declined: a detuned clone is still built from the actors' voices without their
  consent (ElevenLabs terms; Nexus removes such mods). The two voices come from text descriptions only. The
  owner picked by ear (V-9): F3 (early thirties, warm, slightly husky, composed, a dry edge) and M3 (early
  thirties, calm baritone with a rough edge, an ex-soldier).
- **The lines:** `voice/player-lines.json`, 10 texts covering 12 player INFOs. The 4 "linger" options are
  wordless. Rendered in PlayerVoiceFemale01 and PlayerVoiceMale01 only, with lip sync. 700 characters.
- **Kept apart in fo4-rapport.** The two types are flagged `player`: they render only when named, and only
  the player bank. They are never Rapport's own voices and never a borrowing target (R-11: the player never
  barks).
- A text changed in player-prompts.json or companion-lines.json must change in player-lines.json too, or that
  line goes silent again.

## O-46 — Five versions of every player option (owner, 2026-09-25)

The owner: "why i have always the same propositions lines?" Each of the 12 player options now has 5 versions:
the old line plus four new ones, all approved by the owner.
- **One roll per conversation.** Approach.Opening sets OverturePlayerVariant (GLOB 0x84D) to 0-4 before the
  first wheel opens. Every version is an INFO gated on "variant == k", so exactly one passes. The old line is
  version 0 and keeps its id and its voice file.
- **Layout:** the 48 new INFOs sit in 0x90C-0x93B, at + ((stage-1)*4 + slot)*4 + (v-1).
- **A version keeps its option's job,** because NPC answers are written against it: offer is a gift or caps,
  stage-2 charm is "coming by", stage-3 offer is a price.
  - The blunt versions name DIFFERENT acts, positions and places (the owner: "why all blunt about the
    wall?").
  - So the one NPC answer that quoted the wall (0xA51, ov_vulgar_blunt_land_02) now reads "Right here?
    Good. ...". It was re-voiced in all 11 voices.
- **Voiced** in both player voices (O-45): 36 new spoken lines, 72 files, with lip sync. The linger versions
  stay wordless menu actions.
- UNVERIFIED in game: that the menu shows the rolled version. The Papyrus trace line "player lines vN" says
  which version was rolled.

## O-47 — Companions speak their Overture lines, in a borrowed voice (owner poll, 2026-09-25)

A sweep against the approaches the owner has proven in game found one line family still on the old way:
the 36 companion lines were subtitle-only, "by design", from before O-43's borrowing existed. The owner
chose to voice them.
- They are rendered in all 11 voices: 341 renders, 16k characters, each transcribed back and checked.
- Each companion borrows the nearest same-sex voice by fingerprint: Piper FemaleRough, Cait FemaleGhoul,
  Hancock RaiderMale02, Danse and Preston MaleOld, MacCready MaleEvenToned, X6-88, Deacon and Gage
  MaleRough, Ivy FemaleEvenToned (the owner's override).
- Their vanilla lines keep their own actor. Only Overture's lines borrow, and only when the companion's
  own voice type has no file (O-43).
- stage-voice.py now banks the companion lines like any other: 96 INFOs, 891 files, with lip sync.

## O-48 — A companion's orientation refusal is explained by the Narrator (owner poll, 2026-09-25)

A companion who is not into the player's sex turns them down with the plain refusal of the companion lane,
not an ordinary NPC's "not my type" line. The owner chose that the Narrator gives the reason, so the player
knows it is not bond or mood and does not keep asking. This is what the code already does: `Decide` leaves
`WHY_NOT_TYPE`, and `TalkLine` → `WhyNot` narrates "{second} turned you down - you're not {their} type."
A companion like that never asks for a moment either (`CompanionOpenable`).

Rapport now refuses such a pair at its own scene request too (Rapport R-27, "Enforced at the door"), so a
scene cannot start by any addon route even if a check here were missed.

## O-49 — Ivy stays on her own route: no "Ask for a moment" (owner poll, 2026-09-25)

The owner expected "Ask for a moment" on Ivy and saw only her own prompt ("E) COMMAND"). That is by design:
`IvyAdapter.OpensMoments` is False (O-19 D, O-41), so the perk's condition (Moment value 1 or more) never
holds for her. Asked whether to change it (both routes / ask only / only her own), the owner chose
**only her own route**:
- Ivy's intimacy goes through her own dialogue: "Let's make love." (INFO 010059B8) starts her Favor: Sex scene.
  Overture turns its fade into an animated Rapport scene (D.3; `bIvyFade:Ivy`, with "A yes starts a scene"
  on).
- Her Overture companion lines, voiced in O-47 with FemaleEvenToned, stay unreachable. They are kept in the
  bank, not deleted, in case the owner reopens this.

Found along the way, fixed in 8e23ab7: the gate log in Moments only spoke when the Moment value CHANGED,
so a companion refused from 0 logged nothing. It now logs every companion's first answer and every
change, and names the adapter when someone becomes a companion.

## O-50 — "A yes starts a scene" is ON by default (owner, 2026-09-26)

A Nexus player (hibashehadeh) reported that asking a companion for a moment "does nothing". One reading of
that report is the default: with `bScenes:Switches` off, a yes only records markers. Asked about the default,
the owner answered: **"ofc always on"**, and shipped a hotfix (0.1.2).
- The MCM default (`SWITCHES` in `overture_stages.py`, hence `settings.ini`) and the script's own fallback
  (`Approach.ScenesOn`) are both true.
- Existing saves: MCM keeps a player's value in `MCM\Settings\Overture.ini`, which Rapport's reader tries
  before the shipped `settings.ini`. A player who never touched the switch gets ON after updating. One who
  set it keeps their value, OFF included. MCM settings are per install, not per save.
- This supersedes the earlier "off until a player scene is proven end to end" (methodology stage 4).

## O-51 — Heather: romance only, through an adapter of her own (owner poll, 2026-09-26)

alasdairn (Discord) reported that Heather never gets "you and Heather are a couple now" while other
companions do. The cause: O-41 listed Heather among the companions "on the game's own framework", and
she is not. Her actor script, `llama_:llama_HeatherActorScript`, extends `Actor`, not
`CompanionActorScript`, so `VanillaAdapter.Claims` never held for her and she fell through to the engine
fallback, which reports no romance. She keeps her own affinity points and her own quests (291 scripts in
her archive, v2.7). The one thing she shares with the framework is its romance flag: the relationship
stage of her core quest runs `HeatherActor.SetValue(Ca_isRomantic, 1.0)`, "added in v2.4 for
compatibility with various other mods" (her source, shipped in her BA2).

Asked what Overture should give her (romance only / full like vanilla / leave her out), the owner chose
**romance only**:
- `HeatherAdapter` claims her by her plugin's NPC (00AB33, validated with her core quest 00C9BA and
  its script once per load) and reads `CA_IsRomantic` on her actor.
- Romanced, she becomes the player's lover to the world through the path every companion takes
  (`Feeders.OwnRomance`): the Narrator's line, Chemistry's "spoken for", Rapport's lovers. A lover's
  jealousy (O-29) applies to her as to anyone.
- No moments and no "Ask for a moment": her voiced content is hers, as Ivy's is (O-49). Her affinity
  is not mapped (`KnowsAffinity` False).
- O-41's list is corrected here: Heather was never on the framework. The other mod companions it
  names (Dr Cabbage, Leer, Frost, Hosea) are unchecked.

## O-52 — "Follow me": the full version, bounded by place (owner poll, 2026-09-27)

A Nexus player (ItzJustAlvin) asked for a way to have NPCs follow you, "bc not all npcs will go to private
areas by default". O-13's "not here" follow was settled but never built. The owner chose the full version,
with one condition: "think about immersive bc such functionality in old analogue mods was completely dumb
and they could go with you like on the opposite of the map".
- **Both ways in**: someone who answers "not here" (would have said yes, but too many are watching) follows
  you; and a "Follow me" line can be asked of anyone warm enough, before any yes.
- **Leash = their own place**: they go anywhere inside the location they are in (a town or settlement and
  its buildings), never out of it; at its edge they stop ("This is as far as I go") and go back. In the
  open, where there is no location, a short radius (about 60 m). Fast travel or leaving the area: they
  stay behind.
- **Patience = two game hours** (about 6 real minutes at timescale 20). Then they give up and walk back
  to what they were doing. The player running off, or a fight, ends it at once.
- **Arrival**: once somewhere private (Rapport's own crowd rule), they stop and speak first, and the
  conversation opens at the proposition, as the "not here" invitation already does (O-30).
- **Voiced**: every new line goes through the voice pipeline (transcribed back, checked word for word).
  The character count and cost are shown to the owner before anything is spent.
- **Amended the same day: "Follow me" is asked beside Talk, not on the wheel.** Every stage's wheel fills
  all four slots with the registers (O-4), and XDI adds none: its DLL only reads and presents the engine's
  options (GetDialogueOptions / SelectDialogueOption), and its Papyrus API has no way to add one. So the
  owner chose an extra choice on the NPC's activation prompt, the "Ask for a moment" mechanism (O-35).
  It shows only for someone warm (landed before, or invited). The player says the line, and the NPC
  answers in their own voice and follows if willing.
- **Moved again in 0.1.4 (O-53): onto Overture's menu.** The prompt now carries one choice, "Overture",
  and its conversation begins with a menu that has room for Follow me.

## O-53 — Overture opens by its own key; R opens a menu (owner, 2026-09-28 and 2026-09-30)

alasdairn found that a plain Talk on a quest NPC opened Overture instead of their quest: the greeting
runs at priority 100, above most quest greetings, and it also opened on NPCs who had not noticed the
player yet. The owner: "we will do it at wednesday". This retires O-7's "no hotkey".
- **Plain E is always theirs.** Every stranger greeting (the plain one, the lovers', the jealous ones)
  now also needs OvertureTryUntil > GameDaysPassed, a stamp the prompt's "Overture" choice writes, OR a
  running invitation (O-30: "not now", "not here", a Follow me arrival), which still opens on E.
- **R = "Overture"**, a perk choice beside Talk (OvertureTryPerk 0x944, AskPerk's shape, the stranger
  greeting's own gates). It stamps them for about half a game hour and activates them.
- **R opens a menu, not two prompt choices.** The first plan put "Try your luck" beside "Follow me" on
  the prompt, and whether the prompt shows two extra choices was never measured. Asked, the owner chose:
  "lets make R that go to dialogue which has try your luck and follow me". The scene's new first phase
  (Menu, for a conversation that carries the stamp) offers Try your luck (on to the stages), Follow me
  (warm people only; the answer is decided by Follow.Willing as the conversation opens, in the persona's
  own recorded lines), Later. (closes) and Just talk (HandBack's re-greet: their own dialogue). Ending on
  the menu costs no day stamp and says nothing through the Narrator. The "Follow me" perk is taken back
  from older saves.
- **Not asleep.** GetSleeping (condition function 49, == 0; measured on Fallout4.esm, where raider idle
  lines test == 0 and MisterSandman01 == 3; 175 is IsPCSleeping) on every greeting and both perks.
- **Found on the way: "Ask for a moment" never opened for any companion.** The fragment activated them
  with Activate(player, True), default processing only, and got a bare hello (owner and alasdairn,
  2026-09-28: "R just does nothing", "every companion"). The only scripted activation ever seen to open
  a greeting flagged Requires Player Activation is Activate(player, False), F4MCP's talk verb, which is how
  O-7 was verified. Both Ask and the new "Overture" use False.
- **Not a change: the 0x08 flag.** A general-mods measurement said Overture's greetings lack Requires
  Player Activation. The shipped 0.1.3 ESP has it on every greeting (0x831 = 0x08, the rest 0x0A/0x2A).
- **AFT's Nora.** AFT's spouse joins CurrentCompanionFaction and HasBeenCompanionFaction only at the end
  of its vault-exit scene (TweakCOMSpouseScript.ExitVaultReactionFinished, SetCompanion). Before that she
  is a stranger to every framework, so she met the stranger's approach. With O-53 she gets it only when
  the player picks "Overture" on her.
- **Heather** has no R by design (O-51).


## O-54 — Every perk fragment was one byte long; none ever ran (fix, 2026-10-01)

Daergil (Nexus, log attached), MrN79 (Nexus, Xbox controller: "X does nothing") and lordgmlp (Discord)
reported the same thing on 0.1.4: R / X "Overture" shows on the prompt and does nothing, and "Ask for a
moment" does nothing on companions.
- **The log, not a theory.** Daergil's Papyrus log has Overture's companion vouching ("'Ask for a moment'
  is offered") but not one "the player chose Overture on" or "the player asked ... for a moment" line.
  Both are the first thing the fragment's function does, so the fragment never ran. No Overture binding
  error either: it failed silently.
- **The diff (rule #3).** Against three vanilla perk fragments (RoboticsExpert01 0004D889,
  MisterSandman01 0004B258, CC_PetDogs_PetPerk), each fragment entry is u16 index, int16 0, byte 1, then
  the script name and the function name. `perk_vmad` wrote an extra int8 0 before the 1, so the engine
  read every name one byte off. Fixed in tools/overture_stages.py; the rebuilt AskPerk 0x859, TryPerk
  0x944 and FollowPerk 0x942 now match vanilla's shape byte for byte. Form ids unchanged (763 records).
- **This explains every "does nothing" since 0.1.2**: "Ask for a moment" (0.1.2), the prompt's "Follow
  me" (0.1.3), "Overture" (0.1.4). O-53's "Found on the way" bullet is half wrong. Activate(True) vs
  False may still matter, but it was never what broke Ask: the fragment never reached Activate at all.
  The bare hello the owner saw was the prompt's plain default activation.
- Not yet run in the game: 0.1.5 ships it, and the testers' next log is the proof (the "chose Overture" line).

## O-55 — A silent player option carries its prompt as its words (fix, 2026-10-01)

azurestrand (Discord, 0.1.5): R opens the menu, but it holds only "2 Something else" and "3 Later" --
"Try your luck" is missing, and Follow me (not warm yet, by design).
- **XDI's menu, decompiled** (DialogueMenu.swf from XDI - Main.ba2, JPEXS): it builds each option from
  the player INFO's RESPONSE text (NAM1), not the prompt, and skips an option whose response is ""
  (`if (response != "" && enabled)`), keeping the others' numbers. The "2" and "3" in the report are
  exactly that, and so is "Something else." (the RESPONSE of the prompt "Just talk").
- **17 player lines had an empty NAM1**: "Try your luck", all ten Linger versions, and the five "take
  their hand" touches (including the companion wheel's 0x86B). So no XDI player has EVER seen Linger,
  which is the reticent persona's only landing register. The 09-24 run "chose" linger through F4MCP,
  which picks by index and never sees the list. An F4MCP pick is not evidence that an option is visible.
- **Fix:** `make_overture_esp.line` gives a player line with no words its prompt as NAM1. The rebuilt
  ESP differs from 0.1.5 in exactly those 17 INFOs. Voice staging is unchanged (5,387 files): the new
  texts match no recording, so they stay silent. In-game effect: the subtitle shows the stage direction
  while the silent line plays.
- Vanilla's 1,853 wordless player lines carry NO NAM1 at all. By XDI's code (read, not run), it hides those too.

## O-56 — The perk choices need the person alive (fix, 2026-10-02)

alasdairn (0.1.6): "I get the Overture command on corpses". The perks' conditions tested a person
(ActorTypeNPC, not a child, awake...) but never whether they were alive. GetDead (function 46) == 0 is now on
OvertureTryPerk 0x944 and OvertureAskPerk 0x859, measured on vanilla Intimidation01, an Add Activate Choice
perk whose tab ends with exactly that condition. The greetings need no such condition: the dead do not talk.
Only those two records differ from 0.1.6.

## O-57 — A conversation that never really happened costs no day (fix, 2026-10-03)

From fo4-mcp's first full in-game run (AE, 0.1.7; section 8 all PASS, stage 1 30/32 PASS):
- **A menu left with no pick is ended on the menu.** `Conversation.menu` records that the Overture stamp
  was running as it opened; EndedOnMenu now also covers outcome 0 on such a conversation, so escaping the
  menu (or the NPC walking off) reopens the day in an hour, like "Later.".
- **An end inside OnBegin no longer stamps the day.** Prepare yields, and the scene can end inside it
  (04:34:31 logged "ended" before "opened"); OnBegin now returns before Stamp when `_current` is no longer
  its conversation.
- **`approach status` prints the greeting's own gates** (the GameDaysPassed global it compares to, the R
  stamp, sleep/sit, HasBeenCompanion, the opening gate, whether the approach scene plays, the alias holder,
  the player's own scene). In the run the stranger greeting stopped opening for EVERY NPC after ~04:41
  until a reload, with every gate the old status printed clean; not explained yet. The next repro names it.
- Settled by the run, not changes: an audience changes only Blunt (the intimate register) at stage 1 --
  Offer/Charm/Linger land or miss the same in public; Blunt at a non-vulgar in private is "offend"
  (outcome 3, a small bond cost) by design; the NPC faces the player during the wheel.

## O-58 — A scripted talk is never a pickpocket (fix, 2026-10-06)

azurestrand: "the overture button at long range against hostiles doesn't do overture. It does pickpocket
... if sneaking". Both scripted talks (Approach.TryYourLuck, the R perk and the debug "Approach - real" key;
Moments.Ask) end in Activate(player, False), the engine's plain activation: while the player sneaks that is a
pickpocket, and a scripted Activate has no reach limit. A hostile or fighting NPC never gets Overture's
greeting, so the activation was all that happened. Approach.CannotTalk now refuses first: sneaking (with a
"stand up first" notification), hostile or in combat, or farther than TALK_REACH (350 units, past the
activation prompt's ~150). Moments.Ask asks the same. Only Approach.pex and Moments.pex change.

## O-59 — Stage 4 proven; with scenes off a yes does not wait on Rapport (2026-10-07)

- **Stage 4 proven in game** (fo4-mcp, AE, 0.1.9, Cathy): a forced yes became Rapport request 2 (queued
  behind a Chemistry scene), AAF played a tender scene with the player, it ended on its own in ~209 s,
  watchers looked and none walked in, the Narrator's first-time line came, and saidYes, bond 0.15 and the
  pair's scene count held across a save and reload. With scenes off a real yes records saidYes and asks
  Rapport for nothing.
- **Fix:** Decide's last gate (hold the slot, then "not now" if Rapport is busy or cannot run the scene)
  now applies only when "A yes starts a scene" is on. With it off nothing is asked of Rapport, and run 2
  was refused "not now - Rapport is busy" for an autonomy scene elsewhere.
- **Found, not ours:** the player stayed first person when Rapport moved the scene to its own marker
  (AAF switches the view itself on its own spot): Rapport's, with the owner's free-camera request.
- **The 10-03 "greeting stops for everyone" block, explained:** the player was held in vanilla
  JohnGreetScene (000180EC, the Diamond City barber); a player inside another scene cannot enter
  Overture's player-dialogue scene, so the NPC's own greeting wins. Scene.Stop() frees it (it re-attaches
  while the player stands in the salon). `approach status` prints playerScene= for exactly this.

## O-60 — Servitrons always say yes (owner, 2026-10-08)

Owner, through Anatomy-specialist: "our robots should always love to have sex". Polled: straight to yes
(no flirting stages, anywhere, any time, no once-a-day), the VULGAR persona, a borrowed human voice for now
("in future we will add proper robotic voiceover").
- **Who:** a Servitron (Servitron.esm 0xF99 race, a SOFT dependency) is a robot -- ActorTypeRobot, never
  ActorTypeNPC -- and her base NPC is always flagged male. Overture:Servitrons (a new script on the
  dialogue quest) scans robots within 4096 units every 5 s and writes her role into the new actor value
  OvertureServitron (0x870): 1 a woman (AAF_GenderOverride_Female), 2 a man (..._Male), 0 no genitals
  (AAF_ActorBlocked) or not a Servitron. Anatomy puts exactly one of those keywords on the actor on its
  arousal tick; none yet = skipped. Without Servitron.esm nothing runs.
- **Plugin:** every "a human" gate on the R perk and the stranger greetings is now "a human OR a marked
  Servitron" (ActorTypeNPC, not a teammate, never a companion -- each one OR group), so a Servitron
  follower takes the stranger's path; the companion greeting, the companion phase and "Ask for a moment"
  exclude her. at_proposition() includes her, not_at_proposition() excludes her: R -> menu -> Try your
  luck opens stage 3. A SPEAKER's male/female line version is (her sex OR a Servitron of that role) AND
  not a Servitron of the other role, so a female-role Servitron speaks the female lines.
- **Script:** Approach.IsServitron; PersonaIndex = 2 (vulgar); Attracted, OpensAtProposition true;
  Decide returns ACCEPT first (holding the slot when scenes are on; the yes's retry waits out a busy
  Rapport); Stamp and the menu-end day are skipped (no once a day); IsCompanionTalk false.
- **Voice:** RobotAssaultron has no Overture recordings; Rapport lends a human voice (asked to pick it by
  her role, not the male flag). Robot-voiced lines come later.

## O-61 - Ivy's fade never comes back after her scene moved on (fix, 2026-11-03)

Player arkth (through Watcher and Rapport): after a Rapport scene with Ivy the screen stayed black for
good; mid-scene Ivy spoke her phase-3 closing lines. He had longer meters, so the Rapport scene ran long.
- **Cause:** D.3 pauses _IvyCompQuest_Favor_Sex at phase 2 and Resume() called her StartSex
  (FadeOutGame stay + SetPlayerAIDriven True) unconditionally. Her scene had already moved to phase 3 or
  ended (her phase-2 timer action ran on through Scene.Pause, or something stopped her scene), so
  nothing of hers was left to lift the fade.
- **Fix (IvyNative):** Resume re-fades only while her scene is still playing in phase 1-2 and did not
  end. Otherwise it unpauses if needed, lifts the fade (FadeOutGame False, no stay), hands control back,
  and logs it. An end under Rapport's scene is deferred to Resume, which counts it once (D.1 bond only if
  Rapport did not record it). A phase that begins while Rapport plays her scene is logged as "her pause
  did not hold".
- **Open:** whether Scene.Pause holds a running timer action is not measured. The logs from his next
  run say which of the two happened.

## O-62 - A follower who never follows: the follow alias outranks same-priority chats (fix, 2026-11-07)

Player kaisercomplete (Ivy Rev 28, no added mods, through Watcher): settlers asked to follow somewhere
quieter "carry on with what they are doing", and the Overture choice is gone afterwards.
- **The missing choice is by design:** a "not here" stamps their day about an hour ahead (the R prompt
  needs NEXT_DAY <= GameDaysPassed), and a follow that never moves ends only after two game hours or a
  run-off (more than about 20 m for 10 s).
- **The likely cause:** the follow quest's alias package (vanilla FollowPlayer 0002A105) ran at quest
  priority 100. Idle Life's IL_Chatters (100, start-enabled) carries alias packages too, chats only in
  workshop settlements, and its Busy() does not skip an Overture follower. Two alias packages at the same
  priority have no measured order. A scan of every active plugin in Ivy's load order (alias packages,
  ALPC, by quest priority) found nothing above 100; the other ties are 3DNPC's own named-NPC quests.
- **Fix:** the follow quest runs at priority 110 (DNAM byte 2). The rebuilt ESP differs from 0.2.1 by
  that one byte. The quest holds only the follow alias and its Say lines, so nothing else moves.
- **Open:** his Papyrus log ("Overture follow: <id> follows (...)" and its "stops following" line) says
  whether this was the cause. Idle Life's Busy() could also skip someone whose OvertureFollowing
  (Overture.esp 0x943) is 1; that is General-mods' call.

## O-63 - A follower who stands and watches: the alias carried a package TEMPLATE (fix, 2026-11-08)

kaisercomplete on 0.2.2 (through Watcher): "The settler will stop what they are doing and watch me walk
away, but they do not follow." So the alias package applies (O-62 was not the cause) and goes nowhere.
- **Reproduced (Fo4-mcp, AE, 0.2.2, Marcy Long at Sanctuary):** getiscurrentpackage 0002A105 = 1; she
  drifted from 370u to about 170u, then stood at 800-855u for 18-25 s, did not move while the player ran
  out to 4281u, and moved at most 100u on a sprint.
- **Ruled out by measurement:** FollowerState (AV 0x344, checked by every Follow procedure) reads 1 on
  every actor; setav 1 + evp changed nothing. The player's "loitering" (FollowersScript isPlayerLoitering,
  which sends FollowPlayer to a sandbox) is not it either: a drawn weapon + evp, and a run, left her put.
- **Cause (by diff, rule 3):** FollowPlayer is a package TEMPLATE (PKDT type 19). No alias in Fallout4.esm
  carries it. Every quest follower carries a type-18 package naming it in PKCU and filling its data; the
  Followers quest's companions carry FollowersCompanionPackage (0002A101). O-52 put the template itself on
  the alias.
- **Fix:** OvertureFollowPlayer (PACK 0x94F) = MinRecruit02CaptiveFollowPlayer (0009C8EA, a rescued settler
  following the player: the same role), its fields byte for byte from AE Fallout4.esm (tools/data), minus
  its quest's conditions and QNAM. Its data keeps both loitering flags off.
- **Lesson:** two confident readings (FollowerState, loitering) were wrong before the diff was right.
  Diff a borrowed record against a vanilla record in the SAME role before shipping.
- **Proven in game (Fo4-mcp, AE, the 0.2.3 ESP sha256 89677f30, Marcy):** getiscurrentpackage FE..94F = 1;
  she came from 955u to 536u, kept up with three normal-speed runs (847 -> 378, 344, 252u), and the
  log ran follows -> "arrived somewhere private" -> "two game hours and nowhere private".
