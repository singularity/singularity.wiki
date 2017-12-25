# Changelog

### v0.31

MAJOR CHANGES:
- Added/Updated/Fixed translations: 
  de_DE (scotty007), es_AR (justapawn, Syl, MestreLion), es_MX (eaglexboy, MestreLion),
  fr_FR (Syl), it_IT (Betacentury), pt_BR (MestreLion, Dafne Saqueti),
- Make E:S compliant to the XDG Base Directory Specification (MestreLion)
- Revamped Options screen, including new resolutions and language changes (MestreLion)

MINOR CHANGES:
- Display current game difficulty in map screen (MestreLion)
- Saved games list now sorted in in-game load dialog (MestreLion)
- Launcher for Linux is now "singularity"
- Add a Cancel button to Options and automatically save options on OK (MestreLion)
- Restart game if language changes

BALANCE
- Reduced cost of reality bubble from 8tr to 800bi (evilmrhenry)
- Limit on player's cash to Pi (MestreLion)

BUG FIXES:
- Fixed build times being affected by game speed (Xenega)
- Fixed techs being reset if language is changed mid-game (MestreLion)
- Fixed events not being translated when language changes in-game (MestreLion)
- Fixed time throttler miscalculating secs_passed (abenkovskii)

OTHER CHANGES:
- utils/languages: fix bugs and improve docs (added --help)
- Fixed --singledir and --multidir being ignored for saves, preferences, music
  and error log. Also, if possible (Python >= 2.6), error.log is now created
  only when (and if) an error actually occurs. (MestreLion)
- Created .gitignore and .gitattributes files to aid development (Mestrelion)
- New i18n and hotkey approach. E:S is now fully translatable (MestreLion)
- New tools under utils/ dir (MestreLion)