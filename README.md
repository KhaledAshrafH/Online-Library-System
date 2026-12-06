<div align="center">

<img src="assets/Online-Library-System-cover-rounded.png" alt="Online Library System cover" width="100%" />

# Online Library System

**C++ object-oriented library manager in two versions: Book and User classes with operator overloading and ratings, then a menu-driven app with dynamic book and user lists.**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge" alt="Visual Studio" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/online-library-system"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Online-Library-System/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Online Library System** is a console library manager written in C++ in December 2021. It comes as two university assignments that build on each other:

| Version | Folder | What it adds |
|---|---|---|
| **V1.0** | `Assignment_1(Library)` | The `Book` and `User` classes: constructors, getters and setters, **operator overloading**, static ID counters and **book ratings**, exercised by a short scripted demo |
| **V2.0** | `Asignment_2F` | A **menu-driven app** with `BookList` and `UserList` containers: add, search, update, delete and rate books, find the top-rated book, list a user's books, and copy the whole list |

<sub>`equals`, `print`, `read` and `at` stand for the overloaded `==`, `<<`, `>>` and `[]` operators.</sub>

```mermaid
classDiagram
    class User {
        -name, age, id, email, password
        +equals()  print()  read()
        +static count
    }
    class Book {
        -title, isbn, id, category
        -averageRating
        -author : User
        +rateBook(int)
        +equals()  print()  read()
    }
    class BookList {
        -Book* books
        -capacity
        +addBook()  deleteBook()
        +searchBook(name | id)
        +getTheHighestRatedBook()
        +getBooksForUser(User)
        +at(position)
    }
    class UserList {
        -User* users
        -capacity
        +addUser()  deleteUser(name | id)
        +searchUser(name | id)
    }
    Book --> User : author
    BookList o-- Book
    UserList o-- User
```

## ✨ Features (V2 menus)

| Menu | Options |
|---|---|
| **Users** | Create a user (name, age, email, password) · search by name or ID · delete · display all |
| **Books** | Create a book (title, ISBN, category) and optionally assign an author by user ID · search by name or ID, then update the author, name or category, delete or rate it · display all · highest-rated book · all books of a user · copy the list |

## 🖥️ Example (V1 demo)

The V1 demo reads two users and two books, makes the first user the author of the first book and rates it. This is real output from running it:

```text
Let's assign an author for the first book,set the first user as an a user
Let's rate the first book with 3 and 4 ratings and print the book info

============Book 1 Info============
Title : Clean_Code | ISBN : 9780132350884 | Id : 1 | Category : Software | Avg Rating : 3.5
===========================================

============User 1 Info============
Name : Ahmed | Age : 21 | Id : 1 | Email : ahmed@mail.com
===========================================

Let's add a new rating for b1 with 5 and print the book info

============Book 1 Info============
Title : Clean_Code | ISBN : 9780132350884 | Id : 1 | Category : Software | Avg Rating : 4
===========================================
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C++ (standard library only) |
| **OOP** | Classes and encapsulation, Operator overloading (`==`, `<<`, `>>`, `[]`), Copy constructors, Static ID counters, Dynamic arrays (`new[]` / `delete[]`) |
| **Build** | Visual Studio 2017 solutions (`.sln`), or a single `g++` command |

## 📁 Project Structure

```text
Online-Library-System
├── Online-Library-System-V1.0/
│   ├── Assignment_1(Library).sln
│   └── Assignment_1(Library)/   # Book.h/.cpp, User.h/.cpp, Source1.cpp (scripted demo)
├── Online-Library-System-V2.0/
│   ├── Asignment_2F.sln
│   └── Asignment_2F/            # Book, User, BookList, UserList, main.cpp (menus)
└── .github/workflows/c-cpp.yml  # runs ./configure and make (neither exists)
```

> [!NOTE]
> Each version folder also commits Visual Studio's `.vs/` IntelliSense cache and its `Debug/` build output. These are 69 of the 96 tracked files and about **650 MB** of the checkout, so a clone takes a while.

## 🚀 Getting Started

Open either `.sln` file in **Visual Studio** and press **F5**, or build with g++:

```bash
git clone https://github.com/KhaledAshrafH/Online-Library-System.git
cd Online-Library-System
```

**V2 (menus):**

```bash
cd Online-Library-System-V2.0/Asignment_2F
g++ -std=c++14 *.cpp -o library
./library
```

**V1 (demo)**, then type two users (`Name Age Email Password`) and two books (`Title ISBN Category`):

```bash
cd "Online-Library-System-V1.0/Assignment_1(Library)"
g++ -std=c++14 Book.cpp User.cpp Source1.cpp -o library-v1
./library-v1
```

> [!TIP]
> In V2, create the users **first** (Users menu), go back, and then open the Books menu. A book can only get an author whose user already exists.

## 👥 Team

- Khaled Ashraf Hanafy ([@KhaledAshrafH](https://github.com/KhaledAshrafH))
- Ahmed Sayed Hassan ([@AhmedSayed117](https://github.com/AhmedSayed117))

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
