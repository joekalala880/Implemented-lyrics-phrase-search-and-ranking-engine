# Lyrics Phrase Search

This was the last part of a ten-part project in CSCI 290 at SMCC (fall 2023). Over the semester we built a search application on top of a file of 10,514 songs (`allSongs.txt`). Each part used the classes from the part before, so by Part 10 the project had a song loader, a custom sorted list, prefix searches by title and artist, a word index, and finally this phrase search.

In Part 10 you give the program a phrase you remember from a song, and it finds every song that has those words in that order and ranks them so the closest match comes first.

## Running it

It's a NetBeans project (Java with Ant). The main class is `student.SearchByLyricsPhrase`, and the run arguments are already set in Project Properties > Run to `allSongs.txt "Like A Rolling Stone"`. You can change the phrase there and press Run. From the command line, after building:

```
java -cp build/classes student.SearchByLyricsPhrase allSongs.txt "school's out"
```

This is the real output for that search:

```
Total songs found: 45
Rank: 80 Artist: Bruce Springsteen Title: "Rosalita (Come Out Tonight)"
Rank: 119 Artist: Bob Dylan Title: "Like A Rolling Stone"
Rank: 143 Artist: Steppenwolf Title: "Hard Rock Road"
Rank: 148 Artist: Blondie Title: "Kidnapper"
Rank: 223 Artist: Kinks, The Title: "Working At The Factory"
Rank: 225 Artist: Ramones Title: "In The Park"
Rank: 240 Artist: Bonnie Raitt Title: "Hell To Pay"
Rank: 244 Artist: Alabama Title: "Reckless"
Rank: 282 Artist: Sly And The Family Stone Title: "Somebody's Watching You"
Rank: 288 Artist: Ramones Title: "Rock 'N' Roll High School"
```

And "She loves you" finds 58 songs, with the Beatles song at the top with rank 13.

## How the ranking works

I worked on `PhraseRanking`, `RankedSong` and `SearchByLyricsPhrase`.

`PhraseRanking.rankPhrase()` makes the lyrics and the phrase lowercase, turns line breaks into spaces, and splits the phrase on anything that isn't a letter. Then it looks for the words in order. The rank is the number of characters from the start of the first word to the end of the last word, so a smaller number is a better match. If the phrase is in the song word for word, the rank is just the length of the phrase. "like a rolling stone" is 20 characters, so a perfect match gets 20. If any word is missing, the rank is -1 and the song doesn't match.

`RankedSong` holds a song and its rank and implements `Comparable`, so `SearchByLyricsPhrase` can put all the matches in a list, sort it by rank, and print the total and the top 10.

## Bugs I worked through

The hardest part was matching whole words. `indexOf("love")` also finds "love" inside "glove" or "lovely". In my December 1 version, I checked if the letters before and after the match were letters, but if the first match was inside another word, I returned -1 right away. That meant songs that had the real word later in the lyrics were missed. In the final version, I moved that check into `findExactWord()`, which keeps searching forward until it finds the word on its own or reaches the end of the lyrics.

The ranking still isn't perfect. My code uses the first place in the song where all the words show up in order, not the closest one. Bob Dylan's "Like A Rolling Stone" gets rank 46 instead of 20 because of that, and some of my ranks are different from the ones in our professor's sample file (`sampleResults_She_loves_you.txt`). To fix it, I would need to try every starting position and keep the smallest rank.

## Testing and speed

`P10timer` was the test program we were given. It runs 50 famous song quotes, checks that each one returns the expected number of matches, and writes the time to `timeinfofile`. My version gets all 50 counts right. The `timeinfofile` in the repo is from my run in December 2023 (16,951 ms on my computer at the time). When I ran it again in December 2026, it took about 11 seconds.

It's slow because `SearchByLyricsPhrase` checks every song in the file. In Parts 7 and 8 we built `SearchByLyricsWords`, a `TreeMap` from each word to a `TreeSet` of the songs that contain it. Using that index first to get a short list of songs and only ranking those would make the search a lot faster. I didn't connect them.

## The rest of the project

The other classes are from the earlier parts, and some were written with my group:

- `Song` and `SongCollection` read the data file into an array of songs. Prof. Bob Boothe wrote the starting code, and I worked on `SongCollection` with James Tedder.
- `RaggedArrayList` is a sorted two-level array list we built over three parts. I worked on the `findFront()` and `findEnd()` searches, and William Brown and Milo Keys also fixed and cleaned up parts of it.
- `SearchByTitlePrefix` keeps the songs in a `RaggedArrayList` sorted by title, and `SearchByArtistPrefix` uses a binary search on the songs sorted by artist. Both count their comparisons with `CmpCnt`. I worked on these with Yusra Mugorewase.
- `SearchByLyricsWords` (Parts 7 and 8) builds the word index and finds songs that contain all the words in any order.

Yusra Mugorewase also worked on `SearchByLyricsPhrase` with me. The names and dates for each change are in the revision history at the top of each file. The starter code, test programs and song data came from Prof. Bob Boothe, with formatting and JavaDoc by Anne Applin.
