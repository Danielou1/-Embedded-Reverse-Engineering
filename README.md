# Reverse_Engineering_2026 - STM32F407 Ultrasonic System

## Project Overview
Reverse engineering of a directional ultrasonic speaker system based on the STM32F407VG microcontroller.

## Latest Progress (Hypotheses)

### Signal Generation & Modulation
Through Ghidra analysis of the firmware, we have established the following technical hypotheses regarding the signal processing chain:

*   **Carrier Generation (TIM4):**
    *   `TIM4` is likely configured as the main PWM generator (40 kHz).

*   **Modulation Engine (TIM2 & PRNG):**
    *   `TIM2` ISR acts as a complex modulation engine with three distinct modes: Fixed-pulse, Random-noise (using a discovered LCG-based PRNG), and Wavetable synthesis.
    *   The **PRNG (get_pseudo_random_uint)** uses a 64-bit LCG algorithm to vary signal characteristics.
    *   **Wavetable mode** suggests the capability to stream complex audio data via the ultrasonic carrier.

*   **Timing Control (TIM7):**
    *   `TIM7` coordinates the overall burst duration of the ultrasonic transmissions.

### Documentation Strategy
*   **Ghidra Server:** Live collaboration and detailed code comments are managed on the shared Ghidra project.
*   **GitLab:** Used for high-level progress tracking and README documentation. Technical reports (.tex) and binaries (.bin) are intentionally kept local/ignored to focus on architectural insights here.
