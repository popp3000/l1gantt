# Excel Level 2 Gantt Chart Template

A clean, lightweight and ready-to-use Gantt chart template in Excel for your basic project management needs. If you are looking for a quick visual timeline everybody can handle. 

![L2-Schedule Screenshot](images/L2-Schedule-Screenshot.png)

## Key Features

* **Smart Dependencies:** Tasks are dynamically linked to their predecessor (the row above) using project start date, durations and dependency type. 
* **Automatic Timeline Generation:** Progress bars and calendar days are generated instantly as you type. 
* **100% Macro-Free (No VBA):** Built entirely using standard Excel formulas and conditional cormatting. Works flawless on many collaboration platforms. 

## Usage

The fields highlighted in blue can be edited.
1. Enter project name, number and schedule type in sheet *Info*
2. Enter status, date, work package, project start, duration and dependency in sheet *Gantt Chart*
3. Create additional rows by copying and pasting. 

### Column F

This is where the main calculation is located. For example cell F11: 

```excel
=IF(D11="","",IF(D11="SS",F10,DATE(YEAR(G10),MONTH(G10)+1+E11,1)))
```

The formula calculates the start date of a task based on its dependency and start lag.

### Dependencies

- If no dependency is specified, the gantt chart remains empty. 
- If the dependency is SS (Start-to-Start), the task starts at the same date as the predecessor.
- If the dependency is FS (Finish-to-Start), the task starts on the first day of the month after the predecessor's finish, adjusted by the specified lag in months.

## Additional information on working with the chart

- The smallest unit of representation on the gantt chart is 1 month.
- The red line indicates the actual date. 
- The start lag (column E) can be left empty.
- The fields highlighted in white are locked - *to make shure that fields containing formulas are not overwritten by mistake.* 
- To rework the sheet, lock can be lifted, no password is required.

## License

This project is licensed under the **MIT License**. This means you are free to use, modify, share, and even use this template for commercial purposes. A brief credit back to this repository is appreciated but not required.

