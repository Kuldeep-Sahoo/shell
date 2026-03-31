# Linux Shell Commands Cheat Sheet

This cheat sheet covers the basic and intermediate shell commands practiced in this workspace, focusing on file manipulation, text processing, and searching.

## 📁 1. File Creation and Viewing

* **Create an empty file:**
    ```bash
    touch newfile.txt
    ```
* **Write to a file directly from the terminal (Press `Ctrl+D` to save and exit):**
    ```bash
    cat > newFileByCat.txt
    ```
* **Read the contents of a file:**
    ```bash
    cat file.txt
    ```

## ✍️ 2. Output and Redirection

* **Print text to the terminal:**
    ```bash
    echo "hello"
    ```
* **Overwrite a file with text (`>`):**
    ```bash
    echo "hello" > tt.txt
    ```
    *Note: If `tt.txt` already exists, this will erase its previous contents.*
* **Append text to the end of a file (`>>`):**
    ```bash
    echo "linux is powerful" >> file.txt
    ```

## 🔍 3. Searching for Text (`grep`)

The `grep` command is used to search for specific patterns within files.

* **Basic search:**
    ```bash
    grep "kuldeep" file.txt
    ```
* **Case-insensitive search (`-i`):**
    ```bash
    grep -i "kuldeep" file.txt
    ```
* **Show line numbers with results (`-n`):**
    ```bash
    grep -n "kuldeep" file.txt
    ```
* **Search across all text files in the directory:**
    ```bash
    grep "cat" *.txt
    ```

## 🔎 4. Finding Files (`find`)

* **Find a file by exact name in the current directory (`.`) and its subdirectories:**
    ```bash
    find . -name "file.txt"
    ```
* **Find files using a wildcard (e.g., all `.txt` files):**
    ```bash
    find . -name "*.txt"
    ```

## 🔀 5. Piping (`|`)

Pipes take the output of the command on the left and pass it as the input to the command on the right.

* **Filter directory listings:**
    ```bash
    ls | grep "txt"
    ```
* **Chain commands to count occurrences:**
    Find how many times "ERROR:" appears in a file:
    ```bash
    cat kk.sahoo | grep "ERROR:" | wc -l
    ```

## 📊 6. Sorting and Removing Duplicates

* **Sort file contents alphabetically:**
    ```bash
    sort file.txt
    ```
* **Remove *adjacent* duplicate lines:**
    ```bash
    uniq kk.sahoo
    ```
* **Sort and then remove ALL duplicates (Best practice):**
    ```bash
    sort file.txt | uniq
    ```

## 🧮 7. Word Count (`wc`)

* **Get total lines, words, and bytes:**
    ```bash
    wc kk.sahoo
    ```
* **Count ONLY the number of lines (`-l`):**
    ```bash
    wc -l kk.sahoo
    ```

## 🔐 8. File Permissions (`chmod`)

*Note: In the session, `chmod test.c` resulted in a missing operand error because you need to specify **how** to change the permissions before specifying the file.*

* **Correct Syntax:** `chmod [permissions] [filename]`
* **Make a file executable:**
    ```bash
    chmod +x test.c
    ```
* **Give read, write, and execute permissions to the owner (Numeric mode):**
    ```bash
    chmod 700 test.c
    ```