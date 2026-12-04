# Lyrics Phrase Search

Java project from my data structures class. You give it a phrase from a song, it searches `allSongs.txt` (10,514 songs) and lists the songs that contain the words of the phrase in order, best match first.

## Ranking

`PhraseRanking.rankPhrase()` lowercases the lyrics, splits the phrase on anything that isn't a letter, and looks for the words in order. `findExactWord()` makes sure a word only matches as a whole word ("love" doesn't match inside "glove"). The rank is the number of characters from the start of the first word to the end of the last one, so a smaller rank is a better match. A word-for-word match gets a rank equal to the phrase length (20 for "like a rolling stone").

`SearchByLyricsPhrase` ranks every song, wraps each match in a `RankedSong`, sorts by rank and prints the top 10.

It only checks the first place in a song where the words appear in order, not every place. That's why Bob Dylan's "Like A Rolling Stone" gets rank 46 instead of 20. The search also goes through every song. The word index from an earlier part of the project (`SearchByLyricsWords`, a `TreeMap` from word to a `TreeSet` of songs) could be used to narrow it down first.

## Running

In NetBeans the main class is `student.SearchByLyricsPhrase` and the arguments are already set to `allSongs.txt "Like A Rolling Stone"`.

```
$ java -cp build/classes student.SearchByLyricsPhrase allSongs.txt "school's out"
Total songs found: 45
Rank: 80 Artist: Bruce Springsteen Title: "Rosalita (Come Out Tonight)"
Rank: 119 Artist: Bob Dylan Title: "Like A Rolling Stone"
Rank: 143 Artist: Steppenwolf Title: "Hard Rock Road"
Rank: 148 Artist: Blondie Title: "Kidnapper"
Rank: 223 Artist: Kinks, The Title: "Working At The Factory"
...
```

`P10timer` runs 50 famous quotes and checks the number of matches for each. All 50 are correct, and the 50 searches take about 11 seconds.

## Other parts of the project

Earlier parts are in the same package: `SearchByTitlePrefix` and `SearchByArtistPrefix`, `RaggedArrayList` (a two-level sorted list), `SearchByLyricsWords`, and `CmpCnt` for counting comparisons.

I wrote `PhraseRanking`, `RankedSong` and `SearchByLyricsPhrase`. Yusra Mugorewase also worked on `SearchByLyricsPhrase`. Earlier parts were done with classmates Yusra Mugorewase, James Tedder, William Brown and Milo Keys (see the revision history in each file). The starter code and test programs are from Prof. Bob Boothe, with JavaDoc by Anne Applin.
