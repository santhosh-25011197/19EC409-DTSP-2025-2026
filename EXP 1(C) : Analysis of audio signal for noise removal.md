# EXP 1(C) : Analysis of audio signal for noise removal

# AIM: 

# To analyse an audio signal and remove noise

# APPARATUS REQUIRED:  
PC installed with SCILAB. 

# PROGRAM: 
```

clc;
clear;
close;

// AUDIO SIGNAL NOISE REMOVAL

// Read noisy audio
[sig, Fs] = wavread("noisy_audio.wav");

// Convert stereo into mono
if size(sig,2) == 2 then
    sig = (sig(:,1) + sig(:,2))/2;
end

// Calculate samples
L = length(sig);
time = (0:L-1)/Fs;

// FFT of noisy signal
F = fft(sig);
freq = (0:L-1)*Fs/L;

half = floor(L/2);
freq1 = freq(1:half);
spectrum1 = abs(F(1:half));

// Design low-pass filter
cutoff = 2500;
filter = zeros(L,1);

for i = 1:L
    if freq(i) <= cutoff | freq(i) >= Fs-cutoff then
        filter(i) = 1;
    else
        filter(i) = 0;
    end
end

// Apply low-pass filter
filtered_fft = F .* filter;

// Obtain filtered signal
output = real(ifft(filtered_fft));

// Normalize output
output = output / max(abs(output));

// FFT of filtered signal
F2 = fft(output);
spectrum2 = abs(F2(1:half));

// Plot waveforms
scf(1);
clf();

subplot(3,1,1);
plot(time,sig);
xtitle("Noisy Input Audio Signal","Time (seconds)","Amplitude");
xgrid();

subplot(3,1,2);
plot(freq1,spectrum1);
xtitle("Spectrum Before Noise Removal","Frequency (Hz)","Magnitude");
xgrid();

subplot(3,1,3);
plot(freq1,spectrum2);
xtitle("Spectrum After Noise Removal","Frequency (Hz)","Magnitude");
xgrid();

// Save filtered audio
wavwrite(output,Fs,"clean_audio.wav");

disp("Audio Noise Removal Completed Successfully");
disp("Output saved as clean_audio.wav");
```

// DISCRETE FOURIER TRANSFORM 

# OUTPUT:

<img width="560" height="420" alt="image" src="https://github.com/user-attachments/assets/08fb2a78-50bb-4773-b9b2-be24570d44b1" />


# RESULT: 

Thus, the analysis of the audio signal for noise removal was successfully performed using Scilab. The noisy audio signal was analysed using FFT, unwanted high-frequency components were reduced using a low-pass filter, and the filtered audio signal was reconstructed and saved successfully.
