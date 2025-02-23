Here is an example on 50 most sold video games in the genre of role-playing games.

```SQL
SELECT ?game ?gameLabel ?genreLabel ?unitsSold WHERE {
  ?game wdt:P31 wd:Q7889;  # Instance of Video Game
        wdt:P136 ?genre;    # Genre
        wdt:P2664 ?unitsSold.  # Units Sold

  FILTER(?genre = wd:Q744038)  # First-Person Shooter (FPS)

  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
ORDER BY DESC(?unitsSold)
LIMIT 50
```