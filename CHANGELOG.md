# Changelog

## 1.27.0

Re-pinned to **Gen1WildQOL 1.35.2** (from 1.35.0) and **Gen1WildUI 1.44.2**
(from 1.44.0).

- **Opening an item's menu in the PACK no longer stops the game.** Newer
  versions of the game read that menu's words off the cartridge, and the PIN
  row had none there.
- **The POKéMON BOX opens again.** It stopped the game while any box still had
  its own name, for the same reason.
- **Changing REUSABLE TMS or FORGET HM MOVES no longer stops the game.**
  Neither one works on Crystal, so they are not on the menu here any more.
- **ALL 251 and GS BALL have a switch that works.** Both were always on, and
  pressing the switch stopped the game. They are still on unless you turn them
  off, and a change takes effect the next time you start the game.
- **An egg or a fainted POKéMON no longer costs the party its frame.**
- **No more dark bars down the sides of a 3D battle** with a voxel mod and
  **BATTLE BG** on `WORLD`.
- **Needs game version 0.2.62 or newer.** Older versions already skipped both
  of this cart's mods; now the launcher says so.

## 1.26.0

Re-pinned to **Gen1WildUI 1.44.0** (from 1.42.0) and **Gen1WildQOL 1.35.0**
(from 1.33.0).

- **Every battle backdrop fills the screen.** The backdrops end in a flat
  strip of colour, the part the message box covers, and the picture in the
  side bars stopped there: on a 4:3 screen the bottom of both side bars was
  black beside the message box, and with no box up the strip showed as a flat
  slab. Only the route backdrop filled the screen. Every scene's strip is now
  filled with the ground just above it, mirrored, so the picture runs to the
  bottom of the screen in every battle.
- **TIME OF DAY**: the backdrop follows the map's own night and morning.
- **CLEAR BOXES**: the message box and the battle menus can let the backdrop
  show through, from OFF to 100% in steps of 10.
- **BATTLE BG = WORLD** keeps the world round the battle instead of black,
  with the picture still in the side bars.
- The Lighthouse and the towers get hall backdrops, water battles pick sea or
  lake by the map's fishing group, and a trainer battle no longer stalls as it
  opens on a handheld.
- **A Pokémon taken out of the GLOBAL BOX counts as caught** in the Pokédex. A
  withdrawal only ever marked it seen; loading a save now sweeps the party and
  the boxes once, so earlier ones count too.
- **The Bug-Catching Contest gets the battle grid**, with `PARKBALL×20`
  fitted so the count stays whole.
- **On the party page the hovered Pokémon walks again**, and the one MOVE
  carries flashes. Full-colour party icons stay in colour.
- **ALL 251's Pokédex hints say what is in the way**: MEW's room needs a
  SOLVED PUZZLE, EKANS and MAREEP in Route 32's grass no longer say SURF, and
  ARTICUNO in Ice Path B3F and MOLTRES outside Mt. Silver say STRENGTH and
  16 BADGES.

## 1.25.0

Re-pinned to **Gen1WildUI 1.42.0**.

- A new grass backdrop, and backdrops bigger than the battle placed 1:1 and
  cropped by the display instead of shrunk back to the battle screen.

## 1.24.0

Re-pinned to **Gen1WildUI 1.41.0**.

- The letterbox bars go round the battle instead of round a rectangle it is
  not in, and stop where the backdrop's flat bottom strip starts.

## 1.23.0

Re-pinned to **Gen1WildUI 1.39.0**.

- **Reverted the FILL zoom from the last release.** It reached every edge of
  the display, and on a handheld it sat beside a battle screen the engine had
  scaled by a different rule — so the scene showed at two magnifications at
  once, joined at the battle screen’s edge. Worse than the bars it removed, so
  it is out.

  **BATTLE SIZE = FIXED is back to how it was two releases ago**, which is the
  one people liked.

## 1.22.0

Re-pinned to **Gen1WildUI 1.38.0**.

- **BATTLE SIZE = FILL now really fills the screen.** FILL means "no bars",
  and it was only getting half of that: the battle screen is scaled to your
  display’s height, which closes the bands above and below it and leaves the
  ones at the sides.

  The backdrop closes those now. It is allowed to hang off the edge — nothing
  outside the battle screen is interactive — so under FILL it is drawn big
  enough to reach every edge of your display, on both cartridges and in both
  battle layouts.

  The POKéMON still land where they belong: the zoom is the smallest one that
  can cover, anchored on the battle screen’s own centre so the scene moves
  least exactly where the battlers and the HUD are.

  **BATTLE SIZE = FIXED is unchanged** and keeps its bars, deliberately: there
  the gap is whatever the whole-number scale left over, and zooming the scene
  that far to chase it would move the ground out from under them.

