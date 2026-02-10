import tkinter as tk
from tkinter import messagebox

def calculate():
    try:
        x = float(entry_x.get())
        y = float(entry_y.get())
        z = float(entry_z.get())

        t = (x > 0) and (y > 0 or z < 0)

        result_var.set(str(t))
    except:
        messagebox.showerror("Помилка", "Введіть числа!")

root = tk.Tk()
root.title("Обчислення логічного виразу")
root.geometry("300x250")

# Підписи і поля
tk.Label(root, text="Введіть x").pack()
entry_x = tk.Entry(root)
entry_x.pack()

tk.Label(root, text="Введіть y").pack()
entry_y = tk.Entry(root)
entry_y.pack()

tk.Label(root, text="Введіть z").pack()
entry_z = tk.Entry(root)
entry_z.pack()
