# API Reference

This repository contains small instructional projects in Ruby and C. This document catalogs public modules, classes, and functions, and provides examples and usage guidance.

- Audience: students learning programming fundamentals
- Conventions: Ruby methods are globally defined unless in a class; C functions use standard C prototypes

## Contents
- Ruby Utilities (input functions)
- Music Albums and Tracks
- File Handling Helpers
- Sorting Visualiser (Gosu)
- GUI/Game examples (Gosu)
- Text Music Player
- Hospital Charges calculators
- Array Search helpers
- Simple Menus and Record types
- C User Input Library
- C Samples (Hello World, Name Tester)

---

## Ruby: Input Functions
Files: `projects/*/input_functions.rb`

Public functions:
- `read_string(prompt) -> String`
- `read_float(prompt) -> Float`
- `read_integer(prompt) -> Integer`
- `read_integer_in_range(prompt, min, max) -> Integer`
- `read_boolean(prompt) -> Boolean`

Example:
```ruby
require_relative 'input_functions'
name = read_string('Enter your name: ')
age = read_integer_in_range('Enter age: ', 0, 120)
likes_ruby = read_boolean('Do you like Ruby? (yes/no): ')
```

Notes:
- `read_boolean` returns true for 'y', 'yes' (case-insensitive per file), else false.

---

## Ruby: Music Models (Album, Track)
Representative files: `projects/7.1P-Music_Player/music_player.rb`, `projects/6.1T-Album_File_Handling/album_file_handling.rb`, `projects/6.2T-Array_Search/track_search.rb`

Classes:
- `Album`
  - Attributes: `title`, `artist`, `genre`, `tracks`
  - Initialize: `Album.new(title, artist, genre, tracks)`
- `Track`
  - Attributes: `name`, `location` (or `track_title`, `track_location` in other tasks)
  - Initialize: `Track.new(name, location)`

Functions (7.1P):
- `read_albums(music_file, albums) -> Array<Album>`
- `read_album(music_file) -> Album`
- `read_tracks(music_file) -> Array<Track>`
- `read_track(music_file) -> Track`
- `print_albums(albums)`, `print_album(album)`, `print_tracks(tracks)`, `print_track(track)`
- `print_album_names(albums)`
- `update_album(albums) -> Array<Album>`
- `modify_menu(albums) -> Integer`

Usage example:
```ruby
file = File.new('albums.txt', 'r')
albums = read_albums(file, [])
print_albums(albums)
print_album_names(albums)
albums = update_album(albums)
```

Data format expected (example):
```
2                 # number of albums
Title A
Artist A
Genre A
3                 # number of tracks
Track 1
/path/track1.mp3
Track 2
/path/track2.mp3
Track 3
/path/track3.mp3
... next album ...
```

---

## Ruby: Track File Handling
File: `projects/5.2T-Track_File_Handling/track_file_handling.rb`

Classes:
- `Track`
  - Attributes: `track_title`, `track_location`
  - Initialize: `Track.new(track_title, track_location)`

Functions:
- `read_tracks(music_file) -> Array<Track>`
- `read_track(a_file) -> Track`
- `print_tracks(tracks)`, `print_track(track)`

Example:
```ruby
file = File.new('input.txt', 'r')
tracks = read_tracks(file)
file.close
print_tracks(tracks)
```

---

## Ruby: Sorting Visualiser (Gosu)
File: `projects/10.3C-Sort_Visualiser/sort_visualiser.rb`

Module:
- `ZOrder` with constants: `BACKGROUND`, `MIDDLE`, `TOP`

Classes:
- `Column`
  - Attributes: `height`, `value`
  - Initialize: `Column.new(value)`
- `GameWindow < Gosu::Window`
  - `initialize` sets up columns and fonts
  - `needs_cursor? -> true`
  - `insertion_sort(loop_index)`
  - `bubble_sort(loop_index)`
  - `button_down(id)` toggles sort mode
  - `update`, `draw`

Run example:
```bash
ruby projects/10.3C-Sort_Visualiser/sort_visualiser.rb
```

---

## Ruby: GUI/Game Examples (Gosu)
Representative files include `projects/4.2T-Gosu_Cycle_Loop/gosu_cycle_example.rb`, `projects/5.3P-Button_Test/button_test.rb`, `projects/5.4C-Hover_Button/button_test_hover.rb`, `projects/4.4HD-Maze_Creation/gosu-maze-creation.rb`, `projects/4.3P-Shape_Moving/shape_moving.rb`, `projects/3.3P-Shape_Drawing/*`.

Common patterns:
- A `ZOrder` module for draw layers
- A window class `< Gosu::Window` with `initialize`, `update`, `draw`, optional `button_down(id)` and helpers like `needs_cursor?`

