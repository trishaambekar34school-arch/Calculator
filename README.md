
python:beginner final project

import tkinter as tk

LARGE_FONT_STYLE = ("Arial", 40, "bold")
SMALL_FONT_STYLE = ("Arial", 16)
DIGITS_FONT_STYLE = ("Arial", 40, "bold")
DEFAULT_FONT_STYLE = ("Arial", 20)

LIGHT_BLUE = "#9AA581"
OFF_WHITE = "#9FB873"
WHITE = "#FFFFFF"
LIGHT_PINK = "#CCD5C0"
LABEL_COLOUR = "#6E7753"


class calculator:
    def __init__(self):
        self.window = tk.Tk()
        self.window.geometry("257x575")
        self.window.resizable(0, 0)
        self.window.title("Trisha's Calculator")

        self.total_expression = ""
        self.current_expression = ""

        self.display_frame = self.create_display_frame()
        self.total_label, self.label = self.create_display_labels()

        self.digits = {
            7: (1, 1), 8: (1, 2), 9: (1, 3),
            4: (2, 1), 5: (2, 2), 6: (2, 3),
            1: (3, 1), 2: (3, 2), 3: (3, 3),
            0: (4, 2), '.': (4, 1)
        }

        self.operations = {
            "/": "\u00F7",
            "*": "\u00D7",
            "-": "-",
            "+": "+"
        }

        self.buttons_frame = self.create_buttons_frame()
        self.create_digit_buttons()
        self.create_operator_buttons()
        self.create_special_buttons()

    # Special Buttons (Clear, Equals)
    def create_special_buttons(self):
        self.create_clear_button()
        self.create_equals_button()

    # Display Labels (total expression + current)
    def create_display_labels(self):
        total_label = tk.Label(
            self.display_frame,
            text=self.total_expression,
            anchor=tk.E,
            bg=LIGHT_PINK,
            fg=LABEL_COLOUR,
            padx=24,
            font=SMALL_FONT_STYLE
        )
        total_label.pack(expand=True, fill="both")

        label = tk.Label(
            self.display_frame,
            text=self.current_expression,
            anchor=tk.E,
            bg=LIGHT_PINK,
            fg=LABEL_COLOUR,
            padx=24,
            font=LARGE_FONT_STYLE
        )
        label.pack(expand=True, fill="both")

        return total_label, label

    # Display frame background
    def create_display_frame(self):
        frame = tk.Frame(self.window, height=50, bg=LIGHT_PINK)
        frame.pack(expand=True, fill="both")
        return frame

    # Clear button
    def create_clear_button(self):
        button = tk.Button(
            self.buttons_frame,
            text="C",
            bg=LIGHT_BLUE,
            fg=LABEL_COLOUR,
            font=DEFAULT_FONT_STYLE,
            borderwidth=1,
            command=self.clear
        )
        button.grid(row=0, column=1, columnspan=3, sticky=tk.NSEW)

    # Equals button
    def create_equals_button(self):
        button = tk.Button(
            self.buttons_frame,
            text="=",
            bg=OFF_WHITE,
            fg=LABEL_COLOUR,
            font=DEFAULT_FONT_STYLE,
            borderwidth=1,
            command=self.evaluate
        )
        button.grid(row=4, column=3, columnspan=2, sticky=tk.NSEW)

    # Operator buttons
    def create_operator_buttons(self):
        i = 0
        for operator, symbol in self.operations.items():
            button = tk.Button(
                self.buttons_frame,
                text=symbol,
                bg=OFF_WHITE,
                fg=LABEL_COLOUR,
                font=DEFAULT_FONT_STYLE,
                borderwidth=1,
                command=lambda x=operator: self.append_operator(x)
            )
            button.grid(row=i, column=4, sticky=tk.NSEW)
            i += 1

    def append_operator(self, operator):
        self.current_expression += operator
        self.total_expression += self.current_expression
        self.current_expression = ""
        self.update_total_label()
        self.update_label()

    # Clear all
    def clear(self):
        self.current_expression = ""
        self.total_expression = ""
        self.update_label()
        self.update_total_label()

    def add_to_epression(self, value):
        self.current_expression += str(value)
        self.update_label()

    def evaluate(self):
        self.total_expression += self.current_expression
        self.update_total_label()
        self.current_expression = str(eval(self.total_expression))
        self.total_expression = ""
        self.update_label()

    def update_total_label(self):
        self.total_label.config(text=self.total_expression)

    def update_label(self):
        self.label.config(text=self.current_expression)

    # Buttons frame
    def create_buttons_frame(self):
        frame = tk.Frame(self.window)
        frame.pack(expand=True, fill="both")
        return frame

    # Digit buttons
    def create_digit_buttons(self):
        for digit, grid_value in self.digits.items():
            button = tk.Button(
                self.buttons_frame,
                text=str(digit),
                bg=WHITE,
                fg=LABEL_COLOUR,
                font=DIGITS_FONT_STYLE,
                borderwidth=1,
                command=lambda x=digit: self.add_to_epression(x)
            )
            button.grid(row=grid_value[0], column=grid_value[1], sticky=tk.NSEW)

    # Start the app
    def run(self):
        self.window.mainloop()


if __name__ == "__main__":
    calc = calculator()
    calc.run()  # window opens when run from terminal


