# YAMP v0.3.1 (31/10/2026)
### Changes:
- [BREAKING] Uugh fixed a spelling mistake. Renamed ``InlineModifer`` -> ``InlineModifier``

<br><br>

# YAMP v0.3.0 (24/10/2026)
### Changes:
- [BREAKING] The parser is now instance based. This means that you can construct multiple different parsers with different options without interference.

<br><br>

# YAMP v0.2.1 (23/10/2026)
### Bugs fixed
- The add zero width space characters option caused the charmap for inline syntax to be offset.
- The charmap inside table cells didn't align whatsoever.
- Charmap caching chached to much if an extended line's parent got re-parsed.
- Cache data didn't get cleared propperly when removing big chunks of text. This resulted in some text breefly appearing

<br><br>

# YAMP v0.2.0 (4/09/2026)
### New features
- Inline syntax can now span across multiple lines in a single paragraph
- Html syntax can now span across multiple lines in a single paragraph and will remove any leading newline after it's tags

### Bugs fixed
- Cached nodes didn't call the finish() method on multiline parsers
- Certain multilines didn't parse when there was an empty line after them
- Code would also parse when there where more than 2 backticks
- Code blocks dissapeared sometimes when the ending backticks contained an extra character

<br><br>

# YAMP v0.1.4 / v0.1.5 (22/08/2026)
### New features
- The charmap now also includes a new ``line_idx_map`` which keeps track of the line index for each html character

### Bugs Fixed
- Codeblocks caused a weird offset in the charmap

<br><br>

# Yamp v0.1.3 (19/08/2026)
### New features
- The charmap now also includes a new ``line_map`` which is similar to the absolute map but then split into their corresponding lines

### Changes
- Color syntax now only parses when their color and text part contains atleast a single character
- code blocks are now only parsed when their last line is no more than ```
- Links are now only parsed when their text or link part contains atleast a single character
- Images are now only parsed when their source contains atleast a single character

<br><br>

# YAMP v0.1.2 (13/08/2026)
### New features
- Added the "debug" option which will output debugging info to the console when parsing

### Bug fixes
- A very weird and obscure bug with caching causing some parts of the markdown file to dissapear
- Fixed the naming inside some debug messages

<br><br>

# YAMP v0.1.1 (12/08/2026)
### New features
- new finish() method for the MultilineParser, it will fire once the node can't be extended anymore
- new static parse_ast() method for the MultilineParser which will parse a set of lines into an AST

### Bug fixes
- Block quotes didn't parse propperly when a node with higher priority generated first.
- Block quotes didn't parse propperly when no next line was present
- Fixed an issue where multiline nodes didn't get re-parsed when a line behind it changed