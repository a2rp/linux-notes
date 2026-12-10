# Chapter 011: Editing Text with nano and vim

## Goals

Learn to edit plain-text files in a terminal, create and save a small file with nano, understand the modal basics of Vim, and verify your changes. Editor shortcuts can differ by version and configuration.

## 1. Use a practice file

Work in the disposable directory created earlier:

~~~bash
cd "$HOME/linux-file-practice"
~~~

Confirm the location with pwd before editing. A terminal editor changes the file you open, so avoid experimenting on system configuration or important project files.

## 2. nano basics

Open or create a file:

~~~bash
nano notes.txt
~~~

Type ordinary text. The bottom of the screen lists shortcut hints. In nano, ^ usually represents the Ctrl key. Common operations include:

- Ctrl+O: write the file (save); press Enter to confirm the filename.
- Ctrl+X: exit.
- Ctrl+W: search.
- Ctrl+K: cut the current line or selected text, depending on version and selection.
- Ctrl+U: paste the last cut text.

A safe first exercise: type two lines, press Ctrl+O, confirm notes.txt, then Ctrl+X. Read the result with cat notes.txt.

If nano asks whether to save modified text when exiting, choose the option you intend. Do not assume unsaved changes were kept.

## 3. vim and its modes

Vim is a modal editor. In Normal mode, keys navigate and issue editing commands. In Insert mode, typed characters enter the document. Press Esc to return to Normal mode.

Open a practice file:

~~~bash
vim vim-notes.txt
~~~

Basic sequence:

1. Press i to enter Insert mode.
2. Type a short sentence.
3. Press Esc to return to Normal mode.
4. Type :w and press Enter to save.
5. Type :q and press Enter to exit.

To save and exit together, use :wq. If you opened a file without changes, :q exits. If changes are unsaved, Vim may refuse to quit; decide whether to save or discard intentionally.

The command :q! discards unsaved changes. Use it only when you explicitly intend to throw away the changes in that editor session.

## 4. Vim navigation essentials

In Normal mode:

- h, j, k, l commonly move left, down, up, and right.
- w moves to a next word.
- 0 moves to the start of a line.
- $ moves to the end of a line.
- i starts Insert mode before the cursor.
- a starts Insert mode after the cursor.
- x deletes a character under the cursor.
- dd deletes a line.

Vim commands can be powerful and behave differently when combined with counts or ranges. Practice on a disposable file and use :help command-name for details.

## 5. Which editor should you choose?

nano is often easier for a first edit because its shortcuts are visible. Vim is available on many servers and supports efficient keyboard-driven editing, but it has a learning curve. Some systems install vi or a minimal Vim build rather than full Vim. The default editor may be configured differently.

You do not need to master every editor to learn Linux. Pick one editor for simple notes, then learn the other if your work requires it.

## 6. Verify edits and avoid overwrite mistakes

After editing, inspect the file:

~~~bash
cat notes.txt
wc -l notes.txt
~~~

If you need to preserve an existing file, make a backup using a clear, separate filename before editing, following your project or system's backup policy. Do not rely on an editor undo history as your only backup.

When running an editor with sudo, the editor receives elevated privileges and can modify system files. Prefer a safer supported configuration workflow, and use privilege escalation only when it is required and understood.

## 7. Common beginner problems

- **Vim appears to insert letters as commands:** press Esc; you are probably in Normal mode. Press i to type text.
- **Cannot exit Vim:** press Esc, type :q, press Enter. If you intentionally want to discard unsaved edits, :q! discards them.
- **Changes disappeared:** they may not have been saved. Reopen the file and verify after saving.
- **nano shortcut seems wrong:** look at the current shortcut bar; versions can differ.
- **File opens as unreadable symbols:** it may be binary or use another encoding. Do not save it as plain text without understanding the format.
- **Permission denied:** confirm whether editing is appropriate and check ownership; do not immediately use sudo.

## 8. Exercises

1. In nano, what does Ctrl+O usually do?
2. In Vim, which mode accepts normal typed text into the document?
3. What key returns Vim to Normal mode?
4. What does :wq do?
5. What is the effect of :q!?
6. Why should you practice on a disposable file?
7. What should you do if an unknown file displays binary-looking characters?

### Answers

1. It writes or saves the file.
2. Insert mode.
3. Esc.
4. Saves the file and quits.
5. Quits without saving the current unsaved changes.
6. Editing can modify or overwrite data; a practice file limits consequences.
7. Stop and identify the file type; do not save it as text without understanding the format.

## 9. Hands-on challenge

Create a file named editor-practice.txt in the practice directory. Put a heading and two short notes in it using nano or Vim. Save, exit, then confirm the heading and number of lines with cat and wc.

### Example solution with nano

Run nano editor-practice.txt, type:

~~~text
Linux Editor Practice
I can save a plain-text file.
I will verify my changes.
~~~

Use Ctrl+O, Enter, Ctrl+X, then run cat editor-practice.txt and wc -l editor-practice.txt.

### Example solution with Vim

Run vim editor-practice.txt, press i, type the same three lines, press Esc, type :wq, and press Enter. Then inspect the saved file with cat and wc.

## Key takeaways

- nano exposes common shortcuts on screen.
- Vim separates Normal and Insert modes.
- Save deliberately, exit deliberately, and verify the file afterward.
- :q! discards unsaved edits; use it only intentionally.
- Practice on disposable text files before editing important configuration.

## Further reading

- [GNU nano documentation](https://www.nano-editor.org/docs.php)
- [Vim user manual](https://www.vim.org/docs.php)
- [Vim help pages](https://vimhelp.org/)
