# Automated File Organizer

## Project Overview

The Automated File Organizer is a Python-based project that automatically organizes files into different folders based on their file extensions.

The main objective of this project is to reduce the time and effort required to organize files manually. It helps users maintain a clean and well-organized folder structure.

## Problem Statement

When we download or save files from different sources, they often get stored in a single folder. Managing these files manually can be time-consuming and difficult.

This project solves that problem by automatically identifying file types and moving them into their respective folders.

## Features

- Automatically organizes files based on file extensions.
- Creates folders automatically if they do not exist.
- Supports multiple file categories.
- Moves unknown file types into an Others folder.
- Skips existing directories to avoid organizing folders as files.
- Checks whether the specified folder path exists before starting.

## Technologies Used

- **Python** – Main programming language.
- **OS Module** – Used to interact with the operating system, list files, check directories, and create folders.
- **Shutil Module** – Used to move files from one location to another.

## File Categories

| Folder | Supported Extensions |
|---|---|
| Images | .jpg, .jpeg, .png, .gif |
| Documents | .pdf, .docx, .txt, .xlsx, .pptx |
| Videos | .mp4, .mkv, .mov, .avi |
| Music | .mp3, .wav, .aac |
| Archives | .zip, .rar, .tar, .gz, .7z |
| Programs | .exe, .msi, .bat |
| Others | All remaining file types |

## How It Works

1. The user enters the full path of the folder to organize.
2. The program checks whether the specified folder exists.
3. It creates separate folders for each file category.
4. It reads all files from the selected directory.
5. It identifies each file's extension.
6. It moves the file into the corresponding category folder.
7. Files with unknown extensions are moved into the Others folder.
8. Finally, it displays a success message.

## Project Structure

```text
Automated-File-Organizer/
│
├── file_organizer.py
│
└── README.md
```

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd Automated-File-Organizer
```

### Step 3: Run the Python Program

```bash
python file_organizer.py
```

### Step 4: Enter the Folder Path

When prompted, enter the full path of the folder you want to organize.

Example:

```text
Enter the full path of the folder to organize:
C:\Users\YourName\Downloads
```

The program will automatically create category folders and move the files into them.

## Concepts Learned

- Python functions
- Dictionaries and lists
- For loops and conditional statements
- String and file extension handling
- File and directory management
- Working with Python built-in modules
- Handling file paths
- Automating repetitive tasks

## Future Improvements

- Add a graphical user interface (GUI).
- Allow users to select folders using a file browser.
- Add duplicate file detection.
- Generate an organization report.
- Add error handling for file permission and file movement issues.
- Support additional file formats.

