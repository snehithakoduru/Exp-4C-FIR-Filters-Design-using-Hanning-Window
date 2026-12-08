# Design-of-FIR-Filters-using-Hanning-window
#          DESIGN OF FIR DIGITAL FILTERS USING HANNING WINDOW
# AIM: 
          
  To generate design of FIR digital filters using HANNING window using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
LPF
```
clc; clear; close;

// ===================================================== // FIR LOW PASS FILTER USING HANNING WINDOW // Without symmetry condition // =====================================================

// Input N = evstr(input("Enter number of samples N: ", "string"));

wc_pi = evstr(input("Enter cutoff frequency (Wc/pi): ", "string"));

// Convert cutoff frequency Wc = wc_pi * %pi;

// Sample index n = 0:N-1;

// Initialize hd = zeros(1,N);

// ===================================================== // IDEAL LOW PASS FILTER // =====================================================

alpha = (N-1)/2;

for k = 1:N

x = n(k) - alpha;

if x == 0 then
    hd(k) = Wc/%pi;
else
    hd(k) = sin(Wc*x) / (%pi*x);
end
end

// ===================================================== // HANNING WINDOW // =====================================================

w = 0.5 - 0.5cos(2%pi*n/(N-1));

// ===================================================== // FIR FILTER COEFFICIENTS // =====================================================

h = hd .* w;

// ===================================================== // DISPLAY // =====================================================

disp("Sample index n:"); disp(n);

disp("Ideal impulse response hd(n):"); disp(hd);

disp("Hanning Window w(n):"); disp(w);

disp("FIR LOW PASS FILTER COEFFICIENTS:"); disp(h);

// ===================================================== // IMPULSE RESPONSE // =====================================================

subplot(2,1,1); plot2d3(n,h); xlabel("n"); ylabel("h(n)"); title("FIR Low Pass Filter - Hanning Window");

// ===================================================== // FREQUENCY RESPONSE // =====================================================

M = 500; omega = linspace(0,%pi,M); H = zeros(1,M);

for k = 1:M for m = 1:N H(k) = H(k) + h(m)exp(-%iomega(k)*(n(m)-alpha)); end end

// ===================================================== // MAGNITUDE RESPONSE // =====================================================

subplot(2,1,2); plot(omega,abs(H)); xlabel("Frequency (rad/sample)"); ylabel("Magnitude"); title("FIR Low Pass Filter - Frequency Response"); xgrid();
```
HPF
```
clc; clear; close;

// ===================================================== // FIR HIGH PASS FILTER USING HANNING WINDOW // Without symmetry condition // =====================================================

// Input N = evstr(input("Enter number of samples N: ", "string"));

wc_pi = evstr(input("Enter cutoff frequency (Wc/pi): ", "string"));

// Convert cutoff frequency Wc = wc_pi * %pi;

// Sample index n = 0:N-1;

// Center value alpha = (N-1)/2;

// Initialize hd = zeros(1,N);

// ===================================================== // IDEAL HIGH PASS FILTER // =====================================================

for k = 1:N

x = n(k) - alpha;

if x == 0 then
    hd(k) = 1 - Wc/%pi;
else
    hd(k) = -sin(Wc*x) / (%pi*x);
end
end

// ===================================================== // HANNING WINDOW // =====================================================

w = 0.5 - 0.5cos(2%pi*n/(N-1));

// FIR coefficients h = hd .* w;

// ===================================================== // DISPLAY // =====================================================

disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hanning Window w(n):");
disp(w);

disp("FIR HIGH PASS FILTER COEFFICIENTS:");
disp(h);

// ===================================================== // IMPULSE RESPONSE // =====================================================

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR High Pass Filter - Hanning Window");

// ===================================================== // FREQUENCY RESPONSE // =====================================================

M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M for m = 1:N H(k) = H(k) + h(m)exp(-%iomega(k)*(n(m)-alpha));
end
end

subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
 ylabel("Magnitude");
title("FIR High Pass Filter - Frequency Response");
xgrid();
```
BPF
```
clc; clear; close;

// FIR BAND PASS FILTER USING HANNING WINDOW

// Input N = evstr(input("Enter number of samples N: ", "string")); wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string")); wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// Convert cutoff frequencies to radians Wc1 = wc1_pi * %pi; Wc2 = wc2_pi * %pi;

// Sample index n = 0:N-1;

// Alpha alpha = (N-1)/2;

// Initialize ideal impulse response hd = zeros(1,N);

// Ideal Band Pass Filter for k = 1:N

x = n(k) - alpha;

if x == 0 then
    hd(k) = (Wc2-Wc1)/%pi;
else
    hd(k) = (sin(Wc2*x)-sin(Wc1*x)) / (%pi*x);
end
end

// Hanning Window w = 0.5 - 0.5cos(2%pi*n/(N-1));

// FIR coefficients h = hd .* w;

// Display results disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hanning Window w(n):");
disp(w);

disp("FIR BAND PASS FILTER COEFFICIENTS:"); disp(h);

// Impulse response subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Pass Filter - Hanning Window");

// Frequency response M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M for m = 1:N H(k) = H(k) + h(m)exp(-%iomega(k)*n(m));
          end
end

subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("Frequency Response - Hanning Window");
```
BSP
```
clc; clear; close;

// ===================================================== // FIR BAND STOP FILTER USING HANNING WINDOW // Without symmetry condition // =====================================================

// Input N = evstr(input("Enter number of samples N: ", "string"));

wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string"));

wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// Convert cutoff frequencies Wc1 = wc1_pi * %pi; Wc2 = wc2_pi * %pi;

// Sample index n = 0:N-1;

// Center value alpha = (N-1)/2;

// Initialize hd = zeros(1,N);

// ===================================================== // IDEAL BAND STOP FILTER // =====================================================

for k = 1:N

x = n(k) - alpha;

if x == 0 then
    hd(k) = 1 - (Wc2-Wc1)/%pi;
else
    hd(k) = (sin(Wc1*x)-sin(Wc2*x)) / (%pi*x);
end
end

// ===================================================== // HANNING WINDOW // =====================================================

w = 0.5 - 0.5cos(2%pi*n/(N-1));

// FIR coefficients h = hd .* w;

// ===================================================== // DISPLAY // =====================================================

disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hanning Window w(n):");
disp(w);

disp("FIR BAND STOP FILTER COEFFICIENTS:");
disp(h);

// ===================================================== // IMPULSE RESPONSE // =====================================================

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Stop Filter - Hanning Window");

// ===================================================== // FREQUENCY RESPONSE // =====================================================

M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M for m = 1:N H(k) = H(k) + h(m)exp(-%iomega(k)*(n(m)-alpha));
          end
end

subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Stop Filter - Hanning Window");
xgrid();
```


# OUTPUT for LPF,HPF,BPF, BSF
LPF
<img width="798" height="366" alt="image" src="https://github.com/user-attachments/assets/869e45e8-c941-4f23-ac1f-9a98d196090c" />
HPF
<img width="872" height="380" alt="image" src="https://github.com/user-attachments/assets/b6c8c1cd-0f4f-4897-a04b-039cda50fff4" />
BPF
<img width="1600" height="950" alt="image" src="https://github.com/user-attachments/assets/174a3cf0-39ae-4a08-ba4b-0a26c336a9dc" />
BSF
<img width="990" height="386" alt="image" src="https://github.com/user-attachments/assets/39239962-cf92-4760-911a-7c4a263aa88a" />


# RESULT
Thus, The code for FIR low pass, high pass, band stop, band pass filter design using hanning window was run successfully.

