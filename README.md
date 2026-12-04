# Lyrics Phrase Search Engine

This is a Java project I did for my data structures class. You give it a phrase from a song, like "she loves you", and it looks through a file of over 10,000 songs and tells you which songs have that phrase in the lyrics. The best matches show up first.

I wrote it in NetBeans. Some of the starter code came from our professor and a few classes were done with classmates (see Credits at the bottom).

## Why I made it

It was a class assignment, but I liked it because it's something people actually use. When you search for a song by typing the words you remember, something like this is happening in the background. I wanted to see how you go from a huge text file to a list of songs sorted by how well they match.

## How it works

1. `SongCollection` reads `allSongs.txt` and turns every song into a `Song` object (artist, title, lyrics).
2. `SearchByLyricsPhrase` goes through every song and asks `PhraseRanking` to score it.
3. `PhraseRanking.rankPhrase()` makes the lyrics and the phrase lowercase, splits the phrase into words, and looks for those words in the same order. It uses `findExactWord()` so that "love" doesn't match inside "lovely". If all the words are found, the rank is the number of characters from the start of the first word to the end of the last word. If not, the song doesn't match.
4. Every match goes into a `RankedSong` (rank + song), the list gets sorted by rank, and the program prints the total and the top 10.

A smaller rank is a better match. If the phrase is there word for word, the rank is just the length of the phrase. For example "like a rolling stone" is 20 characters, so a perfect match gets rank 20.

## The classes

- `Song`: one song with artist, title and lyrics
- `SongCollection`: loads the song file into an array of songs
- `SearchByLyricsPhrase`: the main program, finds and sorts the matches
- `PhraseRanking`: finds the phrase in the lyrics and gives it a rank
- `RankedSong`: holds a song and its rank so they can be sorted together
- `SearchByLyricsWords`: an earlier part of the project. It builds a `TreeMap` from each word to a `TreeSet` of the songs that have it, skips the common words in `commonWords.txt`, and finds songs that have all the words (in any order)
- `SearchByTitlePrefix` / `SearchByArtistPrefix`: earlier parts that search by the start of a title or artist name
- `RaggedArrayList`: a two-level sorted list we built in class, used by the title search
- `CmpCnt`, `RALtester3`: helpers for counting comparisons and testing the list
- `P10timer`: runs 50 famous song quotes, checks the number of matches for each one and writes the time to `timeinfofile`

## Running it

Open the project in NetBeans. The main class is `student.SearchByLyricsPhrase` and it takes two arguments: the song file and the phrase. They are already set under Project Properties > Run:

```text
allSongs.txt "Like A Rolling Stone"
```

Then press Run. You can change the phrase there to search for something else.

## Example output

This is real output from running it with `allSongs.txt "school's out"`:

```text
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

And with `"She loves you"` it finds 58 songs, with the Beatles song at the top:

```text
Total songs found: 58
Rank: 13 Artist: Beatles, The Title: "She Loves You"
Rank: 13 Artist: Blondie Title: "Little Girl Lies"
Rank: 22 Artist: Beatles, The Title: "That Means A Lot"
...
```

When I run `P10timer`, all 50 test quotes give the right number of matches. The 50 searches take about 11 seconds.

## Challenges

- Matching whole words. If you only use `indexOf`, searching "love" also finds it inside "glove" or "lovely". That's why I wrote `findExactWord()`, which checks that the character before and after the word isn't a letter.
- Messy lyrics. The lyrics have line breaks, apostrophes and punctuation everywhere. I had to make everything lowercase, turn line breaks into spaces and split the phrase on anything that isn't a letter.
- Getting the ranking right. My ranking uses the first place in the song where all the words show up in order, and that's not always the tightest match. For example, Bob Dylan's "Like A Rolling Stone" gets rank 46 instead of 20. To fix it I would try every starting position and keep the smallest rank.
- Speed. The phrase search checks every song one by one, so it's slower than the word search that uses the `TreeMap` index. Using the index first to get a short list of songs and then ranking only those would make it faster.

## What I learned

- How to use `TreeMap`, `TreeSet` and `ArrayList` on a real problem, not just small examples
- How to make a class `Comparable` and sort objects by a value (`RankedSong` by rank)
- Working with strings in Java: `indexOf`, `split` with regex, cleaning up text
- That the way you measure a "good match" matters a lot, and small choices change the results
- How to test against expected results and time my code with `P10timer`
- Working on a project with starter code and other people's classes

## Credits

- Phrase search and ranking (`SearchByLyricsPhrase`, `PhraseRanking`, `RankedSong`): me, Joel Kalala. Yusra Mugorewase also worked on `SearchByLyricsPhrase`.
- Earlier parts of the project were done with classmates Yusra Mugorewase, James Tedder, William Brown and Milo Keys. Their names are in the revision history at the top of each file.
- Starter code and test programs: Prof. Bob Boothe, with formatting and JavaDoc by Anne Applin.
