# Overview
The IUF Rulebook is written in LaTex, which is a typesetting programming language. This allows us to take plain text with some formatting rules which is then automatically compiled into a nice looking pdf document with automatically numbered sections, generated Table of Contents with in-document hyperlinks and other features. It also allows for a nice system of translation through the Transifex website. Volunteers that are only helping with the actual translation can proceed to the "**Translation Volunteers**" section below.

## Behind the scenes: Preparing the translation
The translation process proceeds as such:

1. The English IUF Rulebook is written in LaTeX
2. The English rulebook is committed using git and pushed to the GitHub server.
3. The automatic build processes is started using Travis CI
4. The build process takes each chapter and produces 'strings' of text to be translated
5. These strings are uploaded to the Transifex server for translation
6. IUF Volunteers translate these 'strings' into other languages
7. Approved IUF Volunteers review and confirm these translations to ensure they are correct and preserve LaTeX formatting
8. The build process downloads the translated strings from Transifex
9. Anywhere a string has been translated, it is applied to the rulebook for that language
10. The build process creates a translated pdf output of the rulebook. For any string that has not yet been translated, the build uses the original English text.
11. The translated pdf is uploaded to the IUF server where users can view the draft translated rulebook.
12. Possible last step: After complete translation of the rulebook into a language, the IUF Board could vote to accept the translation as the IUF Rulebook for that language.

# Translation Volunteers: How to use Transifex
Transifex is the platform