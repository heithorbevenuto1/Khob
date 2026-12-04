# KHOB

## About
Desktop tool for simplifying Karnaugh maps and converting between numeric bases.

Its name comes from **K**arnaugh - **H**exadecimal - **O**ctal - **B**inary

## Organization

### View
Contains the files that configure the graphical interfaces.

### Controller

Has a single main file that controls the program's initialization, being responsible for generating the executable and the general execution of the program in a code editor.

### Model

Folder where the backend files are located, configuring the functions that are executed in the frontend.

### img-and-visuals

Stores sprites and markdown files—files not related to programming code, but rather to visual aesthetics and long texts.

## About the project
  - The application aims to assist in the development of digital circuits, preventing errors

## Features
  - Identifies the desired Karnaugh map and organizes it correctly according to the output
  - Sorts the truth table according to the output
  - Provides a calculator for base conversion

## Technical characteristics

|Category|Technology|
|-|-|
|Backend language|Python 3.13|
|Frontend language|Python with CustomTkInter|
|Organization pattern|MVC|
|Development environment<br>IDE|VScode<br>git bash|
|Version control|Git<br>Github|

## Requirements

The program uses libraries that are not native to Python, so they must be installed to run the program.

|Library|Installation|
|:-:|:-:|
|Customtkinter|pip install customtkinter|
|PILL|pip install pillow|

# Clone

`gh repo clone heithorbevenuto1/Khob`

`git clone https://github.com/heithorbevenuto1/Khob.git`

## License
AGPL-3.0

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

AGPL-3.0 is an open-source license with strong *copyleft*. This means you are free to use, modify, and distribute this software, provided that **any modified version is also distributed under the same terms**.

**⚠️ Important about network use (SaaS):**
Unlike other licenses (such as GPL or MIT), the AGPL requires that, **if you modify this software and make it available for user interaction over a network (for example, as a web service or an API)**, you must make the source code of your modified version available to those users.

To read the full and official legal text, see the [LICENSE](LICENSE) file in this repository.
