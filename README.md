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
~~~

clc; % clear screen
clear all; % clear screen
close all; % close all figure windows

% INPUT SIGNAL-1
a=input('enter the starting x(n)');
x=input('Enter the x(n) sequence');
n=a:1:length(x)+a-1;

figure(1)
stem(n,x)
xlabel('Time')
ylabel('Amplitude')
title('Input Signal-1')

% INPUT SIGNAL 2
b=input('enter the starting y(n)');
y=input('Enter the y(n) sequence');
m=input('enter the ending y(n)');
n1=b:1:length(y)+b-1;

figure(2)
stem(n1,y)
xlabel('Time')
ylabel('Amplitude')
title('Input signal-2')

% DISCRETE AUTO CORRELATED SIGNAL
out1=xcorr(x,x)
n2=a-m:1:length(out1)+a-m-1;

figure(3)
stem(n2,out1)
xlabel('Time')
ylabel('Amplitude')
title('Discrete auto correlated waveform')

% DISCRETE CROSS CORRELATED SIGNAL
% DISCRETE CROSS CORRELATED SIGNAL
Out2=conv(x,fliplr(y));

n3=a-m:1:a-m+length(Out2)-1;

figure(4)
stem(n3,Out2)
xlabel('Time')
ylabel('Amplitude')
title('Discrete cross correlated waveform')

~~~

## OUTPUT:
~~~
<img width="695" height="625" alt="image" src="https://github.com/user-attachments/assets/465426d5-c4ab-44e5-ab5f-7c7bcfe8f27e" />

<img width="700" height="625" alt="image" src="https://github.com/user-attachments/assets/628f78b9-9de0-42ed-8971-be1e60d12ac9" />

<img width="697" height="620" alt="image" src="https://github.com/user-attachments/assets/7bf7f294-df50-4610-99c7-8aa2fb841527" />

<img width="693" height="621" alt="image" src="https://github.com/user-attachments/assets/2724b602-b892-4344-8025-5bb7ddaa26cd" />
~~~
## RESULT:
<img width="1280" height="505" alt="image" src="https://github.com/user-attachments/assets/2793a9fd-ac3a-4dbb-9423-791b6e560ff6" />

