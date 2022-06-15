Almost all modern games support localization in one form or another. Game localization is the proces of creating localized resources (in-game text, subtitles, fonts, graphics, ...) so that the game can be consumed by people from target region in their native language.

Official localization proces is inherent part of game production. Game authors provide resource files that are being translated by contracted localization team. Localized resources are then included in the final product.

Fan based localization has to overcome few more obstacles. First, without the support of original game developers, you need to somehow locate and extract resources that are to be translated. You also need to get all the metadata you can find to support the translation process (e.g. who is talking to whom for dialogue subtitles).

The translation proces itself is pretty much the same as with official tranlation. And after translation you need to generate new resources that can be imported back in the game. This last task is critical and its complexity pretty much depends on the game engine.

Overall fan based game translation can be summarized as follows:

1. analyze game files and locate resources for translation
2. extract resources for translation in their raw form
3. generate translation project and translate stuff
   * use translation tools you are comfortable with
   * have project with as much metadata as possible
   * having other official translations at hand is very helpful
4. compile game resources from the translation project
5. define proces of actually making the game use your translation
   * plan ahead how you want to distribute and install final translation

Step 2 and 4 are steps that l10n-toolbox tries to help with.
