# Comprehensive API Documentation

This document provides comprehensive documentation for all public APIs, functions, classes, and components in the programming course repository.

## Table of Contents

1. [Ruby Input Functions Library](#ruby-input-functions-library)
2. [Music Management System](#music-management-system)
3. [Gosu GUI Components](#gosu-gui-components)
4. [Sorting Algorithms](#sorting-algorithms)
5. [C Terminal User Input Library](#c-terminal-user-input-library)
6. [Utility Functions](#utility-functions)

---

## Ruby Input Functions Library

### Overview
A reusable library of input validation functions for terminal-based Ruby applications. These functions handle user input with proper type conversion and validation.

**Location**: `projects/*/input_functions.rb` (used across multiple projects)

### Functions

#### `read_string(prompt)`
Displays a prompt and reads a string from the user.

**Parameters:**
- `prompt` (String): The message to display to the user

**Returns:**
- String: The user's input with trailing newline removed

**Example:**
```ruby
require './input_functions'

name = read_string("Enter your name: ")
puts "Hello, #{name}!"
```

**Output:**
```
Enter your name: John
Hello, John!
```

---

#### `read_float(prompt)`
Displays a prompt and reads a floating-point number from the user.

**Parameters:**
- `prompt` (String): The message to display to the user

**Returns:**
- Float: The user's input converted to a floating-point number

**Example:**
```ruby
price = read_float("Enter the price: ")
tax = price * 0.1
puts "Price with tax: $#{(price + tax).round(2)}"
```

**Output:**
```
Enter the price: 99.99
Price with tax: $109.99
```

---

#### `read_integer(prompt)`
Displays a prompt and reads an integer from the user.

**Parameters:**
- `prompt` (String): The message to display to the user

**Returns:**
- Integer: The user's input converted to an integer

**Example:**
```ruby
age = read_integer("Enter your age: ")
puts "You will be #{age + 1} next year."
```

**Output:**
```
Enter your age: 25
You will be 26 next year.
```

---

#### `read_integer_in_range(prompt, min, max)`
Reads an integer from the user within a specified range. Repeats the prompt until a valid value is entered.

**Parameters:**
- `prompt` (String): The message to display to the user
- `min` (Integer): Minimum acceptable value (inclusive)
- `max` (Integer): Maximum acceptable value (inclusive)

**Returns:**
- Integer: A valid integer within the specified range

**Example:**
```ruby
rating = read_integer_in_range("Rate this movie (1-5): ", 1, 5)
puts "You rated this movie #{rating} stars."
```

**Output:**
```
Rate this movie (1-5): 7
Please enter a value between 1 and 5: 
Rate this movie (1-5): 4
You rated this movie 4 stars.
```

---

#### `read_boolean(prompt)`
Reads a boolean value from the user. Accepts various forms of "yes" as true.

**Parameters:**
- `prompt` (String): The message to display to the user

**Returns:**
- Boolean: `true` if user enters 'y', 'yes', 'Yes', or 'YES'; `false` otherwise

**Example:**
```ruby
continue = read_boolean("Do you want to continue? (yes/no): ")
if continue
  puts "Continuing..."
else
  puts "Exiting..."
end
```

**Output:**
```
Do you want to continue? (yes/no): yes
Continuing...
```

---

## Music Management System

### Overview
A comprehensive system for managing music albums and tracks with file I/O capabilities.

**Location**: `projects/5.1T-Music_Records/`, `projects/6.1T-Album_File_Handling/`, `projects/7.2C-GUI_Music_Player/`

### Classes

#### `Track`
Represents a music track with metadata.

**Attributes:**
- `name` (String): The name of the track
- `location` (String): File path to the audio file
- `tra_key` (Integer, optional): Unique identifier for the track

**Constructor:**
```ruby
Track.new(name, location)
# or
Track.new(tra_key, name, location)
```

**Example:**
```ruby
track = Track.new("Bohemian Rhapsody", "music/queen/bohemian.mp3")
puts track.name      # => "Bohemian Rhapsody"
puts track.location  # => "music/queen/bohemian.mp3"
```

---

#### `Album`
Represents a music album with associated tracks.

**Attributes:**
- `title` (String): Album title
- `artist` (String): Artist name
- `genre` (Integer): Genre ID (see Genre module)
- `tracks` (Array<Track>): Array of Track objects
- `artwork` (String, optional): Path to album artwork image
- `pri_key` (Integer, optional): Primary key for database operations

**Constructor:**
```ruby
Album.new(title, artist, genre, tracks)
# or (with all attributes)
Album.new(pri_key, title, artist, artwork, genre, tracks)
```

**Example:**
```ruby
tracks = [
  Track.new("Song 1", "path/to/song1.mp3"),
  Track.new("Song 2", "path/to/song2.mp3")
]

album = Album.new("Greatest Hits", "The Beatles", Genre::ROCK, tracks)
puts album.title   # => "Greatest Hits"
puts album.artist  # => "The Beatles"
puts "This album has #{album.tracks.length} tracks"
```

---

#### `Genre` Module
Defines music genre constants.

**Constants:**
- `Genre::POP` = 1
- `Genre::CLASSIC` = 2
- `Genre::JAZZ` = 3
- `Genre::ROCK` = 4

**Global Variable:**
```ruby
$genre_names = ['Null', 'Pop', 'Classic', 'Jazz', 'Rock']
```

**Example:**
```ruby
album.genre = Genre::JAZZ
puts "Genre: #{$genre_names[album.genre]}"  # => "Genre: Jazz"
```

---

### Functions

#### `read_track(music_file)`
Reads a single track from a file.

**Parameters:**
- `music_file` (File): An open file object positioned at track data

**File Format:**
```
track_name
track_location
```

**Returns:**
- Track: A Track object with data from the file

**Example:**
```ruby
file = File.new("music.txt", "r")
track = read_track(file)
file.close
```

---

#### `read_tracks(music_file)`
Reads multiple tracks from a file.

**Parameters:**
- `music_file` (File): An open file object positioned at track count

**File Format:**
```
number_of_tracks
track_1_name
track_1_location
track_2_name
track_2_location
...
```

**Returns:**
- Array<Track>: An array of Track objects

**Example:**
```ruby
file = File.new("music.txt", "r")
tracks = read_tracks(file)
file.close

puts "Loaded #{tracks.length} tracks"
tracks.each { |track| puts "- #{track.name}" }
```

---

#### `read_album(music_file)`
Reads a complete album with tracks from a file.

**Parameters:**
- `music_file` (File): An open file object positioned at album data

**File Format:**
```
artist_name
album_title
genre_id
number_of_tracks
track_1_name
track_1_location
...
```

**Returns:**
- Album: An Album object with all tracks

**Example:**
```ruby
music_file = File.new("album.txt", "r")
album = read_album(music_file)
music_file.close

print_album(album)
```

---

#### `print_track(track)`
Prints track information to the terminal.

**Parameters:**
- `track` (Track): The track to display

**Example:**
```ruby
track = Track.new("Imagine", "music/lennon/imagine.mp3")
print_track(track)
```

**Output:**
```
Track title is: Imagine
Track file location is: music/lennon/imagine.mp3
```

---

#### `print_tracks(tracks)`
Prints multiple tracks to the terminal.

**Parameters:**
- `tracks` (Array<Track>): Array of tracks to display

**Example:**
```ruby
tracks = [
  Track.new("Yesterday", "music/beatles/yesterday.mp3"),
  Track.new("Hey Jude", "music/beatles/hey_jude.mp3")
]
print_tracks(tracks)
```

---

#### `print_album(album)`
Prints complete album information including all tracks.

**Parameters:**
- `album` (Album): The album to display

**Example:**
```ruby
album = Album.new("Abbey Road", "The Beatles", Genre::ROCK, tracks)
print_album(album)
```

**Output:**
```
Title is Abbey Road
Artist is The Beatles
Genre is Rock
Track title is: Come Together
Track file location is: music/beatles/come_together.mp3
...
```

---

## Gosu GUI Components

### Overview
Reusable GUI components built with the Gosu game library for creating interactive graphical applications.

**Dependencies:** `gem install gosu`

### ZOrder Module
Defines rendering layer constants for z-ordering of graphics.

**Constants:**
```ruby
module ZOrder
  BACKGROUND, MIDDLE, TOP = *0..2
end
```

**Usage:**
- `ZOrder::BACKGROUND` (0): Background layer
- `ZOrder::MIDDLE` (1): Middle layer for UI elements
- `ZOrder::TOP` (2): Top layer for text and overlays

**Example:**
```ruby
Gosu.draw_rect(0, 0, 800, 600, Gosu::Color::WHITE, ZOrder::BACKGROUND)
@font.draw("Score: 100", 10, 10, ZOrder::TOP)
```

---

### Button Component

#### `mouse_over_button(mouse_x, mouse_y)`
Checks if the mouse cursor is over a button area.

**Parameters:**
- `mouse_x` (Integer): X coordinate of mouse
- `mouse_y` (Integer): Y coordinate of mouse

**Returns:**
- Boolean: `true` if mouse is over button, `false` otherwise

**Example Implementation:**
```ruby
def mouse_over_button(mouse_x, mouse_y)
  button_x = 270
  button_y = 150
  button_width = 100
  button_height = 50
  
  if (mouse_x > button_x && mouse_x < button_x + button_width) &&
     (mouse_y > button_y && mouse_y < button_y + button_height)
    true
  else
    false
  end
end
```

**Usage:**
```ruby
def button_down(id)
  case id
  when Gosu::MsLeft
    if mouse_over_button(mouse_x, mouse_y)
      puts "Button clicked!"
      perform_action()
    end
  end
end
```

---

### Window Base Class

#### `Gosu::Window` Subclass
Create custom windows by inheriting from `Gosu::Window`.

**Required Methods:**
- `initialize`: Set up window and resources
- `draw`: Render graphics (called ~60 times per second)
- `update`: Update game state (called ~60 times per second)
- `button_down(id)`: Handle button/mouse clicks

**Optional Methods:**
- `needs_cursor?`: Return `true` to show mouse cursor

**Example:**
```ruby
class MyWindow < Gosu::Window
  def initialize
    super(800, 600, false)  # width, height, fullscreen
    self.caption = "My Application"
    @font = Gosu::Font.new(20)
  end
  
  def draw
    @font.draw("Hello, World!", 10, 10, ZOrder::TOP, 1.0, 1.0, Gosu::Color::BLACK)
  end
  
  def needs_cursor?
    true
  end
  
  def button_down(id)
    case id
    when Gosu::KbEscape
      close
    end
  end
end

window = MyWindow.new
window.show
```

---

### Drawing Functions

#### `Gosu.draw_rect(x, y, width, height, color, z, mode)`
Draws a filled rectangle.

**Parameters:**
- `x` (Integer): X coordinate of top-left corner
- `y` (Integer): Y coordinate of top-left corner
- `width` (Integer): Rectangle width
- `height` (Integer): Rectangle height
- `color` (Gosu::Color): Fill color
- `z` (Integer): Z-order layer
- `mode` (Symbol): Drawing mode (`:default` or `:additive`)

**Example:**
```ruby
# Draw a green button
Gosu.draw_rect(270, 150, 100, 50, Gosu::Color::GREEN, ZOrder::MIDDLE, mode=:default)

# Draw a red border around it
Gosu.draw_rect(269, 149, 102, 52, Gosu::Color::RED, ZOrder::BACKGROUND, mode=:default)
```

---

#### `Gosu::Font#draw(text, x, y, z, scale_x, scale_y, color)`
Draws text on screen.

**Parameters:**
- `text` (String): Text to display
- `x` (Integer): X coordinate
- `y` (Integer): Y coordinate
- `z` (Integer): Z-order layer
- `scale_x` (Float): Horizontal scale (1.0 = normal)
- `scale_y` (Float): Vertical scale (1.0 = normal)
- `color` (Gosu::Color): Text color

**Example:**
```ruby
@font = Gosu::Font.new(20)
@font.draw("Click me", 285, 165, ZOrder::TOP, 1.0, 1.0, Gosu::Color::BLACK)
```

---

#### `Gosu::Image` Class
Loads and displays images.

**Constructor:**
```ruby
image = Gosu::Image.new("path/to/image.png")
```

**Method: `draw(x, y, z)`**
```ruby
@artwork = Gosu::Image.new("album_cover.jpg")
@artwork.draw(50, 50, ZOrder::MIDDLE)
```

**Example:**
```ruby
class MyWindow < Gosu::Window
  def initialize
    super(800, 600, false)
    @logo = Gosu::Image.new("logo.png")
  end
  
  def draw
    @logo.draw(100, 100, ZOrder::MIDDLE)
  end
end
```

---

#### `Gosu::Song` Class
Plays music files.

**Constructor:**
```ruby
song = Gosu::Song.new("path/to/music.mp3")
```

**Methods:**
- `play(looping = false)`: Play the song
- `pause()`: Pause playback
- `stop()`: Stop playback
- `playing?`: Returns `true` if currently playing

**Example:**
```ruby
class MusicPlayer < Gosu::Window
  def initialize
    super(800, 600, false)
    @song = Gosu::Song.new("music/song.mp3")
  end
  
  def button_down(id)
    case id
    when Gosu::KbSpace
      if @song.playing?
        @song.pause
      else
        @song.play(false)  # false = don't loop
      end
    when Gosu::KbS
      @song.stop
    end
  end
end
```

---

### Mouse and Keyboard Input

#### Mouse Button Constants
- `Gosu::MsLeft`: Left mouse button
- `Gosu::MsRight`: Right mouse button
- `Gosu::MsMiddle`: Middle mouse button

#### Keyboard Constants
- `Gosu::KbEscape`: Escape key
- `Gosu::KbSpace`: Space bar
- `Gosu::KbReturn`: Enter/Return key
- `Gosu::KbLeft`, `KbRight`, `KbUp`, `KbDown`: Arrow keys

#### Mouse Position
Access mouse coordinates with:
```ruby
mouse_x  # Current X position
mouse_y  # Current Y position
```

**Example:**
```ruby
def button_down(id)
  case id
  when Gosu::MsLeft
    puts "Left click at (#{mouse_x}, #{mouse_y})"
  when Gosu::KbEscape
    puts "Escape pressed"
    close
  end
end
```

---

### Complete Button Example with Hover Effect

```ruby
require 'gosu'

module ZOrder
  BACKGROUND, MIDDLE, TOP = *0..2
end

class ButtonDemo < Gosu::Window
  def initialize
    super(640, 400, false)
    self.caption = "Button Demo"
    @font = Gosu::Font.new(20)
    @background = Gosu::Color::WHITE
  end
  
  def draw
    # Background
    Gosu.draw_rect(0, 0, 640, 400, @background, ZOrder::BACKGROUND)
    
    # Button with hover effect
    if mouse_over_button(mouse_x, mouse_y)
      # Draw hover border
      Gosu.draw_rect(269, 149, 102, 52, Gosu::Color::RED, ZOrder::MIDDLE)
    end
    
    # Button
    Gosu.draw_rect(270, 150, 100, 50, Gosu::Color::GREEN, ZOrder::TOP)
    @font.draw("Click me", 285, 165, ZOrder::TOP, 1.0, 1.0, Gosu::Color::BLACK)
  end
  
  def needs_cursor?
    true
  end
  
  def mouse_over_button(x, y)
    (x > 270 && x < 370) && (y > 150 && y < 200)
  end
  
  def button_down(id)
    case id
    when Gosu::MsLeft
      if mouse_over_button(mouse_x, mouse_y)
        @background = Gosu::Color::YELLOW
      else
        @background = Gosu::Color::WHITE
      end
    end
  end
end

ButtonDemo.new.show
```

---

## Sorting Algorithms

### Overview
Implementations of common sorting algorithms with performance metrics.

**Location**: `projects/10.3C-Sort_Visualiser/`

### Bubble Sort

#### Algorithm Description
Bubble sort repeatedly steps through the list, compares adjacent elements, and swaps them if they are in the wrong order. The pass through the list is repeated until no swaps are needed.

**Time Complexity:** O(n²)  
**Space Complexity:** O(1)  
**Stable:** Yes

#### Implementation
```ruby
def bubble_sort(arr)
  n = arr.length
  num_comparisons = 0
  
  for i in (0..n - 2)
    for j in ((i + 1)..n - 1)
      num_comparisons += 1
      if arr[i] > arr[j]
        # Swap elements
        temp = arr[j]
        arr[j] = arr[i]
        arr[i] = temp
      end
    end
  end
  
  return arr, num_comparisons
end
```

**Example:**
```ruby
arr = [64, 34, 25, 12, 22, 11, 90]
sorted_arr, comparisons = bubble_sort(arr)
puts "Sorted array: #{sorted_arr.inspect}"
puts "Number of comparisons: #{comparisons}"
```

**Output:**
```
Sorted array: [11, 12, 22, 25, 34, 64, 90]
Number of comparisons: 21
```

---

### Selection Sort

#### Algorithm Description
Selection sort divides the list into sorted and unsorted regions. It repeatedly finds the minimum element from the unsorted region and moves it to the end of the sorted region.

**Time Complexity:** O(n²)  
**Space Complexity:** O(1)  
**Stable:** No

#### Implementation
```ruby
def selection_sort(arr)
  n = arr.length
  num_comparisons = 0
  
  for i in (0..n - 2)
    min_pos = i
    
    # Find the minimum element in unsorted portion
    for j in (i + 1)..(n - 1)
      num_comparisons += 1
      if arr[j] < arr[min_pos]
        min_pos = j
      end
    end
    
    # Swap minimum element with first element of unsorted portion
    temp = arr[i]
    arr[i] = arr[min_pos]
    arr[min_pos] = temp
  end
  
  return arr, num_comparisons
end
```

**Example:**
```ruby
arr = [64, 34, 25, 12, 22, 11, 90]
sorted_arr, comparisons = selection_sort(arr)
puts "Sorted array: #{sorted_arr.inspect}"
puts "Number of comparisons: #{comparisons}"
```

**Output:**
```
Sorted array: [11, 12, 22, 25, 34, 64, 90]
Number of comparisons: 21
```

---

### Insertion Sort

#### Algorithm Description
Insertion sort builds the final sorted array one item at a time. It takes each element and inserts it into its correct position in the already sorted portion of the array.

**Time Complexity:** O(n²) worst case, O(n) best case  
**Space Complexity:** O(1)  
**Stable:** Yes

#### Implementation
```ruby
def insertion_sort(arr)
  n = arr.length
  num_comparisons = 0
  
  for i in (0..n - 1)
    j = i
    done = false
    
    while (j > 0) && (!done)
      num_comparisons += 1
      
      # If current element is smaller than previous, swap
      if arr[j] < arr[j - 1]
        temp = arr[j - 1]
        arr[j - 1] = arr[j]
        arr[j] = temp
      else
        done = true
      end
      
      j -= 1
    end
  end
  
  return arr, num_comparisons
end
```

**Example:**
```ruby
arr = [64, 34, 25, 12, 22, 11, 90]
sorted_arr, comparisons = insertion_sort(arr)
puts "Sorted array: #{sorted_arr.inspect}"
puts "Number of comparisons: #{comparisons}"
```

**Output:**
```
Sorted array: [11, 12, 22, 25, 34, 64, 90]
Number of comparisons: 21
```

---

### Sort Visualizer

#### Overview
Visual representation of sorting algorithms using Gosu graphics.

**Features:**
- Real-time visualization of sorting process
- Multiple algorithm support (insertion sort, bubble sort)
- Adjustable array size and value ranges

#### Constants
```ruby
SCREEN_WIDTH = 600    # Window width
SCREEN_HEIGHT = 200   # Window height
MAX_VALUE = 100       # Maximum value for array elements
COUNT = 30            # Number of elements to sort
COL_WIDTH = 20        # Width of each column/bar
```

#### Column Class
Represents a single element in the array as a visual column.

```ruby
class Column
  attr_accessor :height, :value
  
  def initialize(value)
    @value = value
    @height = (SCREEN_HEIGHT / MAX_VALUE) * value
  end
end
```

**Example:**
```ruby
col = Column.new(75)
puts "Value: #{col.value}"    # => 75
puts "Height: #{col.height}"  # => 150 (if SCREEN_HEIGHT = 200, MAX_VALUE = 100)
```

#### Usage
```ruby
require 'gosu'
require './sort_visualiser'

# Run the visualizer
window = GameWindow.new
window.show

# Controls:
# - Left Click: Start insertion sort
# - Right Click: Start bubble sort
```

---

## C Terminal User Input Library

### Overview
A C library providing robust terminal input functions with validation.

**Location**: `projects/11.1T-C_Name_Tester/`  
**Files**: `terminal_user_input.h`, `terminal_user_input.c`

### Compilation
```bash
gcc -o myprogram myprogram.c terminal_user_input.c
```

### Data Types

#### `my_string`
A struct wrapper for C strings, making them returnable from functions.

**Definition:**
```c
typedef struct my_string {
    char str[256];  // 255 characters + null terminator
} my_string;
```

**Usage:**
```c
my_string name;
strcpy(name.str, "John Doe");
printf("Name: %s\n", name.str);
```

---

### Functions

#### `my_string read_string(const char* prompt)`
Reads a string of up to 255 characters from the user.

**Parameters:**
- `prompt` (const char*): The message to display

**Returns:**
- `my_string`: A struct containing the user's input

**Example:**
```c
#include <stdio.h>
#include "terminal_user_input.h"

int main() {
    my_string name = read_string("Enter your name: ");
    printf("Hello, %s!\n", name.str);
    return 0;
}
```

**Output:**
```
Enter your name: Alice
Hello, Alice!
```

---

#### `int read_integer(const char* prompt)`
Reads an integer from the user with validation.

**Parameters:**
- `prompt` (const char*): The message to display

**Returns:**
- `int`: The validated integer

**Validation:**
- Rejects non-numeric input
- Rejects numbers with trailing characters
- Continues prompting until valid input is received

**Example:**
```c
#include <stdio.h>
#include "terminal_user_input.h"

int main() {
    int age = read_integer("Enter your age: ");
    printf("You are %d years old.\n", age);
    printf("Next year you will be %d.\n", age + 1);
    return 0;
}
```

**Output:**
```
Enter your age: abc
Please enter a whole number.
Enter your age: 25.5
Please enter a whole number.
Enter your age: 25
You are 25 years old.
Next year you will be 26.
```

---

#### `int read_integer_range(const char* prompt, int min, int max)`
Reads an integer within a specified range.

**Parameters:**
- `prompt` (const char*): The message to display
- `min` (int): Minimum acceptable value (inclusive)
- `max` (int): Maximum acceptable value (inclusive)

**Returns:**
- `int`: A valid integer within the range [min, max]

**Example:**
```c
#include <stdio.h>
#include "terminal_user_input.h"

int main() {
    int rating = read_integer_range("Rate this product (1-5): ", 1, 5);
    printf("You gave a rating of %d stars.\n", rating);
    return 0;
}
```

**Output:**
```
Rate this product (1-5): 10
Please enter a number between 1 and 5
Rate this product (1-5): 0
Please enter a number between 1 and 5
Rate this product (1-5): 4
You gave a rating of 4 stars.
```

---

#### `double read_double(const char* prompt)`
Reads a double-precision floating-point number from the user.

**Parameters:**
- `prompt` (const char*): The message to display

**Returns:**
- `double`: The validated floating-point number

**Example:**
```c
#include <stdio.h>
#include "terminal_user_input.h"

int main() {
    double price = read_double("Enter the price: ");
    double tax = price * 0.10;
    printf("Price: $%.2f\n", price);
    printf("Tax: $%.2f\n", tax);
    printf("Total: $%.2f\n", price + tax);
    return 0;
}
```

**Output:**
```
Enter the price: 99.99
Price: $99.99
Tax: $10.00
Total: $109.99
```

---

### Complete C Program Example

```c
#include <stdio.h>
#include <string.h>
#include "terminal_user_input.h"

int main() {
    printf("=== User Registration ===\n\n");
    
    // Read string
    my_string name = read_string("Enter your full name: ");
    
    // Read integer with range
    int age = read_integer_range("Enter your age (13-120): ", 13, 120);
    
    // Read double
    double height = read_double("Enter your height in meters: ");
    
    // Display summary
    printf("\n=== Registration Summary ===\n");
    printf("Name: %s\n", name.str);
    printf("Age: %d\n", age);
    printf("Height: %.2f meters\n", height);
    
    return 0;
}
```

**Compilation and Execution:**
```bash
gcc -o register register.c terminal_user_input.c
./register
```

---

## Utility Functions

### Recursive Factorial

#### Overview
Calculates the factorial of a number using recursion.

**Location**: `projects/10.2P-Recursive_Factorial/recursive_factorial.rb`

#### `factorial(n)`
Calculates n! (n factorial) using recursion.

**Parameters:**
- `n` (Integer): A non-negative integer

**Returns:**
- Integer: The factorial of n (n!)

**Algorithm:**
```
factorial(0) = 1
factorial(n) = n × factorial(n-1) for n > 0
```

**Implementation:**
```ruby
def factorial(n)
  if n == 0
    1
  else
    n * factorial(n - 1)
  end
end
```

**Example:**
```ruby
puts factorial(0)  # => 1
puts factorial(1)  # => 1
puts factorial(5)  # => 120
puts factorial(10) # => 3628800
```

**Mathematical Examples:**
```
factorial(5) = 5 × 4 × 3 × 2 × 1 = 120
factorial(7) = 7 × 6 × 5 × 4 × 3 × 2 × 1 = 5040
```

**Command Line Usage:**
```bash
ruby recursive_factorial.rb 5
# Output: 120

ruby recursive_factorial.rb 10
# Output: 3628800
```

---

### File I/O Patterns

#### Reading from a File
```ruby
# Open file for reading
file = File.new("data.txt", "r")

# Read data
data = file.gets.chomp

# Close file
file.close
```

#### Writing to a File
```ruby
# Open file for writing
file = File.new("output.txt", "w")

# Write data
file.puts("Hello, World!")
file.puts(42)

# Close file
file.close
```

#### Complete File I/O Example
```ruby
def save_user_data(filename, name, age, email)
  file = File.new(filename, "w")
  file.puts(name)
  file.puts(age)
  file.puts(email)
  file.close
  puts "Data saved to #{filename}"
end

def load_user_data(filename)
  file = File.new(filename, "r")
  name = file.gets.chomp
  age = file.gets.to_i
  email = file.gets.chomp
  file.close
  
  return name, age, email
end

# Usage
save_user_data("user.txt", "Alice", 25, "alice@example.com")
name, age, email = load_user_data("user.txt")
puts "Loaded: #{name}, #{age}, #{email}"
```

---

## Complete Application Examples

### Example 1: Simple Music Library

```ruby
require './input_functions'

# Genre definitions
module Genre
  POP, CLASSIC, JAZZ, ROCK = *1..4
end

$genre_names = ['Null', 'Pop', 'Classic', 'Jazz', 'Rock']

# Classes
class Track
  attr_accessor :name, :location
  
  def initialize(name, location)
    @name = name
    @location = location
  end
end

class Album
  attr_accessor :title, :artist, :genre, :tracks
  
  def initialize(title, artist, genre, tracks)
    @title = title
    @artist = artist
    @genre = genre
    @tracks = tracks
  end
end

# Functions
def create_track
  name = read_string("Enter track name: ")
  location = read_string("Enter file location: ")
  Track.new(name, location)
end

def create_album
  title = read_string("Enter album title: ")
  artist = read_string("Enter artist name: ")
  genre = read_integer_in_range("Enter genre (1=Pop, 2=Classic, 3=Jazz, 4=Rock): ", 1, 4)
  
  num_tracks = read_integer_in_range("How many tracks? ", 1, 20)
  tracks = []
  
  num_tracks.times do |i|
    puts "\nTrack #{i + 1}:"
    tracks << create_track
  end
  
  Album.new(title, artist, genre, tracks)
end

def display_album(album)
  puts "\n=== Album Details ==="
  puts "Title: #{album.title}"
  puts "Artist: #{album.artist}"
  puts "Genre: #{$genre_names[album.genre]}"
  puts "\nTracks:"
  album.tracks.each_with_index do |track, i|
    puts "  #{i + 1}. #{track.name} (#{track.location})"
  end
end

# Main program
def main
  puts "=== Music Library ==="
  album = create_album
  display_album(album)
end

main
```

---

### Example 2: Interactive Sorting Demonstration

```ruby
require './input_functions'

def bubble_sort(arr)
  n = arr.length
  comparisons = 0
  swaps = 0
  
  for i in (0..n - 2)
    for j in ((i + 1)..n - 1)
      comparisons += 1
      if arr[i] > arr[j]
        arr[i], arr[j] = arr[j], arr[i]
        swaps += 1
      end
    end
  end
  
  return arr, comparisons, swaps
end

def main
  puts "=== Sorting Demonstration ==="
  
  size = read_integer_in_range("How many numbers to sort? (5-20): ", 5, 20)
  
  # Generate random array
  arr = Array.new(size) { rand(1..100) }
  
  puts "\nOriginal array:"
  puts arr.join(", ")
  
  # Sort
  sorted_arr, comparisons, swaps = bubble_sort(arr.dup)
  
  puts "\nSorted array:"
  puts sorted_arr.join(", ")
  puts "\nStatistics:"
  puts "  Comparisons: #{comparisons}"
  puts "  Swaps: #{swaps}"
end

main
```

---

### Example 3: C User Information System

```c
#include <stdio.h>
#include <string.h>
#include "terminal_user_input.h"

typedef struct {
    char name[256];
    int age;
    double salary;
    int years_experience;
} Employee;

void read_employee(Employee* emp) {
    my_string input;
    
    printf("=== Employee Registration ===\n");
    
    input = read_string("Enter employee name: ");
    strcpy(emp->name, input.str);
    
    emp->age = read_integer_range("Enter age (18-70): ", 18, 70);
    emp->salary = read_double("Enter annual salary: ");
    emp->years_experience = read_integer_range("Years of experience (0-50): ", 0, 50);
}

void display_employee(Employee* emp) {
    printf("\n=== Employee Information ===\n");
    printf("Name: %s\n", emp->name);
    printf("Age: %d\n", emp->age);
    printf("Salary: $%.2f\n", emp->salary);
    printf("Experience: %d years\n", emp->years_experience);
}

int main() {
    Employee emp;
    
    read_employee(&emp);
    display_employee(&emp);
    
    return 0;
}
```

---

## Best Practices

### Ruby Best Practices

1. **Always validate user input** using the input_functions library
2. **Close files** after opening them
3. **Use meaningful variable names**
4. **Follow Ruby naming conventions**: snake_case for methods and variables
5. **Use attr_accessor** for class attributes that need getters and setters

### Gosu Best Practices

1. **Use ZOrder constants** for consistent layering
2. **Load resources in initialize**, not in draw or update
3. **Keep draw method fast** - only drawing code, no logic
4. **Put game logic in update method**
5. **Check mouse position** efficiently using helper methods

### C Best Practices

1. **Always include the header file** for custom libraries
2. **Use const char*** for string parameters that won't be modified
3. **Initialize variables** before use
4. **Check return values** from functions
5. **Free dynamically allocated memory** (if applicable)

---

## Common Patterns

### Menu System
```ruby
def display_menu
  puts "\n=== Main Menu ==="
  puts "1. Option 1"
  puts "2. Option 2"
  puts "3. Exit"
end

def main
  choice = 0
  
  while choice != 3
    display_menu
    choice = read_integer_in_range("Enter choice: ", 1, 3)
    
    case choice
    when 1
      puts "You selected option 1"
    when 2
      puts "You selected option 2"
    when 3
      puts "Goodbye!"
    end
  end
end

main
```

### Array Processing
```ruby
# Create array
arr = Array.new(10) { rand(1..100) }

# Process each element
arr.each do |element|
  puts element
end

# Process with index
arr.each_with_index do |element, index|
  puts "arr[#{index}] = #{element}"
end

# Transform array
doubled = arr.map { |x| x * 2 }

# Filter array
evens = arr.select { |x| x.even? }
```

---

## Troubleshooting

### Common Errors

#### "Cannot find file" Error
```ruby
# Wrong:
file = File.new("data.txt", "r")

# Right: Use correct path
file = File.new("./data.txt", "r")
# or
file = File.new("/full/path/to/data.txt", "r")
```

#### Gosu "Image not found" Error
```ruby
# Ensure file exists and path is correct
if File.exist?("image.png")
  @image = Gosu::Image.new("image.png")
else
  puts "Error: image.png not found!"
end
```

#### C Compilation Errors
```bash
# Don't forget to compile all source files
gcc -o program main.c terminal_user_input.c

# Not just:
gcc -o program main.c  # This will give linker errors!
```

---

## Additional Resources

### Dependencies Installation

#### Ruby and Gosu
```bash
# Install Ruby (if not installed)
sudo apt-get install ruby-full

# Install Gosu gem
gem install gosu
```

#### C Compiler
```bash
# Install GCC on Ubuntu/Debian
sudo apt-get install build-essential

# Install GCC on macOS
xcode-select --install
```

### Documentation Links

- **Ruby Documentation**: https://ruby-doc.org/
- **Gosu Documentation**: https://www.libgosu.org/
- **C Reference**: https://en.cppreference.com/

---

## Version History

- **Version 1.0** (2025-10-26): Initial comprehensive documentation
  - Ruby Input Functions Library
  - Music Management System
  - Gosu GUI Components
  - Sorting Algorithms
  - C Terminal User Input Library
  - Complete examples and best practices

---

## License

This documentation is part of an educational programming course repository.

---

## Contributing

For questions or suggestions about this documentation, please refer to the course materials or contact your instructor.
