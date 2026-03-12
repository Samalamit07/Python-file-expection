# ==========================================
# Python File Handling and Automation Script
# Features:
# 1. Read data from a text file
# 2. Write data to a text file
# 3. Read and write CSV files
# 4. Rename files automatically
# 5. Move files to another folder
# 6. Delete files if required
# 7. Use try-except blocks for error handling
# ==========================================

import os        # Used for file operations like rename/delete
import shutil    # Used for moving files
import csv       # Used for CSV file handling

# -----------------------------
# Function: Read text file
# -----------------------------
def read_text_file(filename):
    try:
        # Open file in read mode
        with open(filename, "r") as file:
            content = file.read()
            print("File Content:\n", content)
    except FileNotFoundError:
        print("Error: File not found.")
    except Exception as e:
        print("Unexpected error:", e)


# -----------------------------
# Function: Write text file
# -----------------------------
def write_text_file(filename, text):
    try:
        # Open file in write mode (creates file if not exists)
        with open(filename, "w") as file:
            file.write(text)

        print("Text written successfully.")
    except Exception as e:
        print("Error writing file:", e)


# -----------------------------
# Function: Write CSV file
# -----------------------------
def write_csv_file(filename):
    try:
        # Sample data to store in CSV
        data = [
            ["ID", "Name", "Age"],
            [1, "Rahul", 22],
            [2, "Priya", 21],
            [3, "Amit", 23]
        ]

        # Open CSV file in write mode
        with open(filename, "w", newline="") as file:
            writer = csv.writer(file)

            # Write rows into CSV
            writer.writerows(data)

        print("CSV file created successfully.")

    except Exception as e:
        print("Error writing CSV:", e)


# -----------------------------
# Function: Read CSV file
# -----------------------------
def read_csv_file(filename):
    try:
        with open(filename, "r") as file:
            reader = csv.reader(file)

            print("\nCSV File Content:")
            for row in reader:
                print(row)

    except FileNotFoundError:
        print("CSV file not found.")
    except Exception as e:
        print("Error reading CSV:", e)


# -----------------------------
# Function: Rename file
# -----------------------------
def rename_file(old_name, new_name):
    try:
        os.rename(old_name, new_name)
        print(f"File renamed from {old_name} to {new_name}")
    except FileNotFoundError:
        print("File not found for renaming.")
    except Exception as e:
        print("Rename error:", e)


# -----------------------------
# Function: Move file
# -----------------------------
def move_file(source, destination):
    try:
        shutil.move(source, destination)
        print("File moved successfully.")
    except FileNotFoundError:
        print("File not found for moving.")
    except Exception as e:
        print("Move error:", e)


# -----------------------------
# Function: Delete file
# -----------------------------
def delete_file(filename):
    try:
        os.remove(filename)
        print("File deleted successfully.")
    except FileNotFoundError:
        print("File not found for deletion.")
    except Exception as e:
        print("Delete error:", e)


# -----------------------------
# Main Program Execution
# -----------------------------
if __name__ == "__main__":

    print("Starting File Automation Script...\n")

    # Write text file
    write_text_file("sample.txt", "Hello! This is a Python file automation project.")

    # Read text file
    read_text_file("sample.txt")

    # Create CSV
    write_csv_file("students.csv")

    # Read CSV
    read_csv_file("students.csv")

    # Rename file
    rename_file("sample.txt", "renamed_sample.txt")

    # Create folder if not exists
    if not os.path.exists("backup"):
        os.makedirs("backup")

    # Move file
    move_file("renamed_sample.txt", "backup/renamed_sample.txt")

    # Delete CSV file
    delete_file("students.csv")

    print("\nAutomation process completed.")
