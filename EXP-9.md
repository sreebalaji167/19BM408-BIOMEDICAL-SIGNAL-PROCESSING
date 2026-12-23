# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/1f769651-5cbe-4103-bb8d-ba0cc64d2f1f" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/b7840b25-81fa-41c6-af50-cbd3ecde89aa" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/31b59aab-36a0-4734-ab2a-8dc2c4ad3525" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/f9c79856-74c0-4384-b991-da14dd600ab5" />

# RESULT :
The FIR filter was designed using Hanning window.
