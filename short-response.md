# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:** A database is a place where you store data in an organized way so you can easily find, update, or delete it later. We use it instead of a JavaScript array because an array only exists while the server is running, so all the data disappears when the server restarts. A database saves everything to disk so the data is always there. It also handles a lot of data way better than an array, which gets slow when it gets big.

---

## Question 2

What is a primary key? Why does every table need one?

**Your answer:** A primary key is a unique id for each row in a table, so no two rows can have the same one. Every table needs one so you always have a way to point to exactly one row when you want to read, update, or delete it. Without it, you could have duplicate rows and no way to tell them apart. It keeps your data clean and easy to work with.

---

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: *"It returns the 5 most recently published fiction books."*

**Your answer:** It grabs the 5 most recently published fiction books from the database.

---

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:** Running `DELETE FROM books` without a `WHERE` clause deletes every single row in the table, not just one. There is no warning or undo, it just wipes everything instantly. This is dangerous because one mistake can destroy all your data permanently. You always need a `WHERE` clause to tell the database exactly which rows to delete.

---

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:** `ORDER BY` controls the order rows come back in, like newest first or alphabetical, while `LIMIT` just controls how many rows you get back. You can use either one on its own. For example you could write `SELECT * FROM books ORDER BY title ASC` to get all books in alphabetical order with no cap, or `SELECT * FROM books LIMIT 5` to get any 5 rows in no particular order. But together they are really useful, like when you want the 5 newest books specifically.