# Excel Level 2 Gantt Chart Template

A clean, lightweight, and ready-to-use Gantt chart template in Excel for basic project management needs. Ideal if you are looking for a simple visual timeline that anyone can use.

---

![L2-Schedule Screenshot](images/L2-Schedule-Screenshot.png)

---

## Key Features

* **Smart Dependencies:** Tasks are dynamically linked to their predecessor (the row above) using the project start date, task duration, and dependency type.
* **Automatic Timeline Generation:** Progress bars and calendar periods are generated instantly as you enter data.
* **100% Macro-Free (No VBA):** Built entirely with standard Excel formulas and conditional formatting. Works seamlessly on most collaboration platforms.

---

## Usage

The fields highlighted in blue are editable.
 
1. Enter the project name, project number, and schedule type in the **Info** sheet.
2. Enter the status, date, work package, project start date, duration, and dependency in the **Gantt Chart** sheet.
3. Create additional rows by copying and pasting existing rows.
 
### Column F

This column contains the main scheduling calculation. Example from cell **F11**:
 
```excel
=IF(D11="","",IF(D11="SS",F10,DATE(YEAR(G10),MONTH(G10)+1+E11,1)))
```

The formula calculates the start date of a task based on its dependency type and start lag.

### Dependencies

- If no dependency is specified, the Gantt chart remains empty.
- If the dependency is **SS (Start-to-Start)**, the task starts on the same date as its predecessor.
- If the dependency is **FS (Finish-to-Start)**, the task starts on the first day of the month following the predecessor's finish date, adjusted by the specified lag in months.

---

## Additional Information

- The smallest time unit displayed in the Gantt chart is **one month**.
- The red line indicates the **current date**.
- The start lag (Column E) may be left blank.
- Fields highlighted in white are locked to prevent accidental overwriting of formulas.
- Sheet protection can be removed at any time. No password is required.
- The template is available in two language versions
  - English: L2-Schedule_EN.xlsx
  - German: L2-Schedule_DE.xlsx

---

## License

This project is licensed under the **MIT License**. You are free to use, modify, distribute, and use this template for commercial purposes. Attribution to this repository is appreciated but not required.