## 1.21.0

Re-pinned to **Gen1WildUI 1.37.0**.

- **The band above and below the battle backdrop is plain again.** 1.69.0 /
  1.20.0 filled the space under the picture with the backdrop’s own bottom
  row. On a phone that is a flat slab of yellow-green across the bottom
  quarter of the display, which is worse than the plain surround it replaced,
  so it is reverted.

  The backdrop is 144 rows tall; reaching the very top and bottom of a modern
  display needs taller art rather than a colour extended out of the art there
  is.

## 1.20.0

Re-pinned to **Gen1WildUI 1.36.0**.

- **The battle backdrop reaches the bottom of your display.** Below the
  picture there was no more picture — the art is 144 rows — so the band under
  it was flat surround. Every backdrop has a perfectly flat bottom row, being
  the field the text box sits on, so that row carries on downwards now: the
  same colour it already is, an extension of the scene rather than a stretch
  of it. The band *above* stays as it is on purpose — the top row is sky or
  ceiling on every backdrop, and pulling that up would be the stretching
  1.35.0 took out.

- **Fixed: a backdrop that vanished after the first frame of a battle.** The
  previous release’s letterbox placement returned one more value than its own
  cache did, so the first frame was right and every frame after it failed
  quietly, leaving a battle with no scenery around it. Caught by a test rather
  than by anyone playing.

## 1.19.0

Re-pinned to **Gen1WildUI 1.35.0**. The arena, and this is the cartridge it
was reported on.

- **The battle backdrop is one photograph at one scale again.** Reported with
  a screenshot at BATTLE SIZE = FILL: a crisp rectangle of scenery in the
  middle of the screen and a bigger, blurrier copy of the same scene around
  it, with a hard seam between them.

  The field is painted on the battle surface and the engine scales that
  surface to the window; the bars around it were being filled by fitting the
  same picture to the *whole window*, which is a larger scale. One photograph
  at two magnifications, joined at the surface's edge. The bars take the
  surface's own scale and alignment now, so the whole screen is one continuous
  image — and nothing is stretched to reach, so a bar the picture cannot cover
  keeps the surround's colour rather than a blown-up smear.

- **The backdrop is chosen for the shape of the screen, not the setting.**
  BATTLE LAYOUT picks the surface; the art used to be picked to match it,
  which only works while the surface is the whole picture. As soon as your
  window is wider there are side bars, and the 160×144 art has nothing outside
  itself to put in them. The 304×144 art has 72 real columns each side, so
  that is what loads — on the classic layout too, centred so the battlefield
  itself is exactly the picture it always was.

  BATTLE SIZE = FILL and FIXED both behave properly now, on Johto as well as
  Kanto, because the rule reads the shape of what has to be covered rather
  than which option you set.

  One trade worth knowing: Gold's recoloured town roofs exist only at 160×144,
  so on a wide window a town battle falls through to the plain scene — the
  right place, Kanto's roof colours.

## 1.18.0

Re-pinned to **Gen1WildQOL 1.33.0**, and the engine floor moves with it.

- **This cart now needs gen1recomp `0.2.57` or newer**, up from `0.1.37`.

  Gen1WildQOL used to carry a shim that scoped this cartridge's save.
  `src/core/gen2/Save.lua` named its file out of the VERSION alone, so a
  Crystal cart read and wrote the *base game's* Crystal playthrough — and
  registered its slot in the base game's launcher list on the way, so a
  Crystal you had never started grew a save. The shim rewrote those paths on
  their way to disk.

  The engine does it itself as of `0.2.57`, and to the same filenames, so the
  shim is gone. Two layers scoping one path is how a fix becomes the next bug.
  The floor rises with it because on an older build there would now be nothing
  doing the job at all — and that is the one thing worth being strict about
  here, since what it costs is a playthrough.

  **No save moves.** Your Wild Crystal save is exactly where it was; the
  engine writes precisely where the shim wrote.

## 1.17.0

