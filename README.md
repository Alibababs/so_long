# so_long

![Grade: 115 out of 100](https://github.com/user-attachments/assets/897b2bf7-91bc-4f15-90dd-1ba76e949e4b)

*The Witchcat 3: Wild Hunt*, a small 2D game written in C with MiniLibX. You play a cat witch who must collect every poison, then reach the cauldron without meeting the witch hunters.

## Build and run

The game runs on Linux with X11. The Makefile downloads and builds MiniLibX by itself.

```bash
# Debian or Ubuntu
sudo apt install build-essential git libx11-dev libxext-dev libbsd-dev

git clone https://github.com/Alibababs/so_long.git
cd so_long
make
./so_long maps/valid/ok5.ber
```

Start the game from the project folder, because it loads the images from `textures/`.

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` or arrow keys | Move |
| `Esc` or the window's close button | Quit |

The number of moves appears in the window and in the terminal.

## Maps

A map is a text file that ends in `.ber`:

```text
1111111111111
10010000000C1
1000011111001
1P0011E000001
1111111111111
```

| Character | Meaning |
| --- | --- |
| `1` | Wall |
| `0` | Floor |
| `P` | Player, exactly one |
| `C` | Poison, at least one |
| `E` | Cauldron (exit), exactly one |
| `R` | Witch hunter: touching one ends the game |

The program refuses a map that is not rectangular, is not closed by walls, has an unknown character, or has a poison or an exit that cannot be reached. The path check explores the map recursively from each target to the player. `maps/invalid/` contains an example of each error.

## Project structure

| File | Content |
| --- | --- |
| `srcs/check_map.c`, `srcs/check_path.c` | Map validation |
| `srcs/map.c`, `srcs/init.c` | Loading and drawing |
| `srcs/move.c` | Movement, collection and end of the game |
| `srcs/exit_free.c` | Memory cleanup |
