## _Place your custom scripts in scripts.txt file_ ##
You can place them in defaultscripts.txt but they will be overwritten if you redownload and replace all the files.  
[some examples](/ssz7-ch2/OsuPracticeTools/wiki/Custom-script-examples)

# Script Format #
`hotkey: command -option value`  
[Hotkey](#hotkey-format) | [Command](#command-format) | [Option & Value](#option--value-format)

Each hotkey can have multiple commands. Separate commands with `|` e.g.  
`0: create -r 1.1 | create -r 1.2`  
or add a new line with the same key e.g.  
`0: create -r 1.1`  
`0: create -r 1.2`  

This will run both `create -r 1.1` and `create -r 1.2` when alt + 0 is pressed

## Hotkey Format ##
__ALL HOTKEYS REQUIRE ALT TO BE PRESSED__  

`modifierKey + key/key`

You can use any keys from [here](https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.keys?view=net-5.0) except for control, alt, and shift keys  
e.g. `NumPad1: create -r 1.1`

To use multiple keys, separate each key with `/`  
e.g. `A/1: createmaps -r 1.1`  
_Note: the order does matter_ `A/1` != `1/A`

You can also add c or s before key to require ctrl and/or shift key to also be pressed down in addition to alt  
e.g. `s + S: creatediffs -spinner`


## Command Format ##

There are currently 14 commands:

Command      |Description
-------------|-
create       |creates a map
add          |adds a map (to list stored in memory)
del          |removes current map in osu from map list <br />(or last added map if current map isn't in list)
clearmaps    |clears maps
createmaps   |creates maps
adddiff      |adds a practice diff (to list stored in memory)
enddiff      |sets the end time for the last added practice diff
updatediff   |modifies start time of current practice diff in game
updatediffend|modifies end time of current practice diff in game
deldiff      |remove last added practice diff
cleardiffs   |clears practice diffs
creatediffs  |creates practice diffs
set          |set the global options (only supports cs, ar, od, hp, and rate currently)
reload       |reloads scripts from files


__WARNING:__  
List of maps __won't__ be cleared until clearmaps is called or if `addmap` or `createmaps` hasn't been called for over ~10 minutes  
List of practice diffs will be cleared when map is changed or if `add` or `creatediffs` hasn't been called for over ~10 minutes


## Option & Value Format ##

A dash `-` is required before the option  
There must be a space  between option and value

_only these commands have options_ (`add`, `set`, `create`, `creatediffs`, `createmaps`)

Option |Description|`example`
-------|-----------|-
g      | use global options
r      | _(decimal) between 0.1 and 5_<br />changes the speed/rate of a map | `-r 1.1`
bpm    | _(decimal) bpm / original bpm is between 0.1 and 5_<br />changes the speed/rate of a map to specified bpm<br />overrides value from r | `-bpm 200`
pitch  | changes pitch with rate (nightcore / daycore)
hr     | applies hr to map
flip   | `h`<br />flips map vertically, horizontally if h is included | `-flip h`
rs     | removes spinners
cs     | _(decimal) between 0 and 10_<br />changes circle size | `-cs 3`
ar     | _(decimal) between 0 and 10_<br />changes approach rate | `-ar 2`
od     | _(decimal) between 0 and 10_<br />changes overall difficulty | `-od 8.8`
hp     | _(decimal) between 0 and 10_<br />changes hp drain rate | `-hp 9.9`
f      | _(text) text must be in quotes_ `"` _or_ `'`<br />changes the name format (more info in [Name Format](#name-format) section) | `-f "{v} {mc}x"`
fauto  | _(text) text must be in quotes_ `"` _or_ `'`<br />add on to the auto name format | `-fauto "{mc}x"`

_Note:_  
max and min can be added before cs, ar, or od to specifiy min and max limit  
e.g. `-maxcs 4` (if cs is > 4, changes cs to 4)

HR is applied first, then rate change, then cs/ar/od/hp modifications

__Options specific to `creatediffs`__

Option |Description|`example`
-------|-----------|-
i      | _(decimal) # of hit objects/measures_<br />creates diffs at intervals of specified value<br />add `m` at end of number to specify measures | `-i 16m`
c      | _(integer) how much combo<br />override the default combo amount | `-c 100`
order  | `time` _or_ `rev`<br />specifies the index order<br />default is add order, time for order by time, rev for order by time reversed | `-order time`
next   | _(integer) how far to extend each diff_<br />specifies when practice diff ends<br />each diff's end time will be extended by x diffs<br />e.g. the example on right, each diff will include itself, the next diff, and the next next diff  | `-next 2`
spinner| use spinners for generating combo
slider | _(integer) duration of slider in milliseconds_<br />use slider for generating combo | `-slider 830`
gap    | _(integer) in milliseconds_<br />the duration between generated combo and start of practice diff | `-gap 300`
b      | _(text) text must be in quotes_ `"` _or_ `'`<br />load from bookmark diff with specified name | `-b "(Split)"`
save   | _(text) text must be in quotes_ `"` _or_ `'`<br />save times to bookmark diff with specified name | `-save "(Split)"`
cc     | _(integer) number of skin colors_<br />use circles to adjust combo colors | `-cc 4`


## Name Format ##

You can place keywords in brackets to get info like cs or bpm  
e.g. `{CS}`  
Keywords are case sensitive. Capitalized keywords will automatically add a space and other characters  
e.g. `a word{CS}` -> `a word CS3.5`

Keyword|Description|`example`
-------|-----------------------------|-
v      | map difficulty name/version | `Insane`
l      | length of map               | `5:14`
mc     | max combo of map            | `1337`
R      | speed/rate                  | ` 1.2x`
BPM    | bpm of map                  | ` (222bpm)`
CS     | circle size                 | ` CS4`
AR     | approach rate               | ` AR9.1`
OD     | overall difficulty          | ` OD7`
HP     | hp drain rate               | ` HP8.8`
HR     | hard rock                   | ` HR`
FLIP   | flip direction              | ` FlipH`
RS     | remove spinners             | ` No Spinners`

__Specific to `creatediffs`__  

Keyword|Description
-------|-
i      | index of diff in the list
ai     | auto index
n      | total diffs
s      | start time
e      | end time
c      | amount of combo generated
sc     | combo at start of diff
ec     | combo at end of diff