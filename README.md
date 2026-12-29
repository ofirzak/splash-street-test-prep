# Splash-Street Test Prep

Maths and geometry practice for the start of grade 5, in Hebrew. The player picks a subject, answers the questions at each stop on the street, and unlocks a small game: water balloons, a maze or an arcade run. The cat comes from [Splash Street](https://github.com/ofirzak/splash-street).

It opens with a short illustrated story, shown on every visit and replayable from the home screen: as in Splash Street, Mitzi the cat has run off and her bell has broken. Each house holds one piece.

The questions follow a start-of-year grade 5 test by the Institute for the Advancement of Teaching, Learning and Social Integration (המכון לקידום ההוראה, הלמידה והאינטגרציה החברתית) at Bar-Ilan University. The solutions and hints were written for this game.

## Files

- `index.html`: the page, the games and the progress screen.
- `questions.js`: all the questions, answers, hints and solutions.
- `cat.webp`: the cat.
- `version.txt`: the current version number. Raise it together with `VER` in `index.html`, so open copies refresh themselves.

There is no build step and no server. To run it locally: `npx http-server .`

## Privacy

The name and answers stay in the browser of the device they were entered on. Nothing is sent anywhere. The fonts load from Google Fonts.
