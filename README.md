# Simple Excel Gantt Chart Template (Level 2)

A clean, lightweight and ready-to-use Gantt chart template in Excel for your project management needs. If you are looking for a quick visual timeline everybody can handle. 

![L2-Schedule Screenshot](L2-Schedule-Screenshot.png)

## Key Features

* **Smart Dependencies:** Tasks are dynamically linked to their predecessor (the row above) using start dates and durations.
* **Automatic Timeline Generation:** Progress bars and calendar days are generated instantly as you type.
* **100% Macro-Free (No VBA):** Built entirely using standard Excel formulas and Conditional Formatting. No security warnings, no risk.


## Requirements

* **Software:** Microsoft Excel (recommended). 
* *Note on Google Sheets / LibreOffice:* While you can import the file, complex conditional formatting rules might shift or require minor adjustments.

## Usage

1. **Download the File:** Click the green **Code** button at the top right and select **Download ZIP**, or download the `.xlsx` file directly from this repository.
2. **Set Up Your Project:** Enter your project name and the global start date in the designated header fields.
3. **Add Your Tasks:** Type in your task names, start dates, and duration (or end dates).
4. **Update Progress:** Change the completion percentage (`%`) to visually track your progress directly on the timeline.

## Structure

tba: Explanation of structure and used formulas. 

### Info Sheet
Input project name and number. Hints.
Tooltips: …

Work packages: Name Work packages
Duration: Duration in months
Dep.: Dependencies FS and SS + formula
Start lag: months
Project start: defines schedule start and timeline
Current date: red line
Horizontal lines: defined by formula…
Gantt chart formula

### Important Note on Formulas

To keep the automation working perfectly, please do not overwrite fields that contain formulas (usually marked with a gray background or visible in the Excel formula bar). Only edit the white input cells meant for tasks, dates, and percentages.

## License

This project is licensed under the **MIT License**. This means you are free to use, modify, share, and even use this template for commercial purposes. A brief credit back to this repository is appreciated but not required.

