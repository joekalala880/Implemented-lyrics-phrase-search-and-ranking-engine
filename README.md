# Lyrics Phrase Search Engine

## Overview

This project is a Java-based lyrics search engine that searches a large song database and finds songs that contain a user-specified lyrics phrase.

The program analyzes thousands of songs, identifies matching lyrics, ranks results according to phrase proximity, and returns the best matches first.

This project demonstrates object-oriented programming, searching algorithms, ranking algorithms, data structures, and text processing techniques.

---

## Features

- Search songs using a lyrics phrase
- Phrase matching across large song collections
- Ranking system that scores matches by closeness of words
- Returns the highest quality matches first
- Fast searching using indexed lyric words
- Supports thousands of songs efficiently 

---

## Technologies

- Java
- Object-Oriented Programming (OOP)
- TreeMap
- TreeSet
- ArrayList
- Custom Ranking Algorithms
- NetBeans IDE

---

## Project Structure

### SearchByLyricsWords

Indexes lyric words from all songs and creates a searchable database.

### PhraseRanking

Calculates a rank score for a phrase match.

Lower scores indicate better matches.

### SearchByLyricsPhrase

Searches for phrases and returns matching songs ranked from best to worst.

### RankedSong

Stores song information together with ranking values.

### SongCollection

Loads and manages the complete song database.

---

## Example

Input:

```text
allSongs.txt "school's out"
```

Output:

```text
Total songs found: 45

Rank: 80 Artist: Bruce Springsteen Title: "Rosalita (Come Out Tonight)"
Rank: 119 Artist: Bob Dylan Title: "Like A Rolling Stone"
Rank: 143 Artist: Steppenwolf Title: "Hard Rock Road"
```

---

## Algorithms Used

### Lyrics Indexing

The program scans every song and builds an index of lyric words.

This allows fast retrieval of songs containing specific words.

### Phrase Ranking

For each candidate song:

1. Locate all phrase words.
2. Verify that words appear in the correct order.
3. Calculate distance between first and last matched word.
4. Assign ranking score.
5. Sort matches from lowest rank to highest rank.

Time complexity is significantly improved compared to scanning every song repeatedly.

---

## Learning Objectives

This project demonstrates:

- Java programming
- Data structures
- Searching algorithms
- Sorting algorithms
- Text analysis
- Software design
- Object-oriented programming

---

## Author

Joel Kalala

Computer Science Student