Re-pinned to **Gen1WildUI 1.34.0**.

- **Turning EDGE TO EDGE off left the backdrop standing in a white frame.**
  Reported with two screenshots side by side, every other mod disabled, on a
  PC window and a handheld both.

  The white was never the mod's paint. The engine fills the space around the
  game screen with the paper shade for any screen that asks for a white
  surround, and a battle asks *because its field is white paper* — so the
  paper looks like it runs off the edges instead of stopping at a rectangle.
  Put a photograph in the field and that reasoning inverts: the surround is
  then the only white left, and a white rectangle around a picture is a frame,
  not an edge.

  So off no longer means "leave the bars alone". The picture stops at the
  game screen and the bars go black — the engine's own default, the same thing
  BATTLE BG = BLACK and FAITHFUL RATIO's mobile lock already give. EDGE TO
  EDGE means the one thing it says again: whether the picture reaches the
  edges.

  UI LETTERBOX still wins: BLACK, WHITE and PALETTE come back as whatever you
  set it to. And a battle with no backdrop is untouched, because white paper
  running off the edge of the screen is right when the field really is paper.

## 1.16.0

Re-pinned to **Gen1WildUI 1.33.0**. Both fixes are this cart's.

- **Some trainers kept their white square.** Reported with a SAILOR standing
  in a white box beside a player whose box was gone. The cut-out that lifts a
  trainer off its background was gated on a colour COUNT — four, which is a
  2bpp cart pic exactly and which replacement art blows straight past — so
  every replaced trainer was refused, and the refusal was cached for the rest
  of the session. The count was standing in for "is this a figure in a field",
  which the BORDER answers directly: art sitting in a uniform field is lifted
  out of it, and art that runs to its own edge is still left alone.

- **The #DEX says where a gift came from.** Reported twice — the starters
  missing from the AREA search, and EEVEE saying NO RECORD REMAINS after being
  met on Route 34. Bill's house is on Route 34, so both reports are the same
  POKéMON: one somebody hands you, which is in no wild table and evolves from
  nothing. The data was never missing; there was no reading for a gift. The
  page reads the cart's own `givepoke` now.

## 1.15.0

Re-pinned to **Gen1WildUI 1.32.0**.

- **The battle keeps its colours.** The arena backdrop was being drawn while
  the cart's palette shader was still bound, so a photograph came back as four
  greys — which is why the EXP bar, the one thing that clears the shader
  before it paints, was the only colour left on the screen.

- **The GLOBAL BOX keeps its holes, and it sorts.** It was a queue that closed
  up behind every withdrawal, and its order belonged to other saves' files. A
  cell is a position now: a hole stays a hole, a POKéMON put down on a cell
  lands in it, B puts one back where it came from, and SORT and UNDO are on
  the popup there.

- **A POKéMON taken out of the GLOBAL BOX is registered in the POKéDEX**, seen
  and owned, the way a link trade already did it.

## 1.14.0

Re-pinned to **Gen1WildUI 1.31.0**.

- **SEND is on the party half of the box screen.** Selecting a party member
  there offered STATS and CANCEL and nothing else. It makes the move the way
  the screen already makes it every time the cursor lifts a POKéMON out of the
  party — the same last-POKéMON refusal, the mail behind it moved up with it
  on Crystal, and back into the row it came from if the shared box turns it
  away. It confirms first, because out of the party is a POKéMON leaving your
  team rather than a move between pages.

## 1.13.0

Re-pinned to **Gen1WildUI 1.30.2**.

- **Moving several POKéMON out of the GLOBAL BOX took the wrong ones**, then
  said "That can't be sent." A mark records where a POKéMON is, which is
  enough in a cartridge box — those keep their arrangement, so taking one out
  leaves every other cell where it was. The GLOBAL BOX is a **queue**: a
  withdrawal closes it up and every cell after the gap moves down one. Mark
  ONE and TWO and you moved ONE and THREE. Marks on a global page carry the
  POKéMON's id now, and every take resolves it to where that POKéMON is at the
  moment of the take.

## 1.12.0

Re-pinned to **Gen1WildUI 1.30.1**.

- **The caught marker and the EXP bar under DARK, for real this time.** The
  last fix stopped the theme *painting* the one-pixel ring and left it *zoning*
  one: every marked rectangle was grown by a pixel on each side and painted
  through a palette whose both ends are black, which on Red's white HUD panel
  is a black pixel all the way round. Same ring, drawn by the palette instead
  of the brush. Art a mod painted itself is now zoned as exactly the rectangle
  it painted, so the POKéBALL keeps its corners and the blue bar has no box
  round it.

