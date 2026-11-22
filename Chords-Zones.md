# Chords Zones

A chords zone plays chords to what you play in another zone. A bass zone plays a bass line to it. They listen while the clock runs and play along live, like a band following you. You can also keep what they played as a loop.

Think of them as a helper that gives you a first idea of what could go with your line. They don't write a chord chart. If the chords don't fit, try another style, **Other chords**, or play on until they find your key.

![Lead with chords and bass zones following it](images/scr/chords-cards.png)

## Adding a Chords Zone

Under the zones, the **+ Add** control has three parts: **Zone**, **Chords zone** and **Bass zone**. **Chords zone** and **Bass zone** show up once there is a zone they can follow.

![The + Add control](images/scr/add-control.png)

- **Chords zone** adds a zone named Chords. **Bass zone** adds one named Bass.
- To turn an existing zone into one, open its **⋯** menu and choose **Play chords** or **Play bass**. A zone that others already follow can't follow another zone itself, so the menu doesn't offer it there.
- The new zone follows a zone with a loop if there is one, else one with a melodic sequence or a take, else the first zone. A message tells you which one it chose, for example "2 E-Piano plays chords to 1 Lead". You can change that in its settings.
- To make it a normal zone again, choose **Stop playing chords** (or **Stop playing bass**) in its **⋯** menu. Its **Seq** and **Arp** switches come back as they were.

Set the chords zone's output to a device that suits chords, such as an e-piano, organ or pad, and the bass zone's to a bass sound.

## What It Listens To

A chords zone hears the line of the zone it follows:

- what you play into that zone, even while that zone is muted,
- that zone's loop and its sequence,
- a take playing along there (**Play along**, see [[Track View and Takes|Track-View-and-Takes]]). The chords zone reads that take a bar ahead, so its chords change together with the line.

It works out the key from what it hears, then picks a chord for each beat. It needs a few notes first, so the chords come in after a moment. It keeps the key steady, and changes key when you clearly play in another one for a bar or two.

**M** and **S** on a chords zone work as on any zone. They only affect what you play into it yourself and don't stop its chords. Its key range doesn't limit its chords either.

## On the Card

A chords zone's card shows:

| Element | What it does |
|---|---|
| **Chords** / **Bass** switch | Turns the chords (or bass) on and off. It replaces **Seq** and **Arp** and shows the chord sounding now, for example **Chords Am**. While the clock runs and **At next bar** is lit, it waits for the next bar (or beat, or 16th), as **Seq** does. |
| **Loop** switch | Plays the chord loop, if the zone has one (see [Keeping the Chords as a Loop](#keeping-the-chords-as-a-loop)). Switched off, the zone follows live again and keeps the loop. |
| Summary row | **from 1 Lead · Piano accomp · Beats**: the zone it follows (its number in its color), the style and, on a chords zone, the rhythm. A **•** after the style means you changed a setting since picking it. |
| **Edit** | Opens the Chords sheet. Double-clicking the row does the same. |
| Status plate | At the bottom right of the zone's lane: **stopped**, **listening…**, **live**, **waits for you**, **its loop · 4 bars**, **off**, **follows nothing**, or at an ending **finishing**, **ending open**, **finished**. Hover over it for the whole sentence. |

The zone being followed shows the rest on its own lane:

| Element | What it does |
|---|---|
| The key heard | At the playhead, for example **D minor**. Before that, **Listening…**. |
| **to 2 3** | The zones following it, as numbers in their colors. Hover for their names. |
| **Clear** | Forget the key and chords heard so far and listen anew. Chord loops playing on this line are switched off but kept. Shown only while there is something to clear. |
| **Finish** / **Open end** | End the accompaniment (see [Endings](#endings-finish-and-open-end)). Shown while running. |

![Chords following a lead line live](images/scr/anim-chords.gif)

Turning **Play along** on or off on the followed zone also clears what was heard, since the line changes.

In the Tracks view, a chords zone's header shows the chord sounding on its chords switch. Its **Rec** keeps the chords (see [Keeping the Chords as a Loop](#keeping-the-chords-as-a-loop)). Its settings are in the dock's **Chords** tab, which replaces **Sequencer** and **Arp**. **Finish** / **Open end** are in that tab's top row. Key switches and a Mackie strip's Rec button turn its chords on and off (see [[Hardware Control]]).

## The Chords Sheet

**Edit** opens the Chords sheet over the cards. Its header shows the chords and bass zones on this line as buttons, so you can switch between them. It also has Play, undo and redo, and **Done**. `Esc`, **Done** or a click outside closes it. Every change applies at once. Live, it applies at the next chord. On a chord loop, the loop is played anew.

![The Chords sheet](images/scr/chords-sheet.png)

### Top Row

| Control | What it does |
|---|---|
| **from** | The zone whose line it plays to. Changing it is an undo step, and the zone listens anew. |
| **Style** | Sets everything at once, see [Styles](#styles). On the chords zone that chooses the chords, it also sets the bass zones on the same line, so they play together. It sets the zone's **Swing** too: straight, except for Jazz comping and Blues shuffle. |
| **Rhythm** | How the chords (or the bass) hit, see [Rhythms](#rhythms). |
| Status | What the zone is doing and the key, for example **live · D minor**. |

### The Pads

Two pads, each with a dot you drag. Each pad sets two things: one from left to right, one from bottom to top. Double-click a pad to put the dot back where a new zone starts.

Chords zone:

| Pad | Left ↔ right | Bottom ↔ top |
|---|---|---|
| **Harmony** | **Classic** ↔ **Modal**: chords along the circle of fifths, or modal colors. At the far right the harmony goes free, with chords from outside the key. | **Plain** ↔ **Rich**: triads up to sevenths and ninths. At the very bottom, power chords (root, fifth and octave). |
| **Feel** | **Short** ↔ **Long**: short stabs up to long held chords. | **Soft** ↔ **Punchy**: even and soft, or the strong hits loud and short (like an e-piano barking) over a soft held cushion. |

Bass zone:

| Pad | Left ↔ right | Bottom ↔ top |
|---|---|---|
| **Line** | **Roots** ↔ **Walking**: held roots, then roots and fifths, approach notes, and a walking line. | **Straight** ↔ **Syncopated**: anticipations, off-beats and pickups. |
| **Feel** | **Short** ↔ **Long** | **Tight** ↔ **Loose**: even, or loose as a player would be. |

### More

Two groups beside the pads, **How it plays** and **Which chords**.

| Control | What it does |
|---|---|
| **Strum** | **Off**, **Down**, **Up**, **Down & up**: the notes of a chord one after another, as on a guitar. **Down** starts low, **Up** starts high and lighter, **Down & up** strums down on the beats and up between them. Chords zones only. |
| **Swing** | The zone's swing, the same as in its settings. About 67 % is a triplet swing. |
| **Accents** | **On-beat** ↔ **Off-beat**: louder on the beat or off it. On a chords zone with the Feel pad toward Punchy, this is where the barks fall. |
| **Human** | **Exact** ↔ **Loose**: velocities vary a little, as a player's would. Chords zones only. On a bass zone, the Feel pad's up and down does this. |
| **When you rest** | **Wait** or **Play on**, see [When You Rest](#when-you-rest). Only on the zone that chooses the chords. |
| **Chord changes** | **Slow** ↔ **Fast**: how often the chord changes. Toward Slow, live chords also let passing notes and notes outside the key go by. A bass zone shows it only when no chords zone follows the same line. |
| **Harmony** | Bass zones only, and only when no chords zone follows the same line: **Classic** ↔ **Modal**. |
| **7th & 9th** | **Softer** ↔ **Louder**: the 7th, 9th and ♭5 against the rest of the chord. Chords zones only. |
| **Blues & jazz** | Two switches. **Blues 7ths**: the key's I, IV and V become dominant seventh chords. **Jazz subs**: tritone substitutes (D♭7 for G7), a ii before its V, dominants leading into each other. Both on gives a jazz blues. Chords zones only. |
| **Pedal** | **Off** / **On**: the bass holds the key's tonic under the chords (a pedal point). Bass zones only. |
| **Build-up** | **Together** ↔ **Rolled**: chords rolled, the 7th and 9th coming in later. Chords zones only. |
| **Register** | **Lower** ↔ **Higher**: moves the chords up or down by semitones. Double-click to go back to 0. Chords zones only. |

The chords sit a little below your line on their own, and move with it.

### Footer

| Control | What it does |
|---|---|
| **Clear** | The chords and bass zones on this line forget the key and chords heard and listen anew. Chord loops playing there are switched off but kept. |
| **Finish** / **Open end** | See [Endings](#endings-finish-and-open-end). |
| **Other chords** | Different chords that also fit. Press again for more. |
| **Back to best** | Back to the chords that fit best. Shown after **Other chords**. |

Each settings change is one undo step. **Finish**, **Open end** and **Play on** aren't, since they are about the moment. **Clear** is one only when it switches chord loops off.

## Styles

Picked on the chords zone that chooses the chords, a style sets it and the bass zones on its line in one go. Picked on any other chords or bass zone, it sets only that zone. Afterwards you can change any setting. The style's name then shows a **•**. **No style** shows for a zone whose settings didn't come from a style. Picking it changes nothing. Styles don't set a meter. They play in whatever meter the arrangement has.

| Group | Style | What it sets |
|---|---|---|
| Calm | **Ambient** | Long held chords, rolled and high, few changes; the bass holds a pedal. Plays on when you rest. |
| | **Ballad** | Rich chords broken into single notes (**Broken**), long, slightly rolled. |
| | **Modal** | Long held modal chords, few changes; the bass holds a pedal. |
| | **Piano accomp** | Held chords strummed down; bass on roots and fifths. |
| | **String pad** | Long held chords, rolled and a little high, few changes; bass on the roots. Plays on when you rest. |
| Jazz | **Bossa** | Rich chords pushed ahead of the beat (**Pushes**), with Jazz subs. |
| | **Free jazz** | Scattered hits, free harmony, fast changes, a wild bass. |
| | **Jazz comping** | **Comping** rhythm, rich chords, Jazz subs, triplet swing, a walking bass. |
| | **Soul jazz** | Short punchy rich chords on the off-beats; a moving, syncopated bass. |
| Soul & groove | **Funk** | Very short, punchy, rich chords on the off-beats; a fully syncopated bass. |
| | **Gospel** | Rich chords on the beats, accents off the beat; a moving bass. |
| | **Motown** | Short chords on the backbeat; a moving, syncopated bass. |
| | **Reggae** | Very short chords on the off-beats; a syncopated bass. |
| Pop & rock | **Blues shuffle** | Eighths with Blues 7ths and triplet swing. |
| | **Country** | Plain chords on the backbeat, strummed down. |
| | **Naive** | Plain triads on every beat, simple changes; bass on the roots. |
| | **Pop** | Eighths strummed down and up. |
| | **Rock** | Power chords on eighths, low. |

## Rhythms

In the order the **Rhythm** menu lists them: on the beat from held to busy, then off the beat, then free.

| Rhythm | How the chords hit |
|---|---|
| **Held** | One chord, held until the next. |
| **Strong beats** | The bar's 1 and its middle (1 and 3 in 4/4, 1 and 4 in 6/8, only the 1 in 3/4). A chord coming in between is struck where it comes in. |
| **Beats** | Every beat, the 1 louder. |
| **Backbeat** | Short chops on 2 and 4 (in x/8, on the later groups). |
| **Eighths** | Every 8th, driving. The 1 is loudest, then the beats, and the ands are lighter. |
| **Broken** | One note of the chord per 8th, in figures like a pianist's (up and down, Alberti, rising), the same each time round. |
| **Pushes** | The chord comes an 8th early and holds, with a short hit before the next one. |
| **Dotted** | Hits on dotted quarters with a shorter group closing the bar: 3+3+2 8ths in 4/4, 3+3 in 3/4 (or 6/8), 3+2+2 in 7/8. The bass plays the figure too. |
| **Comping** | The 1 and the and of 2, with variations from bar to bar. |
| **Off-beats** | The and of every beat (in x/8, the middle of each group). |
| **Scattered** | Irregular hits on 8ths and 16ths, a different pattern every bar, leaning off the beat. |

A bass zone has its own **Rhythm** menu. The rhythm shapes its line and decides where it pushes ahead. On **Eighths** it pumps 8ths, on **Dotted** it plays the figure.

## Keeping the Chords as a Loop

Live chords are gone once played. To keep them:

- **Rec on the chords zone** (in the Tracks view's header, or Mackie Rec): the chords it played live become its loop. The rest of the line's length is worked out from the line. The followed zone needs a loop, a melodic sequence or a take to show. Otherwise a message asks you to record a loop there first. If the zone already has a loop, pressing it again replaces it. The other zones on the line that are on and have no chord loop get one too, from the same chords.
- **Record a loop on the followed zone**: when you record or overdub a loop there (see [[Looper]]), every chords and bass zone that follows it and is switched on gets a chord loop of the same length. They are all made from the same chords, so chords and bass agree. A zone that follows live with its loop switched off, or whose loop you edited by hand, keeps its own.

With **Loop** lit the chord loop plays. With it unlit the zone follows live again and keeps the loop. **Clear chord loop** in the **⋯** menu removes it.

Changing a setting plays a chord loop anew. **Harmony**, **Chord changes**, **Blues 7ths**, **Jazz subs**, **Other chords** and **Back to best** choose new chords for the whole line. So does a style picked on the zone that chooses the chords. Every other setting plays the same chords another way. Once you edit a chord loop's notes yourself (in the notes editor, or with − bar / + bar), the settings no longer redo it.

Like every loop, a chord loop belongs to one arrangement. The chords switch and all chords settings are per arrangement too (see [[Arrangements]]). Who a zone follows and whether it plays chords or bass are the same in all four.

## Several Chords Zones on One Line

You can have more than one chords zone on a line, for example a punchy piano and held strings, plus a bass.

- The first chords zone (in zone order) chooses the chords. The others play the same chords their own way: their own rhythm, feel, strum, color and register.
- A second chords zone sits a fourth higher, so it doesn't double the first one's notes. Its **Classic ↔ Modal** is struck through and it has no **Chord changes** or **Other chords**. Its status says which zone chooses.
- With a bass zone on the same line, the chords zone leaves out the root of chords with a seventh (and the fifth when there's a 9th), as a pianist does over a bass player. The status says "rootless over 3 Bass". This doesn't happen while the bass holds a **Pedal**.
- A bass zone on a line with a chords zone takes its chords from it. On its own it chooses them itself.

## When You Rest

When you stop playing for two bars, or play one note over and over, the chords and bass wait for you. They go on from their last chord, looser and thinner, until you play again. Now and then they stray or turn round to the V. Your first note brings them back on the next beat. The status says **waits for you**.

To have them keep playing as before, set **More → When you rest** to **Play on** on the zone that chooses the chords. It applies to every zone on the line. **String pad** and **Ambient** use **Play on**.

## Endings: Finish and Open End

While the chords play live, **Finish** and **Open end** end the accompaniment for every chords and bass zone on the line. They are on the followed zone's lane, in the Chords sheet and in the Tracks dock's **Chords** tab.

- **Finish**: from the next bar line, a cadence, then the key's chord held out for a bar. The cadence is the IV for half a bar, then V7. In major with **Jazz subs** the IV becomes a ii. In minor it is a iv.
- **Open end**: a bar of the IV (as above), then the V held out, unresolved.

Up to that bar line the chords go on as before. The lanes mark where the ending starts. Afterwards the zones stay silent while the clock runs on, and their switches dim. The buttons turn into **Play on**, which brings them back from the next beat. Stop and Start bring them back too. A chord loop that is playing isn't affected.

## Chord Names on the Lanes

The lanes of chords and bass zones show the chord names along their bottom where the chord changes. With a chord loop they are the loop's chords. Live, they are the chords played. You see them in the cards' lanes and in the Tracks view.
