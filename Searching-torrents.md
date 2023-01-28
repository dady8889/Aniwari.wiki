**Searching** is provided as a **best-effort** service, and sometimes it is necessary for the user to alter it manually.

Often, one of the following scenarios happens:
- Anime episode gets postponed
- Multiple anime episodes get aired at once
- Anime is split into parts and breaks the number sequence
- Anime changed the schedule day/time

There is no API that can perfectly match the name of anime and episode into what people name their torrents.  
Therefore, Aniwari provides a way for the user to edit for what they search using a **search string**.

You can edit the search string for any anime in your watchlist by clicking on the `Edit` button near the title.

This feature is explained on the following example.


## Example - Danmachi S4

- Danmachi S4 had been split into 2 parts.
- Part 1 had 11 episodes.
- The english name for Danmachi is `Is It Wrong to Try to Pick Up Girls in a Dungeon? IV Part 2`.
- The romanized (also known as default on MAL) name is `Dungeon ni Deai wo Motomeru no wa Machigatteiru Darou ka IV: Fuka Shou - Yakusai-hen`.
- The name on Nyaa is `Dungeon ni Deai o Motomeru no wa Machigatte Iru Darouka - Familia Myth IV Part 2`

This is basically the worst case scenario - Aniwari won't be able to search for this anime because the default name from MAL is different than what people name it on Nyaa. In addition, some torrents ignore that the season has been split into two parts and continue the number sequence (i.e. the first episode of part 2 is EP12)

Aniwari will set the default search string for this anime as: `Dungeon ni Deai wo Motomeru no wa Machigatteiru Darou ka IV: Fuka Shou - Yakusai-hen @ep`  
Where `@ep` is a placeholder for the episode, padded with zeros (e.g. `01`, `02`, ...)

To fix the naming issue, we will set the search string to: `Dungeon ni Deai S4 @ep`  
However, we still have issue with the episode's sequence.

To fix the sequence issue, Aniwari understands the following syntax: `Dungeon ni Deai S4 @ep+11`  
Which means: `Add 11 to the current episode`.

Now, if we search for episode 1 of Danmachi S4 Part 2, it will search for `Dungeon ni Deai S4 12`.

![searchstring_danmachi](https://user-images.githubusercontent.com/5238573/215181439-f1df45cc-8db9-4d72-a923-a2b706c48542.gif)

## Search string syntax

The following table shows how you can format your search string.

| Placeholder | Meaning | Example |
| ----------- | ------- | ------- |
| `@ep` | Episode number padded with zeroes | `01` `04` `12` |
| `@EP` | Episode number | `1` `4` `12` |
| `@ep+N` `@EP+N` | Episode number + N | `@ep+11` `@EP+12` `@ep+1` |

## Search user preferences

This feature is also used for user preferences, such as screen resolution, encoding, release group, etc.

### Examples
`SubsPlease Dungeon ni Deai @ep+11 1080p`  
`Urusei Yatsura HEVC 720p`

