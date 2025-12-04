# AM-using-Python
# Aim
To implement and analyze amplitude modulation (AM) using Python's NumPy and Matplotlib libraries.

# Apparatus Required
Software: Python with NumPy and Matplotlib libraries Hardware: Personal Computer Theory Amplitude Modulation (AM) is a technique used in electronic communication, primarily for transmitting information via a radio carrier wave. The general form of an FM signal is:

# Algorithm
Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation. Generate Time Axis: Create a time vector for the signal duration. Generate Message Signal: Define the message signal as a cosine wave. Compute the Integral of the Message Signal: Calculate the integral of the message signal over time. Generate AM Signal: Apply the AM modulation formula to obtain the modulated signal. Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.

# Program
Am = 5.2;
Fm = 423;
Ac = 10.4;
Fs = 42300;
Fc = 4230;
t = 0:1/Fs:2/Fm;
m = Am * cos(2 * %pi * Fm * t);
subplot(3,1,1)
plot(t, m);
c = Ac * cos(2 * %pi * Fc * t);
subplot(3,1,2)
plot(t, c);
s1 = (Ac + m) .* cos(2 * %pi * Fc * t);
s2 = (Ac - m) .* cos(2 * %pi * Fc * t);
s  = s1 - s2;
subplot(3,1,3)
plot(t, s);

# Output waveform
<img width="1918" height="1140" alt="image" src="https://github.com/user-attachments/assets/558b3cd9-fbef-49ac-bcd5-992d979bc8e1" />


# Tabular Column
![WhatsApp Image 2025-12-04 at 13 35 54_bd81d851](https://github.com/user-attachments/assets/d84e148b-8ca3-4644-9ab7-66a23718cb40)


# RESULT
The message signal, carrier signal, and amplitude modulated (AM) signal will be displayed in separate plots. The modulated signal will show amplitude variations corresponding to the amplitude of the message signal.
