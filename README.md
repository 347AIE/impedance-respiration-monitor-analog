# Analog Impedance Respiration Monitor (Exploration & Stage Design)

Modular analog bioinstrumentation exploration based on transthoracic bioimpedance (impedance pneumography) to study how small respiratory impedance variations modulate a high-frequency excitation signal and how analog stages process or condition the resulting waveform.

Rather than presenting the system as a finished clinical device, this repository documents the modular circuit blocks, simulation files, and engineering trade-offs/limitations encountered across the project.

## System & Engineering Scope
- Concept: Detecting thoracic impedance variations associated with breathing cycles via high-frequency AC excitation and demodulation/conditioning stages
- Modular Subsystems: Oscillator/excitation, signal conditioning/envelope detection, timing/integrator/Schmitt-trigger or frequency/voltage stages, and visualization blocks explored in Multisim
- Technical & Simulation Challenges: Working with low-amplitude bioimpedance variations alongside disparate time constants (high-frequency carrier vs. slow respiratory rate) and solver/convergence or memory constraints in transient simulations

## Repository Structure
- simulation/stages/ — Individual Multisim block files (oscillators, conditioning, envelope detector, integrator, Schmitt trigger, F/V or visualization stages)
- simulation/integrated/ — Combined or working Multisim circuit versions (Monitor de Respiracion Terminado.ms14, Monitor Respiracion (copia buena).ms14, etc., without redundant backups)
- docs/ — Reserved for revised/cleaned technical report and PDF export

## Tools & Context
- Software: NI Multisim 14.0
- Academic Context: Developed as part of coursework in Automation Engineering at Universidad Central "Marta Abreu" de Las Villas (UCLV), Cuba.

## Engineering Notes
- Documenting discrepancies, convergence/time-scale issues, and incomplete stages is intentional here to reflect real debugging and design trade-offs in analog signal processing.
