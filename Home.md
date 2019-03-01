Hello and welcome to the Braille Music Notator wiki!

Latest news:

I've just finished merging in a large branch I've been messing with for the last month or so. Here is the description from the pull request:

Huge overhaul of the program, involving two major changes:

- Translated braille cells are now created dynamically from an XML definition file
- Control area is now created dynamically from an XML definition file

Having braille cells created from an XML file not only simplifies adding new characters but will allow localization into other languages. This process reduced a lot of the complications such as tracking blank cells in the score and checking contiguous cells for character recognition. The `notation.js` file is now dramatically shorter and less complicated because all the hard-wired stuff is removed.

Having control area created dynamically will also make localization possible and will additionally allow for the creation of different control surfaces to match user preference and allow larger character sets.

Additionally, I've pulled out all localizable strings and centralized them in `localization.js`. Because the contextual help is all now defined in the controls XML file, I've removed `help.js`.

In addition to these changes, many, many smaller tweaks and fixes were included. Most visible are the modification and addition of more repeat markings, the switch to allow the space bar to move the cursor forward one cell and the use of the tab key (and shift-tab) to switch between keyboards in the control area. I'm sure there are many others but I've been working on this branch for a month so I've forgotten.

Thanks to Dr. Sevan Part from Bartın University in Turkey, I've added the beginnings of a Turkish localization. This includes the addition of microtonal accidentals on Keyboard 5 (also available in the English localization) and the creation of a set of Turkish localized XML files in `control/tr/` and `cellfonts/tr/`. I do not have a mechanism added in yet for switching localizations but I plan to add one. In the meantime, the localization can be switched on line 8 of `initialization.js`:

`localize('en'); // for English`

`localize('tr'); // for Turkish`

-- Toby Rush, 3-1-2019