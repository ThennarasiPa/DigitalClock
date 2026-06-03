Digital Clock in C

Project Description

This project is a simple digital clock implemented in the C programming language. It displays the current system time in hours, minutes, and seconds format, updating every second.

This project is designed for beginners to understand the use of time functions, loops, and real-time updates in C.


Features

- Displays real-time system clock
- Updates automatically every second
- Simple and easy-to-understand implementation
- Uses standard C libraries


Technologies Used

- Language: C
- Libraries:
  - stdio.h
  - time.h
  - unistd.h (or windows.h depending on the system)


Project Structure

DigitalClock/
│── Digital clock.c
│── README.md



How to Run the Program

Step 1: Compile the code

gcc "Digital clock.c" -o clock

Step 2: Run the program

./clock


Sample Output

Current Time: 14:35:20
Current Time: 14:35:21
Current Time: 14:35:22


Concepts Used

- Time handling using time() and localtime()
- Infinite loops (while loop)
- Delay functions
- Output formatting


Learning Outcome

- Understanding real-time applications in C
- Working with system time
- Improving logical thinking and programming skills


Future Improvements

- Add support for 12-hour and 24-hour formats
- Implement an alarm feature
- Enhance user interface


Author

ThennarasiPa


Support

If you find this project useful, consider giving it a star on GitHub.