Example (Button hover):
```ruby
# See projects/5.4C-Hover_Button/button_test_hover.rb
# Public API highlights:
# - DemoWindow#initialize, #draw, #needs_cursor?, #mouse_over_button(x,y), #button_down(id)
```

---

## Ruby: Text Music Player
File: `projects/6.3P-Text_Music_Player/text_music_player.rb`

Classes:
- `Track` (name, location)
- `Album` (title, artist, genre, tracks)

Functions:
- `read_track -> Track`
- `read_tracks -> Array<Track>`
- `read_genre -> String`
- `read_album -> Album`
- `print_track(track)`, `print_tracks(tracks)`, `print_album(album)`
- `main`

Run:
```bash
ruby projects/6.3P-Text_Music_Player/text_music_player.rb
```

---

## Ruby: Hospital Charges
Files: `projects/2.3P-Hospital_Charges/hospital_charges.rb`, `projects/2.4C-Hospital_Charges/hospital_charges.rb`

Public functions:
- `read_patient_name() -> String`
- `calculate_accommodation_charges() -> Numeric`
- `calculate_theatre_charges() -> Numeric`
- `calculate_pathology_charges() -> Numeric`
- `print_patient_bill(name, total)`
- `create_patient_bill() -> [name, total]`
- `main()`

Example:
```ruby
name = read_patient_name()
total = calculate_accommodation_charges + calculate_theatre_charges + calculate_pathology_charges
print_patient_bill(name, total)
```

---

## Ruby: Array Search
File: `projects/6.2T-Array_Search/track_search.rb`

Classes: `Album`, `Track`

Functions:
- `read_track(music_file)`, `read_tracks(music_file)`
- `read_album(music_file)`
- `print_tracks(tracks)`, `print_album(album)`, `print_track(track)`
- `search_for_track_name(tracks, search_string) -> Integer|nil`
- `main`

---

## Ruby: Simple Menu and Records
Files: `projects/3.2T-Simple_Menu/*`, `projects/5.1T-Music_Records/*`, `projects/3.1T-Silly_Name_Tester/*`

Public functions vary per task, including:
- Simple menu drivers: `maintain_albums`, `play_existing_album`, `update_album_title`, `update_album_genre`, `enter_album`, `main`
- Record IO: `read_album`, `print_album`, `main`
- Silly name tester: `print_silly_name(name)`, `main`

---

## Ruby: Miscellaneous Utilities
- `projects/4.1T-File_Handling/basic_read_write.rb`: `write_data_to_file`, `read_data_from_file`, `main`
- `projects/2.1T-Debug/debug.rb`: `get_age`, `get_name`, `print_year_born(age)`, `main`
- `projects/10.2P-Recursive_Factorial/recursive_factorial.rb`: `factorial(n)`, `main`
- `projects/9.1T-Fix_it/fix_it.rb`: `write(aFile, number)`, `read(aFile)`, `main`, `is_numeric?(obj)`

Examples:
```ruby
require_relative 'recursive_factorial'
puts factorial(5) #=> 120
```

---

## C: Terminal User Input Library
Files: `projects/11.1T-C_Name_Tester/terminal_user_input.h`, `.c`

Types:
- `typedef struct my_string { char str[256]; } my_string;`

Functions:
- `my_string read_string(const char* prompt);`
- `int read_integer(const char* prompt);`
- `int read_integer_range(const char* prompt, int min, int max);`
- `double read_double(const char* prompt);`

Example:
```c
#include "terminal_user_input.h"
#include <stdio.h>

int main(void) {
  my_string name = read_string("Enter name: ");
  int age = read_integer_range("Enter age: ", 0, 120);
  printf("Hello %s (age %d)\n", name.str, age);
  return 0;
}
```

Build:
```bash
cc name_tester.c terminal_user_input.c -o name_tester
./name_tester
```

---

## C: Samples
- `projects/10.1P-C_Hello_World/hello_world.c`:
  - `print_message(char *message)` prints a string; `main` calls it.

- `projects/11.1T-C_Name_Tester/name_tester.c`:
  - `silly_name(char* name)` prints repeated words; `main` reads a name and prints a message depending on the input.

Run examples:
```bash
cc projects/10.1P-C_Hello_World/hello_world.c -o hello && ./hello
cc projects/11.1T-C_Name_Tester/name_tester.c projects/11.1T-C_Name_Tester/terminal_user_input.c -o name && ./name
```

---

## Notes
- Many Ruby tasks are standalone scripts with a `main` function invoked at the end. You can run them with `ruby path/to/script.rb`.
- Gosu-based projects require the `gosu` gem and graphics support.
