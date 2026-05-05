# Reverse_Engineering_2026 - STM32F407 Ultrasonic System

## Project Overview
Reverse engineering of a directional ultrasonic speaker system based on the STM32F407VG microcontroller.

## Latest Progress (Hypotheses)

### Signal Generation & Modulation
Through Ghidra analysis of the firmware, we have established the following technical hypotheses regarding the signal processing chain:

*   **Carrier Generation (TIM4):**
    *   `TIM4` is likely configured as the main PWM generator.
    *   Frequency analysis suggests a **40 kHz** carrier wave, calculated from a bus clock of 84 MHz (PSC=20, ARR=99).
    *   Output pins identified: **PD13, PD14, and PD15**, which likely drive the L298N H-Bridge for the transducer matrix.

*   **Modulation Control (TIM7):**
    *   `TIM7` appears to function as a software-controlled metronome/interrupt source.
    *   It manages the duration of ultrasonic bursts by enabling/disabling the `TIM4` counter (`CEN` bit) through its interrupt handler.

### Documentation Strategy
*   **Ghidra Server:** Live collaboration and detailed code comments are managed on the shared Ghidra project.
*   **GitLab:** Used for high-level progress tracking and README documentation. Technical reports (.tex) and binaries (.bin) are intentionally kept local/ignored to focus on architectural insights here.
