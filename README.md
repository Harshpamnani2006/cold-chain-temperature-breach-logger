# cold-chain-temperature-breach-logger
Cold Chain Temperature Breach Logger

Project Description

This is a simple C++ project used to record the temperature of refrigerated trucks and find temperature breaches.

Features

- Add temperature readings.
- Store readings in "temps.txt".
- Check temperature breaches.
- Show breach reports.
- Check door state (Open/Closed).

Temperature Range

- Minimum: -5°C
- Maximum: 8°C
- Below -5°C or above 8°C is considered a breach.

Input Example

Enter time: 10:00
Enter temperature: 12
Enter door state: Open

Output Example

Temperature Breach Report

Time: 10:00
Temperature: 12
Door: Open

Total Breaches: 1

Concepts Used

- Structures
- Classes and Objects
- File Handling
- Arrays
- Exception-like input validation
- Loops and Switch Case

Header Files

- iostream
- fstream
- string

How to Run

Compile:

g++ main.cpp -o main

Run:

.\main.exe

Files

- "main.cpp" – Main source code.
- "temps.txt" – Stores temperature readings.

Note: The current version identifies breaches but does not calculate their actual duration.
