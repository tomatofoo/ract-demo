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
2. Enter the directory with `cd`
3. Build the necessary Cython modules by running `build.sh`
4. Install the necessary required packages from `requirements.txt`
5. Run `main.py` with Python

```bash
git clone --recurse-submodules https://github.com/tomatofoo/ract-demo
cd ract-demo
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

