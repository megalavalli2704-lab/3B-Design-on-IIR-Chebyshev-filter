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
<img width="1600" height="1257" alt="25a5662b-29b3-4230-b2fa-8ecd6935462d" src="https://github.com/user-attachments/assets/8de67d46-6c68-46c5-a3dc-b900a25191c7" />
<img width="1036" height="1525" alt="2509f3fc-380e-4a18-9111-52f193d1fe27" src="https://github.com/user-attachments/assets/60c6c260-450e-4612-9db2-54c3fa267adf" />
<img width="924" height="1599" alt="8be4fe2d-9afd-40f0-807a-63e806d04b51" src="https://github.com/user-attachments/assets/66ebfdc2-c679-42e0-9ab3-5e3090e82dad" />
<img width="942" height="1563" alt="2d63fa13-9afa-4ed8-b131-c612f04e8510" src="https://github.com/user-attachments/assets/ac885da8-ec4b-48fc-a830-e1fdebca70f6" />
<img width="899" height="1599" alt="233d52d4-6d69-4ce8-9e91-b234c0606abe" src="https://github.com/user-attachments/assets/1ce06f1d-12dc-45a2-807c-1d8fa592b098" />
<img width="1600" height="857" alt="e1b420c0-7fea-4dac-9b99-7d463120ad49" src="https://github.com/user-attachments/assets/b9e52942-ff58-4526-9b9c-70f595abfdfb" />



# OUTPUT: 
<img width="1599" height="841" alt="53e62bc7-883e-4e35-bee0-a99e4142dd7e" src="https://github.com/user-attachments/assets/7ddde594-7f1d-4341-bd11-ebf1bb679733" />


# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
