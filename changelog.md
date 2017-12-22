# Changelog

### v0.31

USER-VISIBLE CHANGES:
- Fixed techs being reset if language is changed mid-game (Closes: #99)
  (MestreLion)
- Saved games list now sorted in in-game load dialog (MestreLion)
- Fixed events not being translated when language changes in-game (Closes: #128)
  (MestreLion)
- Fixed --singledir and --multidir being ignored for saves, preferences, music
  and error log. Also, if possible (Python >= 2.6), error.log is now created
  only when (and if) an error actually occurs. (MestreLion)
- Added Brazilian Portuguese (pt_BR) translation (Closes: #130)(MestreLion)
- Updated es_AR translation (Closes: #20)(justapawn)
- Try to use user's locale, or a similar language, as game language (MestreLion)
- Launcher for Linux is now "singularity"
- Revamped Options screen, including new resolutions (MestreLion)

OTHER CHANGES:
- Created .gitignore and .gitattributes files to aid development (Mestrelion)
- New i18n and hotkey approach. E:S is now fully translatable (MestreLion)
- New tools under utils/ dir (MestreLion)
- Use ~/.config/singularity for preferences dir, in a backward-compatible way
  with previous releases: if ~/.endgame is found it is used instead (MestreLion)
- Added ~/.local/share/singularity/music as additional source for music, with a
  symlink in preferences folder pointing to it (MestreLion)