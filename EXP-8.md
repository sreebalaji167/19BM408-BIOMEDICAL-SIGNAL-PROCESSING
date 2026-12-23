# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/6150f5e5-e3d6-49dd-8229-c1cc6e1a8271" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/59edc13a-146f-435d-9e27-24958e449dbe" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/6a2e7ff0-0543-49c7-a7e8-8c8a633ecca0" />

# RESULT :
The FIR filter was designed using Hamming window .

