
import tkinter as tk
import ast
import math
import operator
import sqlite3

# ---------------- DATABASE CONNECTION ----------------

conn = sqlite3.connect("calculator_history.db")

conn.execute("""
CREATE TABLE IF NOT EXISTS history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    calculation TEXT NOT NULL,
    result TEXT NOT NULL,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
)
""")

conn.commit()


# ---------------- MAIN WINDOW ----------------

root = tk.Tk()
root.title("Advanced Digital Calculator")
root.geometry("420x700")
root.resizable(False, False)
root.configure(bg="#171923")

expression = ""
display_var = tk.StringVar()


# ---------------- SAFE CALCULATION ----------------

operators = {
    ast.Add: operator.add,
    ast.Sub: operator.sub,
    ast.Mult: operator.mul,
    ast.Div: operator.truediv,
    ast.Mod: operator.mod,
    ast.Pow: operator.pow
}


def safe_calculate(node):

    if isinstance(node, ast.Expression):
        return safe_calculate(node.body)

    if isinstance(node, ast.Constant):
        if type(node.value) in (int, float):
            return node.value
        raise ValueError("Invalid number")

    if isinstance(node, ast.BinOp):
        op_type = type(node.op)

        if op_type not in operators:
            raise ValueError("Invalid operator")

        left = safe_calculate(node.left)
        right = safe_calculate(node.right)

        if op_type == ast.Pow and abs(right) > 1000:
            raise ValueError("Exponent too large")

        return operators[op_type](left, right)

    if isinstance(node, ast.UnaryOp):
        value = safe_calculate(node.operand)

        if isinstance(node.op, ast.USub):
            return -value

        if isinstance(node.op, ast.UAdd):
            return value

        raise ValueError("Invalid operation")

    if isinstance(node, ast.Call):
        if (isinstance(node.func, ast.Name)
                and node.func.id == "sqrt"
                and len(node.args) == 1
                and not node.keywords):

            return math.sqrt(safe_calculate(node.args[0]))

    raise ValueError("Invalid expression")


# ---------------- DISPLAY FUNCTIONS ----------------

def press(value):
    global expression

    if display_var.get() in (
        "Error", "Cannot divide by zero",
        "Invalid Input", "Invalid square root"
    ):
        expression = ""

    expression += str(value)
    display_var.set(expression)


def clear():
    global expression
    expression = ""
    display_var.set("")


def backspace():
    global expression

    expression = expression[:-1]
    display_var.set(expression)


# ---------------- ADVANCED FUNCTIONS ----------------

def percentage():
    global expression

    if expression:
        expression = "(" + expression + ")/100"
        display_var.set(expression)


def square_root():
    global expression

    if expression:
        expression = "sqrt(" + expression + ")"
        display_var.set(expression)


def square():
    global expression

    if expression:
        expression = "(" + expression + ")**2"
        display_var.set(expression)


# ---------------- DATABASE HISTORY FUNCTIONS ----------------

def add_history(calculation, result):

    # Insert calculation into SQLite database
    conn.execute(
        "INSERT INTO history (calculation, result) VALUES (?, ?)",
        (calculation, str(result))
    )

    # Save changes permanently
    conn.commit()

    # Display the new calculation in the history box
    history_box.insert(
        tk.END,
        f"{calculation} = {result}"
    )

    history_box.yview(tk.END)


def load_history():

    # Get previously saved calculations
    records = conn.execute(
        "SELECT calculation, result FROM history ORDER BY id"
    ).fetchall()

    # Display saved calculations
    for calculation, result in records:
        history_box.insert(
            tk.END,
            f"{calculation} = {result}"
        )


def clear_history():

    conn.execute("DELETE FROM history")
    conn.commit()

    history_box.delete(0, tk.END)


# ---------------- RESULT FUNCTION ----------------

