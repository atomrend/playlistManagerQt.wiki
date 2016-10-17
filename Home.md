This is a Qt GUI application to modify song metadata and create albums within the jukebox playlist XML file.

One section is devoted to maintaining the metadata for each song. For each song; its title, album, artist, genre, year, comment, favorite, and album art is editable.

The other section is to maintain the list of albums. Each album has a name, album art, shuffle toggle, and repeat toggle. Songs can either be added directly to an album, or a filtering algorithm can be specified.

### Filtering:
Filtering is similar to conditionals in programming. The categories that can be filtered are title, album, artist, genre, comment, and favorite. Valid operators are ==, !=, <, <=, >, >=, and =~ (regular expression). Conditional expressions can be grouped with standard AND (&&) and OR (||) operators, or negated (!). Use parenthesis to group expressions. Example: (artist == "Some Band" || GENRE == "Heavy Metal") && Favorite == 1