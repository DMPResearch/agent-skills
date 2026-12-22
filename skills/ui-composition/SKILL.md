---
name: ui-composition
description: Plan the layout of a whole page or screen so nobody calls it basic. Use before designing, building or redesigning a landing page, client site, marketing page or complete product screen, when someone calls a layout flat, basic, generic or template-like, and when a critic judges composition. Not for copy edits, token changes, single components or small CSS fixes.
---

# UI composition

This skill is for the layout itself. `design-references` finds references,
`uizze` (if installed) searches real screens, `verify-live` and
`visual-ui-check` prove the result; their approval gates stay in force. The
repo's AGENTS.md, its design system and the owner's approved designs win over
everything here.

First decide which kind of surface it is, because they need opposite things:

- **Persuade** (landing page, client site, offer): sections 1 to 5.
- **Work** (dashboard, list, form, settings, app screen): section 6. Bold
  composition there gets in the way.

Sections 7 and 8 are for both. Sizes are given for the web; on a native
screen keep the platform's own type and touch sizes and use the reasoning.

## 1. Name the default, then leave it

Write down the layout you would make without thinking. It is nearly always
one of these: heading left and boxed picture right; centred heading over
three equal cards; a row of icons with captions; a price list with hairlines;
a centred sentence and a button to end. If your plan still matches it,
the page will read as basic, however well it is set.

## 2. Plan the whole page before any CSS

One row per section, in a file you keep:

| Section | What the visitor learns or does | Structure | Ground | Main mass (where, how big) | Crosses or bleeds | Largest type |
| --- | --- | --- | --- | --- | --- | --- |

Then read down the columns. Change the plan when:

- two neighbouring sections share a structure, or three share a ground;
- the page has fewer than three real grounds (tone, saturated field, picture,
  raised panel; white and off-white count as one);
- nothing crosses a section edge and nothing reaches the edge of the screen;
- the largest type is less than about eight times the body size on desktop, or
  about four times on the phone. Set the real words in the real language
  first: long Romanian or German words may need a shorter line, not a smaller
  idea;
- every section has the same height and the same amount of text;
- the row says "image" and not what is in it.

A photograph that fills the section counts as its ground.

These counts catch a flat page. They are not a recipe, and a page that ticks
all of them can lose to a quieter one. In one blind comparison the page made
from the counts alone lost to one made without this skill; in the next, with
these limits, it won:

- One number or word blown up per page besides the headline. A big price, a
  big distance, a big phone number and a big count cancel each other.
- No tilted photo cards, fanned swatches or scattered snapshots, unless the
  object is really handled that way. Overlap things square to the page.
- No offset without a reason. Steps that step left and right at random read
  as decoration.
- A new ground marks a new subject, not the next section. Two or three
  strong grounds and a calm one beat six colours.
- At least two quiet sections: reading text with room around it, with or
  without one picture. Quiet is not empty: a lone line on a random indent, or
  a panel with a blank half, reads as unfinished.
- No row of equal numbered boxes standing for sessions or steps. It looks
  like a wireframe; say it in a sentence or show what changes.

Above the table write the one idea in a sentence. Swap in a competitor's
name: if the sentence still works, it is not an idea yet.

## 3. Moves that make depth

Measured on real pages. Take the move, never the look. More examples with
sizes are in [moves.md](moves.md).

- **Change the ground when the subject changes.** Esther Perel's home page
  goes cream, clay, sage, pink, cream in five sections, each a full-width
  field, so you know where you are without reading a heading.
- **Let one thing cross the edge.** A panel that starts on the picture and
  ends on the page (The Charles), a call to action that stands half on the
  body and half on the footer (Givefront), a text card lapping about 5% over
  a portrait (Martha Beck). One overlap ties two surfaces together; five are
  noise.
- **Crop as if the thing were too big for the screen.** Everyplate's plate
  runs off the band; June's photograph starts above the fold and ends below
  it; Mouthwash lets a bottle rise from the bottom edge. A whole object
  centred in a rounded box is a catalogue entry.
- **Jump in scale.** One sentence, name or number set so large that it is the
  picture, next to text at reading size. Mouthwash ends on its initials the
  full width of the page. Three sizes that differ a little read as none.
