# Energy-Efficient Backscattering Communication

## Abstract
Backscatter communication enables ultra-low-power wireless data transmission by reflecting and modulating existing ambient radio-frequency (RF) signals (such as Wi-Fi, FM radio, TV broadcasts, or cellular waves) rather than generating an active carrier. This supports battery-free operation, sustainable hardware design, and massive IoT/sensor deployments.

## Objectives

- Compare the energy consumption of backscattering and non-backscattering (active) wireless communication systems.
- Study **ASK** (Amplitude Shift Keying) and **FSK** (Frequency Shift Keying) modulation in backscatter systems.
- Understand ultra-low-power wireless transmission via impedance/reflection modulation.
- Promote RF energy harvesting and sustainable network architectures.

---

## System Overview & Architecture

1. **Signal Emission:** An RF source (Wi-Fi router, TV tower, mobile tower, or RFID reader) emits incident waves.
2. **Harvesting & Reception:** A tag/device antenna captures incoming RF energy (filter/rectifier, DC converter, power management, and optional storage).
3. **Modulation:** Switching antenna impedance reflects or absorbs the wave (`Logic 1` -> higher reflection, `Logic 0` -> lower reflection / absorption).
4. **Backscatter & Decoding:** The receiver captures the modulated reflection and extracts the bit stream via envelope detection, thresholding, comparison, and decoding.

---

## MATLAB Simulations

All simulations use the 8-bit test sequence `data = [1 0 1 1 0 1 0 1]`.

### 1. ASK Backscatter Modulation
- **Logic:** Multiplies the upsampled bit stream with the carrier (`1` reflects, `0` absorbs).

```matlab
clc;
clear;
close all;

% Parameters
fc = 1e6;        % Carrier frequency (1 MHz)
Rb = 1e3;        % Bit rate (1 kbps)
Tb = 1/Rb;       % Bit duration
Fs = 10*fc;      % Sampling frequency

% Data bits
data = [1 0 1 1 0 1 0 1];
samples_per_bit = Fs * Tb;
data_upsampled = repelem(data, samples_per_bit);

% Time vector
t = (0:length(data_upsampled)-1)/Fs;

% Incident carrier
carrier = cos(2*pi*fc*t);

% Backscatter ASK modulation
% 1 -> reflect, 0 -> absorb
ask_backscatter = data_upsampled .* carrier;

% Plot
figure;
subplot(3,1,1);
stairs(data, 'LineWidth', 2);
ylim([-0.5 1.5]);
grid on;
title('Input Data Bits');

subplot(3,1,2);
plot(t, carrier);
grid on;
title('Incident Carrier Signal');
xlabel('Time (s)');

subplot(3,1,3);
plot(t, ask_backscatter);
grid on;
title('Backscattered ASK Signal');
xlabel('Time (s)');
```

### 2. FSK Backscatter Modulation
```matlab
clc;
clear;
close all;

% Parameters
fc = 1e6;        % Carrier frequency (1 MHz)
f1 = fc + 20e3;  % Frequency for bit 1
f0 = fc - 20e3;  % Frequency for bit 0
Rb = 1e3;        % Bit rate
Tb = 1/Rb;
Fs = 10*fc;

% Data bits
data = [1 0 1 1 0 1 0 1];
samples_per_bit = Fs * Tb;

% Time vector
t = (0:(samples_per_bit*length(data))-1)/Fs;

% Generate FSK backscatter signal
fsk_backscatter = zeros(size(t));
for i = 1:length(data)
    idx = (i-1)*samples_per_bit + 1 : i*samples_per_bit;
    if data(i) == 1
        fsk_backscatter(idx) = cos(2*pi*f1*t(idx));
    else
        fsk_backscatter(idx) = cos(2*pi*f0*t(idx));
    end
end

% Plot
figure;
subplot(2,1,1);
stairs(data, 'LineWidth', 2);
ylim([-0.5 1.5]);
grid on;
title('Input Data Bits');

subplot(2,1,2);
plot(t, fsk_backscatter);
grid on;
title('Backscattered FSK Signal');
xlabel('Time (s)');
```

### 3. Energy Consumption Over Time ($E = P \times t$)
- **Assumed power levels:** Backscatter = `10 uW`, Bluetooth = `30 mW` (evaluated over `0-100 s`).

```matlab
clc;
clear;
close all;

% Time duration (seconds)
time = 0:1:100;

% Power consumption (Watts)
P_backscatter = 10e-6;   % 10 uW
P_bluetooth   = 30e-3;   % 30 mW

% Energy consumption (E = P * t)
E_backscatter = P_backscatter .* time;
E_bluetooth   = P_bluetooth .* time;

% Plot
figure;
plot(time, E_backscatter, 'LineWidth', 2);
hold on;
plot(time, E_bluetooth, 'LineWidth', 2);
grid on;

xlabel('Time (seconds)');
ylabel('Energy Consumption (Joules)');
title('Energy Consumption Comparison');
legend('Backscatter Communication', 'Bluetooth Communication');
```

### 4. Single-Transmission Energy Comparison (Log Scale)
- **Assumed energy per transmission:** Backscatter = `50 nJ`, Bluetooth = `150 uJ`.

```matlab
clc;
clear;
close all;

% Energy per transmission (Joules)
E_backscatter = 50e-9;   % 50 nJ
E_bluetooth   = 150e-6;  % 150 uJ

energy = [E_backscatter E_bluetooth];

figure;
bar(energy);
set(gca, 'YScale', 'log');
grid on;

set(gca, 'XTickLabel', {'Backscatter', 'Bluetooth'});
ylabel('Energy per Transmission (Joules)');
title('Energy Comparison per Transmission (Log Scale)');
```

---

## Key Takeaways & Applications

- **Advantages:** Microwatt-scale operation, reduced battery waste, simpler RF front-end (no active carrier oscillator/PA on the tag), and strong scalability for massive IoT.
- **Applications:** Battery-free smart home sensors, supply-chain/RFID tracking, wearable health monitors, environmental/climate sensing, underwater & drone systems, and green 5G/6G networks.
- **Trade-offs:** Shorter communication range, lower data rates, and sensitivity to ambient RF interference.


10.1109/jmw.2021.3110058
4. Niu, J., Li, G.: *An overview on backscatter communications*. J. Commun. Inf. Networks 4(2), 1-14 (2019). https://doi.org/10.23919/jcin.2019.8917868
```
