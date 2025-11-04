DSB-SC-AM MODULATOR 

AIM:

To write a program to perform DSBSC modulation and study its spectral characteristics

EQUIPMENTS REQUIRED

• Computer with i3 Processor 

Note: Keep all the switch faults in off position

Algorithm:

Define Parameters:
• Fs: Sampling frequency.
• T: Duration of the signal.
• Fc: Carrier frequency.
• Fm: Frequency of the message signal. 
• Amplitude: Maximum amplitude of the message signal.
Generate Signals: 
• Message Signal: A sinusoidal signal that will be modulated.
• Carrier Signal: A high-frequency sinusoidal signal used for modulation.
DSBSC Modulation: • Modulated Signal: Multiply the message signal by the carrier signal to produce the DSBSC signal.
DSBSC Demodulation: • Multiplication: Multiply the modulated signal by the carrier signal to get the product of the message signal with itself (i.e., the original message signal plus high-frequency components). 
• Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high- frequency components and recover the original message signal.
Visualization: Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal after demodulation. PROCEDURE
• Refer Algorithms and write code for the experiment. 
• Open SCILAB in System 
• Type your code in New Editor • Save the file

• Execute the code 
• If any Error, correct it in code and execute again 
• Verify the generated waveform using Tabulation and Model Waveform

Model Waveform
<img width="703" height="679" alt="image" src="https://github.com/user-attachments/assets/0163ece3-e8ad-45fb-9bb1-74ac4fe4d695" />

Program:

<img width="846" height="437" alt="image" src="https://github.com/user-attachments/assets/baf1af6f-e95c-49a9-878a-76a024ad574f" />

Output Graph

<img width="575" height="413" alt="image" src="https://github.com/user-attachments/assets/01973db9-49e5-424d-8d4a-8e664c658177" />

Tablular Column

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/8184ee6b-041b-4d21-b725-7ac8e13a647c" />


Result

Thus the DSB-SC-AM Modulation and Demodulation is generated.
