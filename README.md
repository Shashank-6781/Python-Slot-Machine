**Project Overview**
This is a robust, logic-driven Python 3.12 simulation of a classic 3-reel slot machine. The project focuses on core software engineering principles including state management, algorithmic randomness, and input validation.

**Key Features**
- **Dynamic Betting System:** Allows users to manage a virtual balance and place custom bets.
- **Weighted Randomness:** Utilizes Python’s random module to simulate reel spins with independent probability distributions.
- **Logic-Based Payouts:** Features a custom algorithm that calculates winnings based on symbol matching and line combinations.
- **State Persistence:** Maintains a session-based record of wins, losses, and total balance.
- **User Guardrails:** Implemented thorough input validation to prevent crashes from non-numeric or invalid bet entries.

**Tech Stack**
- **Language:** Python 3.12.
- **Modules:** random (for PRNG logic), math (for multiplier calculations).
- **Environment:** VS Code / Terminal.

**How to Run**
Ensure you have Python 3.x installed.

**Clone this repository:**
git clone https://github.com/Shashank-6781/Python-Slot-Machine.git

**Navigate to the folder and run:**
python main.py

**Future Roadmap**
- **Database Integration:** Plan to connect to PostgreSQL (Neon) to store global high scores and persistent user accounts.
- **GUI Upgrade:** Transition from a terminal-based interface to a graphical UI using Streamlit or Tkinter.
