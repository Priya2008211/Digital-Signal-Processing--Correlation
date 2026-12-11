# Digital-Signal-Processing--Correlation
## AIM:
To generate discrete auto correlation and cross correlation of signals using MATLAB.
## APPARATUS REQUIRED:
MATLAB R2012.
## ALGORITHM:
Step 1: Open matlab. Write the program.

Step 2: Read the input sequence 1 and input sequence 2 sequence.

Step 3: Perform auto correlation and cross correlation for both the sequences. 

Step 4: Plot the output sequence with x-label and y-label with suitable title.

Step 5: Terminate the program.


## PROGRAM: 

clc;

clear all;

close all;

% INPUT SIGNAL-1

a = input('enter the starting x(n): ');

x = input('Enter the x(n) sequence: ');

n = a : 1 : length(x) + a - 1;

figure(1)

stem(n, x)

xlabel('Time')

ylabel('Amplitude')

title('Input Signal-1')

% INPUT SIGNAL-2

b = input('enter the starting y(n): ');

y = input('Enter the y(n) sequence: ');

m = input('enter the ending y(n): ');

n1 = b : 1 : length(y) + b - 1;

figure(2)

stem(n1, y)

xlabel('Time')

ylabel('Amplitude')

title('Input Signal-2')

% DISCRETE AUTO CORRELATED SIGNAL

out1 = xcorr(x, x);

n2 = a - m : 1 : length(out1) + a - m - 1;

figure(3)

stem(n2, out1)

xlabel('Time')

ylabel('Amplitude')

title('Discrete auto correlated waveform')

% DISCRETE CROSS CORRELATED SIGNAL

Out2 = xcorr(x,y);

n3 = a - m : 1 : length(Out2) + a - m - 1;

figure(4)

stem(n3,Out2)

xlabel('Time')

ylabel('Amplitude')

title('Discrete cross correlated waveform')

## OUTPUT:
<img width="1747" height="868" alt="Screenshot 2026-12-02 102757" src="https://github.com/user-attachments/assets/c7289a34-997c-4357-857e-dd33159fa6ef" />
<img width="1693" height="862" alt="Screenshot 2026-12-02 102740" src="https://github.com/user-attachments/assets/f9067c75-4544-42ea-9bb4-9bfe57462641" />
<img width="1898" height="891" alt="Screenshot 2026-12-02 102702" src="https://github.com/user-attachments/assets/1beba958-0d25-4e16-8e78-7b8506ffca1b" />

## RESULT:
<img width="1600" height="1085" alt="WhatsApp Image 2026-12-11 at 10 28 53 PM" src="https://github.com/user-attachments/assets/92cd0849-78f4-4103-8df3-42216fdb254c" />


