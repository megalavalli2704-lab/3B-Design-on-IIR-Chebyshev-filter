# IIR-FILTER-DESIGN

# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV IIR FILTER USING BILINEAR TRANSFORMATION

# AIM: 

# To a design of low pass Chebyshev IIR filter using Bilinear Transformation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
    clc ; 
    close ; 
    wp=input('Enter the pass band frequency (Radians )= ' ); 
    ws=input('Enter the stop band frequency (Radians )= ' ); 
    alphap=input( ' Enter the pass band attenuation (dB)=' ); 
    alphas=input( ' Enter the stop band attenuation(dB)=' ); 
    T=input('Enter the Value of sampling Time='); 
    //Pre warping- Bilinear Transformation 
    omegap=(2/T)*tan(wp/2); 
    disp(omegap,'omegap='); 
    omegas=(2/T)*tan(ws/2); 
    disp(omegas,'omegas='); 
    //Order of the filter 
    N=acosh(sqrt(((10^(0.1*alphas))-1)/((10^(0.1*alphap))-1)))/(acosh(omegas/omegap)); 
    disp(N,'N='); 
    N=ceil(N); 
    disp(N,'Round off value of N='); 
    //Cut off frequency 
    omegac=omegap/(((10^(0.1*alphap)) -1)^(1/(2* N))); 
    disp(omegac,'omegac='); 
    Epsilon = sqrt ((10^(0.1*alphap))-1); 
    disp(Epsilon,'Epsilon='); 
    [pols ,gn] = zpch1(N, Epsilon,omegap ); 
    disp(gn,'Gain'); 
    disp(pols,'Poles'); 
    hs=poly(gn,'s','coeff')/real(poly(pols,'s')); 
    disp(hs,'Analog Low pass Chebyshev Filter Transfer function'); 
    z=poly(0,'z');//Defining variable z 
    Hz=horner(hs,(2/ T)*((z -1)/(z+1)))// Bilinear Transformation 
    disp(Hz,'Digital LPF Transfer function H(Z)='); 
    HW=frmag(Hz,512); // Frequency response 
    w=0:%pi/511:%pi ; 
    plot(w/%pi,abs(HW)); 
    xlabel(' Normalized Digital Frequency w'); 
    ylabel('Magnitude '); 
    title(' Frequency Response of Chebyshev IIR LPF');

# CALCULATION:
<img width="864" height="1523" alt="WhatsApp Image 2026-12-08 at 9 42 30 PM" src="https://github.com/user-attachments/assets/f5825f39-6879-4897-8da6-9a85e97d0f25" />

<img width="837" height="1436" alt="WhatsApp Image 2026-12-08 at 9 42 31 PM" src="https://github.com/user-attachments/assets/cd17574f-dcd2-4f2f-8873-740ba4d01626" />
<img width="864" height="1492" alt="WhatsApp Image 2026-12-08 at 9 42 32 PM" src="https://github.com/user-attachments/assets/e65b4da9-bab7-4a51-a646-5324c59e56a2" />

<img width="864" height="1389" alt="WhatsApp Image 2026-12-08 at 9 42 32 PM (1)" src="https://github.com/user-attachments/assets/49b923eb-5905-47c4-9d71-61444c041b01" />
<img width="864" height="1585" alt="WhatsApp Image 2026-12-08 at 9 42 33 PM" src="https://github.com/user-attachments/assets/32341cfe-8cf9-4297-ba36-b3d45251435e" />

<img width="864" height="1585" alt="WhatsApp Image 2026-12-08 at 9 42 33 PM" src="https://github.com/user-attachments/assets/f01d17ff-0187-4f2d-bf16-0cd6b29424b6" />

# OUTPUT: 

<img width="864" height="1543" alt="WhatsApp Image 2026-12-08 at 9 42 34 PM" src="https://github.com/user-attachments/assets/3db7306a-b2b1-441a-ae3c-6833ee40d10b" />


# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
