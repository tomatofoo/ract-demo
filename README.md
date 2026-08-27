# ract-demo
![Image](/images/image.png)

This is a demo of ract. There is currently no audio.

## Features Demonstrated
- Raycasting
- Vertical axis
- Semitiles
- Floor rendering
- Pathfinding
- Animations
- Weapons / shooting
- Smooth movement

## Usage
To run this demo, do the following:
1. Clone this repository with the `--recurse-submodules` command-line flag
2. Build the necessary Cython modules by running `build.sh`
3. Install the necessary required packages from `requirements.txt`
4. Run `main.py` with Python

```bash
./build.sh
pip3 install -r requirements.txt
python3 main.py

```

### Keybinds
- `<wasd>`: move laterally
- `<space>`: jump
- `jump+<lshift>`: dash
- `<arrows>`: turn
- `<left click>`: shoot

## Credits
rabbidinvad for the dash mechanic

Textures by [id Software](https://www.idsoftware.com/)

