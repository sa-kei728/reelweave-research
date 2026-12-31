# reelweave-research

[日本語](README.ja.md)

One repository for research, know-how, and plans. The conclusions are used for the settings of the features of [reelweave](https://github.com/sa-kei728/reelweave).

> The research is under way, one question at a time. The results so far are below (Japanese only).

- [Questions and their answers](questions/): the audience of DDR videos, how to make short videos, existing tools, and tuning of VOICEVOX
- Know-how: [short videos for people who do not play](knowledge/short-video-non-players.md), [tuning of VOICEVOX](knowledge/voicevox-comfort.md)
- [Plan for DDR videos](plans/ddr.md)
- [Decisions](docs/decisions/)

To add to them, use these:

- [How to write know-how](knowledge/README.md) (Japanese only)
- [Template of a plan](plans/template.md) (Japanese only)
- [Template of a question](questions/template.md) (Japanese only)

## What to look into

| Research | Question to answer | Kinds of sources | Where the conclusion is used |
|---|---|---|---|
| Know-how of videos that people like | How should the opening, the length of scenes, subtitles, effects, and the way of speaking be, so that people keep watching? | papers on viewing behavior, official material of YouTube, explanations by creators, taking good examples apart | the whole, cut, script, screen |
| Audience of DDR videos | Who watches, and why? Do the types of videos that people like for other BEMANI games also work for DDR? | views and comments of public videos, tournaments and official posts, voices of players | the whole, script, ddr |
| Tuning of synthetic Japanese speech | Which of readings, accents, pauses, and intonation should be corrected to make it easy for Japanese people to listen to? | papers on speech synthesis and listening, official material of the engines, experience of people who tune voices, our own comparisons | voice |
| Audience of Pokémon videos | Which to make, and for whom: battles, explanations, or ordinary commentary? | views and comments of public videos, official posts, voices of viewers | the whole, script, pokemon |
| Criteria for layout and encoding | How large must text be to be read on a phone? Is a difference between settings left after the site converts the video again? | papers on readability and picture quality, official recommended settings, our own measurements | screen, encode |
| Existing tools | Can we skip empty parts or add subtitles without building it? | official descriptions, trying them out | signals, cut, screen, voice |
| Rights and terms | Under what conditions may footage of games, music, synthetic voices, and sound effects be published? | official terms of the owners and providers | the whole, voice, decisions on publishing |

## Required (rough draft)

1. Keep papers, official material, public data, experience of creators, and our own results apart, and do not mix them.
2. For each question, write the condition for the end and the limit of time before starting.
3. Write in the conclusion which setting of which feature it is used for.

## Not in scope

- Putting recordings, music, or videos of other people into the repository.
- Copying the text of books and articles. Write the point in our own words, and name the source.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The rights to the names DanceDanceRevolution and BEMANI, and to their games, music, and images, belong to their respective owners, such as Konami Digital Entertainment. The rights to the name Pokémon, and to its games, music, and images, belong to their respective owners. Recordings, music, and images of games are not put into this repository.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
