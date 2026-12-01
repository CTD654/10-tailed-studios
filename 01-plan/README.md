# One Move Behind
![10 tailed studios logo](logo.svg)

**Make your last move count twice.** A keyboard puzzle game for PC. Chace selected direction A and renamed Carbon Copy Studio **10 tailed studios**. The fox now doubles as the player sprite. Ten alternating tails carry the cream player and blue echo colors into the studio mark.

[Open the one-page visual idea sheet](idea-sheet.svg) · [Open the three-shot picture strip](storyboard.svg)

## Rules for the prototype
Each arrow attempts one orthogonal step. Check walls and the gate before moving. A blocked step costs no turn and leaves the echo in place. After a legal step the echo occupies the player's previous tile, then the gate updates. The fox can leave a gate tile after it closes behind them. Each room starts without an echo. R resets the room and move count. Reaching the flag finishes the room and saves its best count for the session.

## Players and scope
Main audience: PC players who enjoy short turn-based puzzles. Arrow keys and an untimed board let players think through one move at a time.

| Example player | What they want | Design response |
|---|---|---|
| Ari, 16, plays chess puzzles between classes | A short challenge worth solving twice | Three small rooms with personal move records |
| Jo, 18, likes escape rooms and takes time reading layouts | Time to understand cause and effect | Fixed camera, untimed turns, instant restart |

| Familiar game | Shared appeal | Our difference |
|---|---|---|
| Chess | Think one move ahead | Predict your own echo and plan around a switch |
| Minecraft | Pressure plates can operate doors | One tile of movement creates a helper on the tile you left |
| Undertale | Read a pattern before acting | The player creates the pattern and can pause between every step |

| Priority | Features |
|---|---|
| Five required | 1. Grid movement with one-turn echo  2. Linked plate and gate  3. Three fixed rooms with exit flags  4. Single-key restart  5. Per-room move count and session best |
| Three later | 1. Extra room pack  2. Remappable keys  3. Saved replay of best route |
| Two cuts | 1. Online co-op would split control of the central puzzle. 2. A level editor would require a second interface and puzzle validation. |

## STUDIO 02 shot notes
Keep the camera fixed. Use the same five tiles and movement direction across cuts. Panel one shows the starting position, panel two the second step, and panel three the third step. Animate the cream fox first, slide the blue echo into its previous square, then move the bars. Hold each result for one second. End on one final Right onto the flag and a four-move finish.

## Studio jobs
Proposed team roles for planning purposes.

| Job | Owner | Handoff |
|---|---|---|
| Design | Chace | Draw rooms and give gate-order rules to code and testing |
| Code | Sam | Turn rules and art into a playable room for testing |
| Art | Riley | Draw a solid fox and a hollow echo. Check both in grayscale at play size before handing sprites to Sam and the ads team. |
| Sound | Riley | Match two short cues to gate opening and room finish |
| Testing | Alex | Show the grayscale board to two new players. Ask each to point to the piece they control. Send sprite mix-ups to Riley. |
| Ads | Riley | Use a tested room to cut a truthful 15-second clip |
| Player support | Alex | Collect room number and input sequence from reports |
| Project management | Chace | Prioritize fixes, approve scope and schedule retests |

## Work board
| Stage | Future tasks in order | Ready to advance when |
|---|---|---|
| Try the idea | 1. Chace sketches the tutorial. 2. Riley makes paper fox tokens. 3. Alex watches two players predict the third step. | Both can explain which piece holds the plate, or Chace revises the tutorial. |
| Make it | 4. Sam implements legal steps and gate checks. 5. Riley checks the hollow echo in grayscale and supplies the sprites and timed cues. 6. Chace lays out all three rooms after room one works. | Every exit is reachable and each room resets. |
| Test it | 7. Alex checks blocked moves and closing gates. 8. Alex tests sprite recognition in grayscale, then logs the first mistaken move prediction. 9. Sam fixes the highest-impact issue and Alex repeats that input sequence. | Both players identify the solid fox on their first try and explain the gate. If either confuses the sprites, Riley widens the outline and Alex retests. |
| Release it | 10. Riley cuts the approved room footage. 11. Chace packages the PC build and controls. 12. Alex triages player reports by room and steps. 13. Sam fixes confirmed blockers and Alex retests before Chace publishes a patch. | Download works, footage matches play and each blocker has an owner. |

## Design review
A. **Which fox is which?** The two sprites share a silhouette. Give the echo a hollow center and test the art in grayscale.
B. **Why can I enter a closing gate?** Its timing could look like a glitch. Show a latch catching behind the player and add a distinct closing cue.
C. **Why replay a straight corridor?** Room one has only one sensible route. Give room three a fork with two solvable paths of different lengths.

**Chace chose A.** Originally the two foxes used the same filled sprite with different colors. The revised echo has a transparent center, so the floor shows through it while the player stays solid. This gives players a shape cue even in grayscale. Compare the two foxes above the plate in the idea sheet or in the middle storyboard panel. Riley owns the revised art and Alex owns the player check before release. The player test is planned for STUDIO 02–04.


