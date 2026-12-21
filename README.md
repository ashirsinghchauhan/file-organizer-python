# File Organizer / Bulk Rename (Python)

A simple Python script that uses the built-in `os` module to find all files with a specific extension (default: `.jpg`), rename them sequentially (`photo-1.jpg`, `photo-2.jpg`, etc.), and move them into an `images` folder.

## Features
- Filters files by extension (`.jpg` by default)
- Automatically creates an `images` folder if it doesn't exist
- Bulk-renames and moves matched files in order

## How to Run

No extra libraries are required—it only uses Python's built-in `os` module.

1. Place `main.py` inside the folder containing the `.jpg` files you want to organize.
2. Run the script:
   ```bash
   python main.py
   ```
3. All `.jpg` files will be renamed to `photo-1.jpg`, `photo-2.jpg`, etc., and moved into the `images/` folder.

## Author
Ashir Singh Chauhan