- **Break the column.** Neighbouring columns start at different heights
  (June's quotes), a heading spans what two columns below it share, a picture
  takes seven columns and its caption two.
- **Show the thing, not a symbol of it.** The card game, the page a coach
  sends after a session, the fabric, the invoice. An icon row says the
  subject was not looked at.

## 4. The sections that usually go flat

- **First screen.** Compose the full 1440 x 900 as one picture with a front
  and a back, and check 1280 x 720: the next step is still in view. Type may sit on, behind or across the image. Name, promise and
  the next step still read in three seconds.
- **How it works.** Steps in a row are the default. Show what happens: the
  hour minute by minute, the before and after of one real case, the object
  that changes from step to step. Let the scroll or the visitor move it, and
  keep it complete with motion and JavaScript off.
- **Offers.** The main offer gets its own ground and about twice the area; the
  others stand beside it, smaller. Where the columns must stay equal, rank them
  by colour, as Steel does. Prices in full view, one filled button per view.
- **People.** No posed stock portrait: no smile into the lens, studio
  backdrop, crossed arms or rim light. Use somebody mid-conversation or at
  work, smaller, with the room around them, or hands and tools. If the
  client's own photograph is weak, give it a small honest place. No picture
  of a person beats a wrong one. Never generate a person.
- **The end.** Make it a scene that closes the idea: the field, the picture or
  the sentence of the first screen, changed. Not a line of text and an address.

## 5. Photographs, and pages without them

Choose the pictures as one set before you lay out: the finished thing in
colour, the work being done, the material close up, the place. Then check:

- They look as if one person took them: same light, same period, same mood. A
  bright catalogue sofa beside a carved antique chair breaks the page.
- Each picture is used once. Three crops of one photograph pretending to be
  three photographs get noticed.
- The crop keeps the part the trade is about: the seat of the chair, not its
  crest; the worker's face whole or clearly out of frame.
- A picture that stands in for the client's own work has checked reuse rights,
  and a line in the footer says it is a stand-in. No badge on the picture. The
  notes list what the client must send, with light, distance and angle.
- Type may cross a picture only where the picture is evenly dark or light
  behind the letters. On a mid-tone picture move the crossing to its edge or
  crop to a calmer area; a grey veil over the whole picture is the last resort.

A page with no pictures needs the same depth from something else: a
saturated field, type as the image, a real document or table from the trade
shown at full size, a texture that belongs to the material. Do not fill the
hole with drawn icons, abstract shapes, gradients or glows.

## 6. Working screens

- Put the answer or the task first. Kayak opens on the search form, not a
  greeting; Baremetrics sets the number about three times larger than the
  chart's labels and the change beside it.
- Spend density where people compare. FotMob fits ten teams and fifty results
  on a phone by using a letter in a coloured square, which also works without
  colour.
- Keep the control beside what it changes: Handsontable opens the filter on
  the column it filters and marks the whole column.
- Show place and progress in one fixed strip, as Kitchen Stories does with
  numbered segments under the recipe step.
- One accent for the action, one grey family, one radius scale. Build the
  empty, loading, error and long-text states before polishing the full one.

## 7. The phone is a second composition

Write a second plan table for 390 px. Decide per section what is cut,
reordered, pinned or swiped. Stacking the desktop columns is not a decision.
A page that persuades keeps one overlap, one bleed and one jump in scale;
most lose all three there. A working screen keeps the task and its main
action in the first view instead. Check 360 px for sideways scroll. On both sizes look at the large type
for letters that touch between lines, words broken in odd places and faces cut
by the edge.

## 8. Look at it the way it will be judged

Steps 1 and 3 always; 2 and 4 when there is time.

1. Shrink the full page to 300 px wide
   (`magick full.png -resize 300x strip.png`). Without reading a word you
   should see separate places, one loudest moment and an end. If it is one
   pale column, go back to the plan.
2. Put that strip beside two strong references at the same width and say what
   they have that yours lacks.
3. Ask a critic who did not build it, with the pictures and no explanation:
   "Is this layout basic? Which sections, and what single change would fix
   each?" A yes blocks, whatever the score. Only then give the references
   and the checklist of the other skills.
4. Remove one thing. If the page is better, look for the next.

## Reference searches

A screen library returns mostly what is typical. Use it to settle how a
state, table, form or flow works. For composition go to the live sites of studios, brands,
publishers and people known for design, scroll them to the end in a real
browser, and write down for each the one decision it settles. Set twenty
minutes for it: open the live sites named in [moves.md](moves.md) and two from
the client's own trade, take two that settle something, and start.
