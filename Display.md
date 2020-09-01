### Map display

ASCII for now and for the foreseeable future, as in rougelikes. Letters are especially well recognized by the human eye, by design and by training, so tiles are not a substitute for big maps and isometric tiles additionally break the map metaphor. Perhaps, in the distant future, we can have an optional 3D interface, with both first person and free overhead camera, as in UFO: AI, though collision detection and visibility rules will need adjusting. It may also seem a bit flat, with only one level visible at once, though obstacles will have different height and characters will be able to climb some of them (as in UnAngband). Hiding behind big obstacles and peeking from behind them can be implemented in ASCII interface by a terrain type that is not passable and cannot be shot through, but does not block vision.

### Other displays

If needed, multiple windows or subwindows will be available for minimap, backpack, etc. Before that, hotkeys and menu will switch view modes on the main screen.

Update: now we have half width mono fonts and even narrower proportional fonts for display of any longer texts transiently overlaid on the map.

### Colours

The assumption is that due to the bold font used for dark colours,
dark red, green, blue (RGB) are more pronounced that their bright versions.
It helps that they are saturated and the bright versions are pastel.
Brown is subdued, yellow is perhaps the most visible, but it's rendered
in thin font, so it's not overdone. Also bright pink and cyan
are so jarring that their dark counterparts are comparatively
less noticeable. So, the alarm colours are:
Red, Green, Blue, BrYellow, BrMagenta, BrCyan and BrWhite.

The following 3 of the 16 colours are used specially:
* Black --- background
* BrBlack --- easily lost among others; not for messages, only for long text
* AltWhite --- only used in frontend hacks to lead an eye along text a line

Meaning of colours in various contexts:

```
Color     | messages           | highlight   | animation          | status line       | terrain         | misc
-------------------------------------------------------------------------------------------------------------------
Red       | very bad event     | aim         | wound, death       | stat below norm   | burning, trap  | weapon that burns
BrRed     | bad event          |             | wound, death, burn | stat just lowered | burning, trap  | harmful condition, weapon that burns
Magenta   | risk               |             | teleport, displace | stat overfull     | was hidden     | weapon that wounds 
BrMagenta | grave risk         | their stash | spot enemy, vanish |                   | hidden, active | weapon that wounds
Green     | very good event    | selected    | heal, steal        | stat above norm   | inert, plant   | 
BrGreen   | good event, vista  |             | heal, steal        | stat just lowered | inert, plant   | beneficial condition
Blue      | sleep              | asleep      | block, miss        | asleep            | active, trap   |
BrBlue    | wake up, greed     |             | block, proj. clash |                   | active, trap   | weapon without cooldown 
Cyan      | neutral event      | we dominate |                    |                   | inert, steel   | weapon with cooldown 
BrCyan    | rare neutral event |             | hit                |                   | inert, steel   | weapon with cooldown 
Brown     | searching, ID      | us dominate | burn               | stat not enough   | obstacle       |   
BrYellow  | meta, prompt, stop | pointman    | 0-damage hit       |                   | obstacle       | 
White     | boring             | our stash   |                    | stat nominal      | inert          | 
BrWhite   | gameover result    |             |                    |                   | inert          | the colour of heroes 
```