def calculate():
    global expression

    try:
        if not expression:
            return

        calculation = expression

        tree = ast.parse(expression, mode="eval")
        result = safe_calculate(tree)

        if not math.isfinite(float(result)):
            raise ValueError("Invalid result")

        if isinstance(result, float) and result.is_integer():
            result = int(result)

        result = round(result, 10)

        # Save calculation in database and history box
        add_history(calculation, result)

        expression = str(result)
        display_var.set(expression)

    except ZeroDivisionError:
        expression = ""
        display_var.set("Cannot divide by zero")

    except ValueError as error:
        expression = ""
        display_var.set(
            "Invalid square root"
            if "math domain" in str(error)
            else "Invalid Input"
        )

    except Exception:
        expression = ""
        display_var.set("Error")


# ---------------- TITLE ----------------

title = tk.Label(
    root,
    text="DIGITAL CALCULATOR",
    font=("Arial", 17, "bold"),
    bg="#171923",
    fg="#FFFFFF"
)

title.pack(pady=15)


# ---------------- DISPLAY SCREEN ----------------

display = tk.Entry(
    root,
    textvariable=display_var,
    font=("Arial", 23),
    bg="#292D3E",
    fg="#FFFFFF",
    insertbackground="white",
    justify="right",
    bd=0
)

display.pack(fill="x", padx=15, ipady=20)


# ---------------- BUTTON FRAME ----------------

button_frame = tk.Frame(
    root,
    bg="#171923"
)

button_frame.pack(pady=15)

buttons = [
    ["C", "⌫", "%", "÷"],
    ["7", "8", "9", "×"],
    ["4", "5", "6", "-"],
    ["1", "2", "3", "+"],
    ["√", "0", ".", "="],
    ["x²", "(", ")", " "]
]


def button_action(value):

    if value == "C":
        return clear

    elif value == "⌫":
        return backspace

    elif value == "=":
        return calculate

    elif value == "%":
        return percentage

    elif value == "√":
        return square_root

    elif value == "x²":
        return square

    elif value == "×":
        return lambda: press("*")

    elif value == "÷":
        return lambda: press("/")

    elif value == " ":
        return lambda: None

    else:
        return lambda: press(value)


# ---------------- CREATE BUTTONS ----------------

for i, row in enumerate(buttons):

    for j, value in enumerate(row):

        if value == " ":
            continue

        if value in ["÷", "×", "-", "+", "="]:
            bg_color = "#F39C45"

        elif value in ["C", "⌫", "%", "√", "x²"]:
            bg_color = "#41465C"

        else:
            bg_color = "#292D3E"

        btn = tk.Button(
            button_frame,
            text=value,
            font=("Arial", 16, "bold"),
            width=6,
            height=2,
            bg=bg_color,
            fg="white",
            activebackground="#626A85",
            activeforeground="white",
            bd=0,
            command=button_action(value)
        )

        btn.grid(
            row=i,
            column=j,
            padx=5,
            pady=5
        )

delete_button = tk.Button(
    button_frame,
    text="DEL",
    font=("Arial", 12, "bold"),
    width=6,
    height=2,
    bg="#41465C",
    fg="white",
    activebackground="#626A85",
    activeforeground="white",
    bd=0,
    command=clear_history
    #command=delete_selected_history
)

delete_button.grid(
    row=5,
    column=3,
    padx=5,
    pady=5
)



# ---------------- HISTORY SECTION ----------------

history_title = tk.Label(
    root,
    text="CALCULATION HISTORY",
    font=("Arial", 12, "bold"),
    bg="#171923",
    fg="white"
)

history_title.pack(pady=5)


history_box = tk.Listbox(
    root,
    height=5,
    font=("Arial", 11),
    bg="#292D3E",
    fg="white",
    selectbackground="#F39C45",
    bd=0
)

history_box.pack(
    fill="both",
    padx=15,
    pady=5
)

# Load old history from database when app starts
load_history()


history_clear = tk.Button(
    root,
    text="Clear History",
    font=("Arial", 10),
    bg="#41465C",
    fg="white",
    bd=0,
    command=clear_history
)

history_clear.pack(pady=8)


# ---------------- CLOSE DATABASE ----------------

def close_application():
    conn.close()
    root.destroy()


root.protocol("WM_DELETE_WINDOW", close_application)


# ---------------- RUN APPLICATION ----------------

root.mainloop()
