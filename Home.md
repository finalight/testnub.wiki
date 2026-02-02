Here’s your content cleanly formatted in **Markdown**, ready to drop into a README or assignment doc 👌

---

# Match-3 Take-Home Assignment (v3)

## Initialization

On startup, the game prompts the user for the field size and a brick set.

* **Prompt:**

  ```
  Please enter field size (width and height) and up to 5 bricks set:
  ```

* **Input Format:**
  The first two numbers are the field **width** and **height**.

* **Brick Definition:**
  Each brick starts with an orientation followed by three symbols:

  * `H` — Horizontal
  * `V` — Vertical

* **Brick Limit:**
  Up to **5 bricks** can be provided.

* **Allowed Symbols:**

  ```
  ~  ^  *  @  A
  ```

---

## Game Loop

The game proceeds through a series of frames until **all bricks are used** or the **field is blocked**.

---

### 1. Brick Spawning

* The brick appears at the **top of the field**.
* **Horizontal bricks:**
  Centered in the **top row**.
* **Vertical bricks:**
  Centered in the **top three rows**.
* **Immediate End:**
  If the starting position is already blocked, the game ends immediately.

---

### 2. Frame Processing

For each frame, the following sequence occurs:

#### Display

* The current field is displayed.

#### User Input

* The user is prompted for **up to 2 commands**.

* **Valid Commands:**

  * `L` — Move left
  * `R` — Move right
  * `D` — Drop

* **Command Rules:**

  * Only the **first two commands** are processed per frame.
  * `L` / `R`: Move the brick by one column if possible.
  * `D`: Drop the brick as far down as possible, stopping above existing bricks or the bottom.
  * Invalid commands (out of bounds or colliding with another brick) are **ignored**.

#### Automatic Movement

* After commands are processed, the brick **always drops by one row automatically**.

---

### 3. Stationary Bricks and Matching

When a brick cannot move further down, it becomes stationary.

* **Match-3 Check:**
  The system checks for any **horizontal or vertical** line of **3 or more matching symbols**.

* **Clearing:**
  Matching cells are removed and become empty.

* **Gravity:**
  Gravity is **not applied** to remaining blocks after a match is cleared.

* **Next Brick:**
  The next brick appears at the top.
  If it cannot be placed, the game ends.

---

## Game End

After the game ends, the user is prompted to restart or quit.

* `S` — Restart the game from the initialization stage

* `Q` — Exit the game

* **Closing Message:**

  ```
  Thank you for playing Match-3!
  ```

---

## Example Scenario Logic

| Frame | Action / Input | Remark                                                                                                       |
| ----: | -------------- | ------------------------------------------------------------------------------------------------------------ |
|     1 | `H^^*`         | First horizontal brick is rendered centered in the top row                                                   |
|     2 | `LL`           | Only the first `L` is processed; the second is ignored as it would move the brick out of bounds              |
|     5 | `LLR`          | First `L` moves the brick; second `L` is out of bounds; `R` is ignored because only 2 commands are processed |
|     8 | Stationary     | Brick stops moving; the program checks for matches. Three `^` symbols are found horizontally and removed     |

---

If you want, I can also:

* tighten this into a **formal spec**
* add **ASCII diagrams** for brick spawning
* or help turn this directly into **pseudocode / Python structure**
