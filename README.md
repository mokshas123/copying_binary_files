# Binary File Copier in Python

This project demonstrates how to **copy binary files** (such as images, videos, or any non-text files) using Python.  
The script reads a binary file (`rb` mode) and writes it to a new file (`wb` mode).

---

## 🚀 Features
- Copies binary files like `.png`, `.jpg`, `.mp4`, `.pdf`, etc.
- Uses Python’s built-in file handling (no external libraries required).
- Simple error handling included.

---

## 📝 Code Example

```python
def copy_binary_file(source_path, destination_path):
    try:
        with open(source_path, 'rb') as source_file:
            content = source_file.read()
            print(content)  # Prints raw binary data
        with open(destination_path, 'wb') as destination_file:
            destination_file.write(content)
        print(f"File copied successfully from {source_path} to {destination_path}")
    except Exception as e:
        print(f"An error occurred: {e}")


source_file_path = "copy_bin_file\\sample1.png"
destination_file_path = "copy_bin_file\\sample2.png"
copy_binary_file(source_file_path, destination_file_path)
