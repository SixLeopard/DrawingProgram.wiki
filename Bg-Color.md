# Bg color information documentation

***

## changes turtle background color depending on the button you press:

### Background White:
```python
 button = tk.Button(master = root, text="BG White", fg="black",command=BGWhite, highlightthickness=5, bd=0.5) 
 button.pack(side=tk.RIGHT, padx=[10,20], pady=[5,5])
```
### Background Black:
```python
 button = tk.Button(master = root, text="BG Black", fg="black",command=BGBlack, highlightthickness=5, bd=0.5)
 button.pack(side=tk.RIGHT, padx=[10,20], pady=[5,5])
```