## 1.11.0

Re-pinned to **Gen1WildUI 1.30.0**.

- **Anything drawn over a POKéMON in the box came back inverted.** A popup
  over the grid came back with white blocks punched through it, in a grid,
  exactly the size and position of the cells underneath. A true-colour mark
  claims a rectangle to be re-blitted raw at composite time, and by then the
  popup is drawn over part of it. An icon a menu is covering does not claim
  true colour any more.

- **SELECT marks, and A moves everything marked.** Mark six in one box, walk
  to another, press A. The marks survive a box change; B clears them; a box
  with room for some but not all of them takes none and says so.

- **SORT moved from SELECT into the popup START opens**, beside the other
  verbs, with UNDO — which is what freed SELECT.

- **SEND is on the box popup too**, not only the party menu's, and it is the
  box's own move rather than the party's.

## 1.10.1

Re-pinned to **Gen1WildUI 1.29.1** and **Gen1WildQOL 1.32.2**.

- **The caught marker and the EXP bar under DARK.** The theme rings every
  true-colour mark to hide the seam where art it did not draw meets a shaded
  page. Neither of these has a seam — both are flat colour a mod painted
  itself — so the ring was filling the POKéBALL's corners in and drawing a
  black box round the blue bar. Both mark flat now. A level-up also stopped
  taking the rest of the frame's colour with it: the EXP burst was marking
  192 rectangles a frame against a cap of forty, and is three per particle now.

## 1.10.0

Re-pinned to **Gen1WildUI 1.29.0**.

- **The GLOBAL BOX holds both generations now.** Each POKéMON keeps the shape
  the game that sent it had it in, so a deposit converts nothing and nothing is
  ever loaded — a Johto POKéMON goes in from a Gen 2 game and comes back out of
  it unchanged. What a Gen 1 game will take out is still the Time Capsule’s
  rule, asked when it takes it. Also: a refusal that ran off the right edge of
  Gold’s message box now turns the page.

## 1.9.2

Re-pinned to **Gen1WildUI 1.28.2**.

- **The GLOBAL BOX is the box mod's feature, not this cartridge's.** It reads
  every save on your installation, plain playthroughs included — so a POKéMON
  can go between this and any other game that has the mod, not just between
  the Wild cartridges. Two refusal lines fixed with it: one named the wrong
  game to import, and one ran off the end of the text box.

## 1.9.1

Re-pinned to **Gen1WildUI 1.28.1**.

- **A POKéMON sent from Wild Green is in the GLOBAL BOX here.** It wasn't: the
  other cartridge's outbox was invisible, so the box read empty on every save
  but the one you were in. The bundle files each vendored mod's save data
  under a prefixed key, and the box was looking for the unprefixed one when it
  read another save. It goes by the shape of what it finds now, not the name.

## 1.9.0

Re-pinned to **Gen1WildUI 1.28.0**.

- **The GLOBAL BOX.** Past BOX 14 the box header keeps going: **GLOBAL 1**,
  and another page every time the last one fills. It is one box shared with
  every other save on your installation — so the POKéMON you sent from Wild
  Green are sitting there waiting, and anything you send from here is waiting
  on Wild Green. There is a **SEND** row on a POKéMON's own popup in the party
  menu too.

  It lives **inside the saves**, so it syncs, backs up and rolls back with
  them. What may live in it is the **Time Capsule's** rule, reused rather than
  restated: a Johto POKéMON, one holding MAIL, an EGG, or one that knows a
  move RED never heard of is refused, with the reason. Crystal converts on the
  way in and on the way out.

## 1.8.0

Re-pinned to **Gen1WildQOL 1.32.1**.

- **Under DARK, the caught marker is a POKéBALL again — and the EXP bar comes
  back with it.** The ball was reporting one true-colour mark per *pixel*: 37
  of them for a 7x7 icon. DARK draws a one-pixel skirt round every mark, which
  filled the ball's transparent corners in and made it a blob — and 37 rects
  emptied the frame's 40-rect budget, so the EXP bar's single mark fell off the
  end and lost the zone that themes it. One icon, both symptoms.

## 1.7.0

