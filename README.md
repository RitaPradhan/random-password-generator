

#  Random Password Generator (Tkinter)

This project is a **GUI-based random password generator** built using Python and Tkinter.
It allows users to generate secure passwords by specifying the **password length** and whether **character repetition** is allowed.

---

##  Overview

The application creates passwords using a mix of **uppercase letters, lowercase letters, numbers, and symbols**.
Users interact through a graphical interface instead of the command line.

---

##  Features

* Graphical User Interface (GUI)
* Custom password length
* Option to allow or disallow character repetition
* Uses letters, numbers, and symbols
* Error handling for invalid inputs
* Read-only output field for generated password

---

## Technologies Used

* Python
* Tkinter
* Random module

---

##  Requirements

* Python 3.x
* Tkinter (comes pre-installed with Python)

---

##  Usage

1. Run the script:

```bash
python password_generator.py
```

2. Enter:

   * **Password length**
   * **Repetition option**

     * `1` → No repetition
     * `2` → Repetition allowed

3. Click **Generate Password**.

---

##  How It Works

1. Takes user inputs from GUI
2. Validates inputs
3. Randomly selects characters
4. Converts character list into a string
5. Displays the password in a read-only field

---

##  Key Options

| Input      | Description                          |
| ---------- | ------------------------------------ |
| Length     | Number of characters in the password |
| Repetition | Allow repeated characters or not     |

---

##  Limitations

* No password strength indicator
* No clipboard copy option
* GUI size is fixed

---

 




