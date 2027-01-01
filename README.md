# Hi, I'm Dhruv

I like building things from the ground up to see how they really work: a neural network library without any ML framework, Tetris in plain C, and a desktop reader for e-books.

## Languages and tools

What I've used in my own projects:

| Language | With | Where |
| :--- | :--- | :--- |
| **C++** | C++17, Qt 6, OpenGL, CMake | [MiniANN](https://github.com/youraverageguy-123/MiniANN-MVP) |
| **Python** | scikit-learn, NumPy, pandas, Matplotlib, SQLite | [News classifier](https://github.com/youraverageguy-123/SML_Project), [BookBuddy](https://github.com/youraverageguy-123/BookBuddy) |
| **C** | raylib | [Tetris](https://github.com/youraverageguy-123/Tetris) |
| **TypeScript** | React, Tailwind CSS, Vite | [BookBuddy](https://github.com/youraverageguy-123/BookBuddy) |
| **Rust** | Tauri | [BookBuddy](https://github.com/youraverageguy-123/BookBuddy) |
| **LaTeX** | Project reports | [MiniANN](https://github.com/youraverageguy-123/MiniANN-MVP), [News classifier](https://github.com/youraverageguy-123/SML_Project) |

## Projects

### [MiniANN](https://github.com/youraverageguy-123/MiniANN-MVP): a neural network library from scratch

`C++17` `Qt 6` `OpenGL` · team of four

Layers, backpropagation and three optimizers (SGD, Momentum and Adam), with no ML framework underneath. The tests check the gradients against numerically calculated ones. I wrote the first working version, the live view of the training and the 3D view of the network.

### [BookBuddy](https://github.com/youraverageguy-123/BookBuddy): a reader that remembers the story

`Python` `TypeScript` `React` `Rust`

Reads EPUB and PDF on Windows and keeps track of the characters, their relationships and the timeline, only up to the chapter you've reached. Your books stay on your PC. [Try the early version](https://github.com/youraverageguy-123/BookBuddy/releases/latest)

### [News classifier](https://github.com/youraverageguy-123/SML_Project): old methods against new ones

`Python` `scikit-learn` `LaTeX`

Can a computer tell sports news from business news? I compared word counts, GloVe and DistilBERT with classic models on the AG News dataset. The best pair reached 90.2% accuracy. The simplest model, nearest neighbours, went from 53% with word counts to 88% with DistilBERT.

### [Tetris](https://github.com/youraverageguy-123/Tetris): the classic, in plain C

`C` `raylib`

About 1,800 lines, with player profiles, saved high scores, a preview of the next piece and a speed that rises with your score.

## Open source

<a href="https://github.com/youraverageguy-123/Dynamic-Island-for-Windows"><img src="banner.webp" width="100%" alt="Three cards of the Dynamic Island for Windows: a pixel cat beside the clock, a song playing, and a clock pulled towards a black hole"></a>

I contribute to **[Dynamic Island for Windows](https://github.com/devcode90/Dynamic-Island-for-Windows)**, a free mod with more than 100,000 users. Some of what I've added:

- Karaoke lyrics that follow the voice, word by word
- An animated weather card and an air quality card
- Download tracking with a history
- A clipboard tab, a Bluetooth tab with battery levels, and one shortcut that mutes every microphone

[My merged pull requests](https://github.com/devcode90/Dynamic-Island-for-Windows/pulls?q=is%3Apr+is%3Amerged+author%3Ayouraverageguy-123) · In review: [a phone link, 84 small tools and 24 living clocks](https://github.com/devcode90/Dynamic-Island-for-Windows/pull/237)

To go with it, I make [Island](https://github.com/youraverageguy-123/island-drop), a free Android app that sends files, photos and text between your phone and your PC over your own Wi-Fi.

## Say hello

Found a bug or have an idea? Open an issue in the project, I read all of them. If something here helps you, you can [sponsor my work](https://github.com/sponsors/youraverageguy-123).
