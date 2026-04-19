# 📝 To-Do List App

A simple and interactive To-Do List web application built using **HTML and JavaScript**.
Users can add tasks and delete them dynamically without reloading the page.

---

## 🚀 Features

* ➕ Add new tasks
* ❌ Delete tasks
* ⚡ Instant UI updates
* 🧠 Uses Event Delegation for efficient handling

---

## 📂 Project Structure

```
project-folder/
│── index.html
│── app.js
```

---

## 📌 How It Works

### 1. Add Task

* Enter a task in the input field
* Click the **"add task"** button
* A new list item (`<li>`) is created dynamically
* A delete button is also added to the task

### 2. Delete Task

* Click the **delete button** next to a task
* The task is removed from the list
* Uses **event delegation** on `<ul>`

---

## 💻 Code Explanation

### Add Task

```javascript
let btn = document.querySelector("button");
let ul = document.querySelector("ul");
let inp = document.querySelector("input");

btn.addEventListener("click", function() {
    let item = document.createElement("li");
    item.innerText = inp.value;

    let delBtn = document.createElement("button");
    delBtn.innerText = "delete";
    delBtn.classList.add("delete");

    item.appendChild(delBtn);
    ul.appendChild(item);

    inp.value = "";
});
```

---

### Delete Task (Event Delegation)

```javascript
ul.addEventListener("click", function(event) {
    if (event.target.nodeName === "BUTTON") {
        let listItem = event.target.parentElement;
        listItem.remove();
    }
});
```

---

## ⚠️ Important Fix

Incorrect:

```javascript
if (event.target.nodeName = "BUTTON")
```

Correct:

```javascript
if (event.target.nodeName === "BUTTON")
```

---

## 🛠️ Technologies Used

* HTML5
* JavaScript (DOM Manipulation)

---

## 🎯 Future Improvements

* ✔ Save tasks using localStorage
* ✔ Add edit functionality
* ✔ Mark tasks as completed
* ✔ Improve UI with CSS

---

## 📌 Conclusion

This project helps you understand:

* DOM manipulation
* Event handling
* Event delegation
* Dynamic content creation

---
