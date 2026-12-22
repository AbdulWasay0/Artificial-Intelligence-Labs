# Artificial Intelligence Labs

Python coursework spanning search, game trees, clustering and classification. Each lab is a standalone exercise. Start with [iterative DFS](Ai%20Lab%206.py) and [minimax](Ai%20Lab%208.py) to explore two runnable algorithms without installing external libraries.

## Quick start

Run these commands from the repository root with Python 3.

```bash
python "Ai Lab 6.py"
python "Ai Lab 8.py"
```

For the minimax tree, the three children of root `A` evaluate to 9, 0 and 4. The maximizing player selects **9**. Try changing a leaf in `values` and trace which decisions change.

For the data analysis and plotting exercises, install the packages in a virtual environment.

```bash
python -m pip install numpy pandas matplotlib networkx scikit-learn openpyxl
python "Ai Lab 9.py"
```

## Lab guide

| Exercise | Focus | What to run or read |
| --- | --- | --- |
| [Lab 1](Ai%20Lab%201/) | Python basics | Run `Lab1.py` for the unit converter. The other file records an interactive shell session. |
| [Lab 2](Ai%20Lab%202/) | Inheritance | The scientific calculator imports `basic_calc` from the neighbouring `basic.py`. |
| [Lab 3](Ai%20Lab%203.py) | NumPy and pandas | Array operations and retail data preparation using [Online Retail.xlsx](Online%20Retail.xlsx) |
| [Lab 4](Ai%20Lab%204.py) | Intelligent agents | Reflex rules, Wumpus World and Pacman examples |
| [Lab 5](Ai%20Lab%205.py) | Graph paths and plotting | Recursive path examples and an active bubble chart |
| [Lab 6](Ai%20Lab%206.py) | Depth-first search | Stack-based traversal of a graph from node `s` |
| [Lab 7](Ai%20Lab%207.py) | Clustering | Manual K-means and a comparison with agglomerative clustering |
| [Lab 8](Ai%20Lab%208.py) | Adversarial search | Recursive minimax over a fixed game tree |
| [Lab 9](Ai%20Lab%209.py) | Binary prediction | Explore how changing one weight affects accuracy on synthetic data |
| [Lab 11](Ai%20Lab%2011.py) | Logistic regression | Titanic preprocessing, confusion matrix and classification report |
| [Theory 2](Ai%20Theory%202.py) | Tkinter | Interactive missing-number exercise |

## Running the archived examples

Labs 3, 4 and 7 preserve exercises inside triple-quoted blocks. Copy the section you want to run, including its imports, into a separate script. Lab 7 names [mushrooms.csv](mushrooms.csv) as a follow-up exercise.

Lab 11 expects an external `titanic.csv`. Update its local file path and supply `Survived`, `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare` and `Embarked`. Lab 9 runs with the small dataset defined in the script.
