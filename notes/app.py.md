# app.py

import os

NOTES_DIR = "notes"

def create_note():
    title = input("Note title: ")

    filename = title.replace(" ", "_") + ".md"

    path = os.path.join(NOTES_DIR, filename)

    print("\nWrite your note.")
    print("Type END on a new line to finish.\n")

    lines = []

    while True:
        line = input()

        if line.strip().upper() == "END":
            break

        lines.append(line)

    content = "\n".join(lines)

    with open(path, "w") as file:
        file.write(f"# {title}\n\n")
        file.write(content)

    print(f"\nNote saved: {filename}\n")

def view_notes():
    files = os.listdir(NOTES_DIR)

    if not files:
        print("\nNo notes found.\n")
        return

    print("\n===== NOTES =====\n")

    for i, file in enumerate(files, start=1):
        print(f"{i}. {file}")

    print()

def read_note():
    filename = input("Enter note filename: ")

    path = os.path.join(NOTES_DIR, filename)

    if not os.path.exists(path):
        print("\nNote not found.\n")
        return

    with open(path, "r") as file:
        content = file.read()

    print("\n===== NOTE =====\n")
    print(content)
    print()

def search_notes():
    keyword = input("Search keyword: ").lower()

    files = os.listdir(NOTES_DIR)

    found = False

    for file in files:
        if keyword in file.lower():
            print(file)
            found = True

    if not found:
        print("\nNo matching notes.\n")

def delete_note():
    filename = input("Enter filename to delete: ")

    path = os.path.join(NOTES_DIR, filename)

    if os.path.exists(path):
        os.remove(path)
        print("\nNote deleted.\n")
    else:
        print("\nFile not found.\n")

def main():
    while True:
        print("===== MARKDOWN NOTES MANAGER =====")
        print("1. Create Note")
        print("2. View Notes")
        print("3. Read Note")
        print("4. Search Notes")
        print("5. Delete Note")
        print("6. Exit")

        choice = input("\nChoose option: ")

        if choice == "1":
            create_note()

        elif choice == "2":
            view_notes()

        elif choice == "3":
            read_note()

        elif choice == "4":
            search_notes()

        elif choice == "5":
            delete_note()

        elif choice == "6":
            print("\nGoodbye!")
            break

        else:
            print("\nInvalid option.\n")

if __name__ == "__main__":
    main()