Re-pinned to **Gen1WildUI 1.27.4**.

- **The box walks its POKéMON at the same speed the party list does.** The last
  release fixed *which* frames the walk uses; this is how fast it plays them.
  The box was running the icon clock at double rate — a number borrowed from
  Red's box, whose animation is a mirror rather than a walk.

## 1.6.0

Re-pinned to **Gen1WildUI 1.27.3**.

- **POKéMON in the box and the party walk south again** instead of turning to
  face you and away on the spot. The follower sheets hold six frames — south,
  north and side, standing and stepping — and the icon path was alternating the
  first two of them, which are the front and the back. Red has always stepped
  to the south walk frame on a tall sheet; Gold does now too.

## 1.5.0

Re-pinned to **Gen1WildQOL 1.32.0**. Both changes are TRAINER REMATCH's, and
both change what happens in a fight.

- **A rematch costs half of what winning pays**, which is four times what it
  was quoting. Crystal pays a trainer's reward in four quarters where Red pays
  it once, and this arm had been copying Red's arithmetic — so the stake was an
  eighth of the purse, not half.

- **MATCH LEVELS now reaches the battle.** It was scaling the *quote* but not
  the opponent: the levels moved, but their moves stayed the ones they knew at
  their original level and a trainer scaled up came in already damaged. A
  matched trainer is now the same opponent Red's is — right stats, right moves,
  full HP.

## 1.4.0

Re-pinned to **Gen1WildUI 1.27.2**.

- **"NOTHING LIVES HERE" no longer runs through the box border** on a POKéDEX
  AREA place with nothing in it.

## 1.3.0

Re-pinned to **Gen1WildQOL 1.31.1**.

- **A rematch you cannot afford now says what it costs.** If TRAINER REMATCH
  still refuses on this cart, the refusal names the price on a second page, so
  the number can be compared against the money on your TRAINER CARD. The bare
  one-line refusal, with no price on it, means the build being played is older
  than this one.

## 1.2.0

Re-pinned to **Gen1WildQOL 1.31.0** and **Gen1WildUI 1.27.1**, for two fixes
that are Crystal's.

- **TRAINER REMATCH no longer says you cannot afford it.** Every rematch was
  refused with "You don't have enough money", whatever the purse held: the Gold
  arm was reading the field *Red* keeps money in, so it saw 0 every time.

- **BILL'S BOX reaches the PC menu.** Crystal has two PC menus where Red has
  one, and only the inner one carried the rename — so the row you actually
  press first still said BILL'S PC.

Nothing about the cart itself changed: same shell, same finish, same seal, and
a save made on 1.1.0 carries straight over.

## 1.1.0

Re-pinned to **Gen1WildQOL 1.30.1**, for one crash.

- **Picking QUIT with nothing to save no longer crashes** (Gen1AutoSave). Load
  a save, open START and choose QUIT before anything has happened and the game
  stopped with `attempt to call field 'unpack' (a nil value)` instead of
  showing the prompt. Nothing had changed yet, so there was no save worth
  offering, and the fallback that hands the row straight back to the game was
  the broken part: it named `table.unpack`, which the Lua the game runs does
  not have.

Gen1WildUI stays at 1.27.0, and nothing about the cart itself changed — same
shell, same finish, same seal, and saves made on 1.0.0 carry straight over.

## 1.0.0

The first release.

- **Crystal, with the Gen1Wild suite pinned whole.** Two mods —
  [Gen1WildQOL 1.30.0][qol] and [Gen1WildUI 1.27.0][ui] — sealed, so two people
  running this cart are running the same game.

- **All 251 in one save**, without trading: the trade evolutions handled, the
  roamers catchable, the legendaries back where they were if you knock them
  out, and the GS BALL unlocking the CELEBI event that shipped finished and
  unreachable outside Japan.

- **Trades with [Wild Green][green] through the Time Capsule.** Save to save,
  with the cartridge's own rules on the way down — no Johto POKéMON, no Gen 2
  moves, no MAIL. Not over a live cable; the engine refuses a cross-generation
  pairing, and that is the honest answer.

- A **sparkling holographic** shell in light purple, taken from the label art
  rather than matched by eye.

[qol]: https://github.com/wild1walker/Gen1WildQOL
[ui]: https://github.com/wild1walker/Gen1WildUI
[green]: https://github.com/wild1walker/Gen1WildGreen
