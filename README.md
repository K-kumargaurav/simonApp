## 🟡 Simon Says — Memory Game  
A modern, minimal recreation of the classic **Simon Says** memory game built using **HTML, CSS, and JavaScript**. The logic is handcrafted — no frameworks, just clean vanilla JS doing the heavy lifting.

## 🎮 How It Works  
As soon as the user presses any key, the game kicks off a sequence of flashing colored buttons. Each level adds one new color to the computer-generated pattern.  
Your mission? Repeat the sequence without messing up. Miss even one step, and the game resets with a clean red flash of shame.

## ✨ Features  
- Dynamic level progression  
- CPU-generated random sequences  
- Visual button flashes for both game and user inputs  
- Real-time validation of the player’s moves  
- Clean reset system for quick restarts  

## 🧠 Core Logic  
- `gameSeq[]`: Stores the computer’s sequence  
- `userSeq[]`: Tracks the player’s choices  
- `levelUp()`: Adds new color + updates UI  
- `checkAns()`: Compares user input with the expected sequence  
- `reset()`: Reboots the entire game state when the player fails  

## 💡 Why This Project  
A perfect intro project for understanding DOM manipulation, event handling, and game logic loops. Simple concept, sharp logic — a great stepping stone into interactive web development.
