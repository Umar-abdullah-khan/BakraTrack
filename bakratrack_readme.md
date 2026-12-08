# BakraTrack — Goat Farm Management System

**BakraTrack** is a desktop-based Java Swing application built to replace manual paper registers on local goat farms. It helps farmers manage their herd, enforce feeding and sale rules, generate buyer receipts, and persist all records automatically using local text files.

---

## Features

- **Farm Dashboard:** Live overview cards displaying Total Goats, Available for Sale, Goats Sold, and Total Revenue.
- **Manage Goats:**
  - Add new goats with Tag, Breed, Age, Weight, and a **Vaccinated** checkbox.
  - Filter the herd live using **All**, **Available**, and **Sold** radio buttons.
  - **Feed** goats (1–10 kg per meal) with automatic weight gain (+10% of feed) and real-time price updates (`Weight × Rs. 1,500/kg`).
  - **Vaccinate**, **Sell**, and **Remove** goats directly from the table.
- **Automated Farm Rules:** Blocks duplicate tags, invalid numbers, overfeeding (>10 kg), and selling goats that are underage (<12 months) or unvaccinated.
- **Sales & Receipts:** Auto-generates numbered receipts starting from `#1001` with a split-screen sales table and monospaced receipt preview.
- **Permanent File Storage:** Automatically saves and reloads all goats and sales using `goats.txt` and `sales.txt`.

---

## OOP & Java Concepts Demonstrated

- **Hybrid & Multiple Inheritance:** `final class Goat extends Animal implements Careable, Sellable`
- **Abstraction:** Abstract class `Animal` + two interfaces (`Careable`, `Sellable`) with constants
- **Polymorphism:** Method overloading (`Goat.feed()`, `Sale` constructors) and overriding (`calculatePrice()`, `feed()`, `vaccinate()`)
- **Encapsulation:** Private fields with validated constructors, getters/setters, and `protected` weight updates
- **Exception Handling:** Custom checked `InvalidDataException`, `NumberFormatException`, and `IOException` using `try`, `catch`, `finally`, `throw`, and `throws`
- **Advanced Java:** `GoatStatus` enum (`AVAILABLE`, `SOLD`), Generics (`ArrayList<Goat>`, `ArrayList<Sale>`), and Auto-Boxing
- **GUI & Events:** Java Swing (`JFrame`, `JMenuBar`, `CardLayout`, `JTable`, `JCheckBox`, `JRadioButton`, `JSplitPane`) using the Delegation Event Model (`ActionListener`, `ListSelectionListener`)
- **File I/O:** `FileWriter`, `FileReader`, `BufferedWriter`, and `BufferedReader` with `finally` stream cleanup

---

## Project Structure (12 Files)

```text
src/
├── Animal.java               # Abstract parent class
├── Careable.java             # Interface 1 (feed, vaccinate, MAX_FEED)
├── Sellable.java             # Interface 2 (calculatePrice, PRICE_PER_KG)
├── GoatStatus.java           # Enum (AVAILABLE, SOLD)
├── Goat.java                 # Final concrete class
├── Sale.java                 # Sale record & receipt formatter
├── Farmer.java               # Herd/sales manager & File I/O
├── InvalidDataException.java # Custom checked exception
├── BakraTrackApp.java        # Main JFrame, menu bar, sidebar & CardLayout
├── DashboardScreen.java      # Screen 1: Live KPI summary cards
├── GoatsScreen.java          # Screen 2: Add form, filters, table & actions
└── SalesScreen.java          # Screen 3: Sales history & receipt preview
```

---

## How to Run

1. Clone or download the repository.
2. Open the project in **Eclipse IDE** (or any Java IDE with JDK 17+).
3. Run `src/BakraTrackApp.java` as a **Java Application**.

---

## Authors

- **Umar Abdullah Khan**
- **Ahsan Javed**

*Built for Object-Oriented Programming (CSOO-117), Department of Computer Science, NUML Islamabad.*