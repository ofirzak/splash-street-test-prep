# ה' בריבוע (Grade 5, Squared)

Maths and geometry practice for the start of grade 5, in Hebrew. Previously called Splash-Street Test Prep, which is still the name in the address. The player picks a look and a subject, answers the questions at each stop on the street, and unlocks a small game: water balloons, a maze or an arcade run. The cat comes from [Splash Street](https://github.com/ofirzak/splash-street).

The questions follow a start-of-year grade 5 test by the Institute for the Advancement of Teaching, Learning and Social Integration (המכון לקידום ההוראה, הלמידה והאינטגרציה החברתית) at Bar-Ilan University. The solutions and hints were written for this game.

## Files

- `index.html`: the page, the games and the progress screen.
- `questions.js`: all the questions, answers, hints and solutions.
- `cat.webp`: the cat.
- `version.txt`: the current version number. Raise it together with `VER` in `index.html`, so open copies refresh themselves.

Four looks, asked for on the first visit and changed from the home screen: street, football, glitter and pop art. Each is a set of CSS variables plus its drawings in `art()`, `badge()` and `orb()`.

The music is written in code (`TUNES` in `index.html`) and plays through Web Audio, with no sound files. Browsers start it only after the first touch.

There is no build step and no server. To run it locally: `npx http-server .`

## Privacy

The name and answers stay in the browser of the device they were entered on. Nothing is sent anywhere. The fonts load from Google Fonts.
