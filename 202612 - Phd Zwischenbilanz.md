# Fragen
- Soll ich einfach so weiter machen, wie bisher? Kann ich was helfen bei der Finanzierung von SHiP
- Wie soll das Story telling meiner Arbeit aussehen, wie die Timeline? 
	- Was sollte mit rein und was gehört nicht in eine Dr. Arbeit?
		- Sollte ich die Hardware improvements mit in die Arbeit nehmen? 
			- Viele kleinschrittige und wahrscheinlich uninteressante Anpassungen.
- Grober Zeitplan der nächsten 32 Monate - Frag bei den Chapers was wann passieren sollte - Wann sollte ich eine erste Version haben, wann anfangen zu schreiben etc.
	- Was sollte ich priorisieren?
- Worüber sollte ich bei der DPG reden? - Quality Control Weiterentwicklung?
- Was ist das Kriterium bei meinem PhD für die Veröffentlichung von Papern? (bisher stehe ich auf 7. Artikeln, habe aber nicht als “Hauptautorin” daran mitgewirkt)
- Hast du Feedback zu meiner Arbeitsweise 
	- Kommt etwas bei mir zu kurz?- Sollte ich mehr auf eine bestimmte Sache achten? 
	- Erfülle ich meine Aufgaben schnell genug?
	- Erfülle ich meine Aufgaben gut genug? 
	- Erfülle ich meine Aufgaben selbstständig genug?
- Wenn ich in der Wissenschaft bleiben will - worauf sollte ich achten in den nächsten Jahren?

## **The thesis storyline**
1. **Why?**
    The physics motivation and the role of SHiP and the SBT. 
2. **What?**
    The SBT detector concept and the WOM technology.
3. **Understanding the components**
     - **Build the tools to understand the components**
	-  **Evaluate performance**
4. **Explore the physics potential**

**Colorcode:** 
Other peoples work and theory
==🔵Closest to completion== 
==🟡Started with/Looked into it== 
==🟣Not started==
# **Proposed thesis structure**==🔵==
Working table of contents · chapter and subsection titles can be refined later

**1. Introduction - The Hidden Sector - The SHiP Experiment**
*This chapter introduces the scientific motivation for the SHiP experiment and places the work in the context of searches for new physics beyond the Standard Model*
	The Hidden Sector  
	Motivation 
	Portal Description 
		Dark Vectors 
		Dark Scalars 
		Neutrino Portal 
		Axion-like Particles 
		Experimental Signatures 

**2. The SHiP Experiment** 
	Beam Dump Experiments
	BDF/SHiP
	Background Suppression  
	
**3. The Surrounding Background Tagger**
*describes the SBT and the detector technology. It provides the background needed to understand the experimental studies in the following chapters.*
	Role of the SBT in the SHiP detector
	 Detector concept and design
	 Light Production and Attenuation
	 Light Collection 
	 Front-end Electronics
	 Performance Requirements

**4. Wavelength-Shifting Optical Module** (WOM)
	Concept 
	Motivation 
	Components
		Pressure Vessel 
		Efficiency Enhancement by Refractive Index Matching
		Wavelength-Shifting Paint 
		Light Propagation Concepts and Components
		SiPM readout and signal formation
		Combined Module 
		Efficiency
		Noise 
		Requirements for detector performance and quality control
		 
**5. Physical Characterisation of the WOM**
	*experimental investigation of the optical properties and response of the WOMs. It focuses on understanding how the modules behave and which parameters influence their measured performance.*
	 Previous Results . 
		 The Measurement Setup .
		 Data Evaluation 
		 Results and Problems 
	==🔵Development of a Quality-Control System -== ==🟣(Add a setup for the Quality Control with WOMs coupled to SiPMs?)==
==🔵This chapter describes the development of the experimental setup and analysis tools used to characterise WOMs systematically.  - it brings together hardware, electronics, software and measurement work
		The Setup  (Add a setup for the Quality Control with SiPMs?)			 	
			 Requirements and design goals
			 Mechanical and optical setup
			 Photosensor readout and electronics
			 SiPM characterisation and temperature dependence
			 LED variation - long-term measurements
			 Data acquisition and analysis software
			 Baseline and temperature corrections
			 Measurement reproducibility and validation/Evaluation Techniques
		Systematics of the Measurements 
		Results 
			 Optical transmission and response
			 Influence of coating properties and thickness
			 Optical coupling and reflector configurations 
			 Different holding ring materials and positions
			 Geometrical effects: rotation and PMT distance
			 Comparison with simulations
			 Efficiency (Can we test how many photons are emitted depending on temperature and LED intensity?)
			Aging test
	WOM Tube Production and transport?
		The New Coating Setup?
		Storage and Transport? 
	Systematics
		Repeatability and systematic uncertainties
		Systematic Errors 
		Uncertainties from the WLS Tube .
		Minor Systematics ==

==🟣**(6. SBT Prototype Performance and Detector Studies - with Testbeam 2027 coming up - Could be nice storytelling wise)**
*How do the WOMs behave within SBT cells - How do the SBT prototypes behave?*
	Small Test-beam studies from 2025/2026/2027? 
	How does the WOM quality influence the detector performance?
	Position, geometry and optical-coupling effects

**7==🟣 Physics Application: Sensitivity of SBT to ALP Signals**
*How could we now use this technique to tag not only background, but also detect ALPs*
	ALPs and the $(ALP\rightarrow\gamma\gamma)$ signature
	Expected signal topology at SHiP
	Simulation and analysis strategy
	Photon interactions and energy deposition in the SBT
	Signal acceptance and possible veto effects
	Background rejection 
	Feasibility and limitations====

**7. Conclusions and Outlook**
	Summary of detector-development results
	Main results of the QC studies
	Implications for the SHiP experiment
	Outlook for the ALP study and future detector applications
    
**Appendices**
- A. Electronics and readout configurations
- B. Additional calibration and measurement plots
- C. Analysis software and supplementary methods

## **1. WOM characterisation and optical performance**
*Major research area*
-investigated the optical properties and response of WOMs, particularly how their performance depends on coating, geometry and optical coupling.

**(Almost) Completed work:**
- Performed systematic measurements of WOM transmisson and response.
	- Along WOM axis and around the WOM 
- Investigated the influence of PMT distance on the measured light yield.
- Studied the effect of rotating WOMs (0°, 90°, 180°, 270°).
- Compared measurements with and without optical coupling.
- Investigated different optical coupling materials and methods, including glycerol.
- Measured different ring materials and configurations.
- Characterised and compared 10(?) different WOMs.
- Investigated long-term stability, including measurements with and without a WOM.
- Investigated the relationship between coating thickness and optical transmission.
- Comparison of transmission with simulations of dye-layer thickness.
- Comparision of PMT response with simulation (not done)
- Characterisation of WOM thickness over coating speed

## **2. Development of a WOM quality-control setup**

Major research area

A substantial part of your PhD has been dedicated to building and improving a setup that allows systematic and reproducible characterisation of WOMs.

**Completed work:**
- Developed and improved the experimental setup for WOM quality control.
- Integrated PMT and SiPM readout systems.
- Designed and tested new SiPM PCBs and preamplifier configurations.
- Investigated the influence of SiPM overvoltage and temperature on the gain.
- Performed dark-count measurements with temperature monitoring.
- Investigated PMT response and stability (Qudratic temperature dependens)
	- Implemented HV monitoring in Hardware - but the software is not complete yet
- Developed a temperature-dependent heat-up function.
- Investigated and corrected baseline shifts in the measured waveforms.
	- Optimised the integration window for signal extraction.
- Improved the optical setup, including collimation and reflection structures.
- Investigated LED stability and performed long-term LED/PMT measurements.
- Developed procedures for comparing different WOMs.
-
## **3. Software development and data analysis**
_Development of analysis tools for WOM characterisation and quality control_

You have also made considerable progress in developing the software infrastructure needed to analyse measurements and make the quality-control process reproducible.

**Completed work:**
- Started structuring a dedicated `wom_quality_control` software repository.
- Implemented baseline correction.
- Implemented temperature-dependent corrections for the SiPM measurements.
- Developed plotting and visualisation tools for:
    - Light yield as a function of PMT distance.  
    - Long-term stability.
    - Signal distributions and pull histograms.
    - PMT and SiPM response.
    - WOM response comparisons.
- Improved data handling and storage efficiency.
- Structured code into reusable classes and functions.
- Integrated work into CERN GitLab repositories.
## **4. Test beams, collaboration and SHiP integration**
Your work has also extended beyond the laboratory, contributing to the wider SHiP collaboration.
**Completed work:**
- Participated in test-beam measurements and analysis.
	- Took over and extended the existing WaveCatcher analysis framework.
	- Implemented and improved waveform analysis functions.
	- Developed position reconstruction for test-beam measurements.
	- Implemented the combination of multiple readout channels.
- Characterised WOMs in the test-beam environment (during the testbeam campaign).
- Worked on the analysis of test-beam data with Hannes (in the beginning).
- Prepared and presented results at SHiP collaboration meetings.
- Contributed to the development of the SHiP outreach strategy.
- Prepared presentations on WOM characterisation and quality control.
    
- Worked on the integration and documentation of WOM-related hardware and software.   
# **2. Additional achievements worth mentioning**
These might not be the central scientific story, but they demonstrate your contribution to the project and your development as a researcher.
### **5. Experimental infrastructure and hardware development**
- Designed and improved mechanical holding structures for WOMs.
- Worked on CAD designs for WOM production and transport.
- Coordinated production of new PCBs and electronics.
- Worked on the design of collimation and reflection structures.
- Contributed to improving the stability and reproducibility of the measurement setup.
### **6. Scientific communication and collaboration**
You have also been actively involved in communicating your research:
- Presented your work at the DPG conference.
- Presented at BTTB.
- Presented at SHiP collaboration meetings.
- Presented at the Deutsche Physikerinnen Tagung.
- Contributed to the SHiP outreach strategy.
- Contributed to the following papers:
	- with masterthesis:
		- A Modular Tracking Calorimeter Based on Fiber-Structured Scintillators
	- By proof reading/picture editing (sorted by the amount of work I put into them)
		- Performance of a first multi-cell WOM-based liquid scintillator detector as prototype for the SHiP3 Surrounding Background Tagger
		- Tunable Light Scattering in Organic Scintillators via Nanoparticle Doping: Fabrication, Characterization, and Application Prospects for Fiber-Readout Tracking Detector
**6. Teaching and Supervison**
- Shared Supervision of 4 Bachelor students (Julian, Leonie, Nico, Spandan).
- Grundpraktikum/Einführungspraktikum/Optik Übungen
		
These are worth mentioning, especially if your audience is interested in your overall PhD development.

## **Timeline**
1. **August 2025 — Optical coupling and mechanical integration**
    - SetUp with LEDs/PMT and photosensors
    - Performed the first optical-coupling tests.
    - Tested how thin the optical coupling layer could be and tried alternative glycerol application methods.
    - Investigated how the holding structure should interface with the WOM and PMT.
    - Started considering how to make the WOM easier to mount and remove.

2. **September 2025 — SiPM hardware development**
    - Developed and checked the SiPM board design in Fusion 360.
    - Discussed and checked the design with colleagues.
    - Continued work on the mechanical integration of the SiPM.
 
3. **Late 2025 / early 2026 — Readout and measurement infrastructure**
    - Worked on the SiPM PCB production and the required cabling and power supplies.
    - Developed the PMT/LED long-term measurement.
    - Repeated measurements with a WOM - ring at different distances/ different ring materials - no reference measurement.
    - Started documenting the QC procedure in a _HowToQualityControl_ document.
    - Began defining what information the QC web interface should contain.

    
4. **March 2026 — Diagnostics, temperature dependence and software corrections**
    - Investigated SiPM dark counts and gain as a function of temperature.
    - Compared measurements with a reference SiPM.
    - Implemented and checked baseline correction during data taking.
    - Reviewed the integration-window choice and background spectra.
    - Worked on adjusting the SiPM bias voltage according to temperature.
    - Diagnosed the setup and discussed improvements with the workshop.
    - Developed a new collimation and reflection structure.
    
5. **April 2026 — Mechanical improvements and data evaluation**
    - Installed a new holding structure.
    - Worked on the collimation structure.
    - Analysed light yield as a function of PMT distance.
    - Plotted long-term measurements using both external and internal SiPMs.
    - Included baseline correction in heatmaps and evaluated pull distributions and statistical errors.
   
6. **May–June 2026 — Systematic measurements and validation**
    - Measured WOMs from the test beam.
    - Repeated measurements with a WOM and ring, including an uncoated WOM tube.
    - Investigated the temperature dependence of the SiPM gain and checked the setup's behaviour.
    - Examined PMT monitoring and the possibility of monitoring its high voltage.
    - Prepared comparisons of WOM response, transmission, PMT distance and rotation for collaboration discussions.
        
7. **August–October 2026 — Consolidation of software and temperature handling**
    - Split the `WOMqc` class into more manageable parts.
    - Implemented the heat-up function.
    - Implemented and checked temperature corrections.
    - Normalised measurements to the mean of the first row (not always)
	    - Test for every measurement if it stays the same an what the difference is
    - Tested different WOMs from Freiburg and checked transmission measurements against simulations of dye thickness.

    
    **Still open in the notes:** PMT and SiPM calibration, documentation of the repository, reducing PMT noise with the new PCB, and comparing PMT response with simulation.


# Questions to answer: 
**Slide 2 – WOM characterisation**
- How many different WOMs have you measured? - 
	- 6  Cell L - 6 WOMs testbeam [[Testbeam Autumn 2025 WOM Measurements]]
	- 2 - Cell A - top and bottom [[20261111 Comparing Cell A WOMs with WOM16 and WOM7]]
	- uncoated vs no WOM 
	- Thin coated WOM
	- 4 WOMs coated with differnent velocities 
		- 2 double coated
		- 2 coated once
	- Photobleached WOM
- What is the variation in light yield between different WOMs?
	- [[20261206 Light yield variation testbeam WOMs]]
	- In the testbeam WOMs:
	- Transmission inner LED- variation 2%
		- WOM16_1, Transmission inner LED norm. to reference:  
			- 2.55 +- 0.02 
		- WOM_7, Transmission inner LED norm. to reference:  
			- 2.54 +-  0.02
		- bottom_1, Transmission inner LED norm. to reference:
			- 2.50 +-  0.02 
		- top_1, Transmission inner LED norm. to reference:
			- 2.50 +- 0.02
	- Transmission outer LED- variation 3%
		- WOM16_1, Transmission outer norm. to reference:
			- 1.653 +-  0.012
		- WOM_7, Transmission outer norm. to reference: 
			- 1.609 +- 0.012
		- bottom_1, Transmission outer norm. to reference: 
			- 1.606+- 0.011
		- top_1, Transmission outer norm. to reference: 
			- 1.615 +- 0.011
	- PMT inner LED- variation 3%
		- WOM16_1, PMT inner LED norm. to reference: 
			- 28677 +- 263
		- WOM_7, PMT inner LED norm. to reference: 
			- 29378  +- 268 
		- bottom_1, PMT inner LED norm. to reference:
			- 29059 +- 261 
		- top_1, PMT inner LED norm. to reference: 
			- 29523+- 262
	- PMT outer LED- variation 8%
		- WOM16_1, PMT outer LED norm. to reference: 
			- 19419 +- 153
		- WOM_7, PMT outer LED norm. to reference: 
			- 19836 +- 161
		- bottom_1, PMT outer LED norm. to reference: 
			- 20566 +- 161
		- top_1, PMT outer LED norm. to reference:
			- 20989 +-  163
- How reproducible are repeated measurements?
	- [[20260703 WOM 11 , WOM 7, WOM16 reproduceability]] - in June/ July 
		- Measurements above WOM transmission/reference: 
			- In: 1.4584 +- 0.1641 
				-  11.25% variation
			- Out:  0.7243 +- 0.1127 - 
				- 15.57% % variation
		- PMT - variation normalized to reference +- 10%
		- Probably an effect of the reference - but not only 
		- [[20260617 Julian Comparison WOM 11, WOM16, WOM 7]]
	- [[20261111 Comparing Cell A WOMs with WOM16 and WOM7]]
		- Measurements above WOM transmission/reference: 
			- In: 4.78 +/- 0.09
				- 1.9 %  variation
			- Out: 2.93 +/- 0.01
				- 0.4 % variation
		- PMT - variation normalized to reference ca +- 3%
		- Transmission variation ca +- 1% 
		-![[WOM_vs_noWOM.pdf]]
	- Problems:
		- optical coupling not reliable 
		- Temperature changes
		- SiPM saturation 
		- Shape of the WOM
		- Not reliable positioning 
			- WOM can stand partially on the center circle
- What did you learn from rotating the WOM?
	- Measurement @ 0 degrees looked different every time - variation with temperature clear - 
	- There is a effect from the setup that still needs to be determined
- How does the PMT distance affect the measured response?
	- Response decreases with higher distance but there is also a variation due to dye thickness? 

**Slide 3 – Optical coupling and coating**
- How much does optical coupling improve the measured signal?
	- From measurements a year ago it looks like almost twice as much signal 
		- [[Test Optical Coupling vs Air]]
	- Not clear what the systematics are 
	- Coupling with glycerol sees to be less reproduceable
- Which coupling material works best?
	- Tested frischhaltefolie
	- Glycerol and glycerol + chemical that makes it less viscose
	- Air 
- What is the influence of the reflector material of the ring?
	- [[20250923 Comparison Holdingrings]]
	- Polished Aluminium looks best - Not clear what the systematics are 
	- No reference
	- Steel could also work - Should be tested again 
- Can you reliably determine coating thickness from transmission measurements?
	- We can somewhat estimate the thickness, but it would be good to actually measure it again 
	- Effects from secondary photons [[20261123 Secondary WLS photons fraction]]
		- Should be shown in meeting 
	- [[20261119 Comparing Cell A WOMs, WOM16, WOM7 dye thickness]]
- How well does the simulation agree with the measurements?
	- Same tendency - fit still needs to be performed
		- Write Yuriy about it

**Slide 4 – Quality-control setup**
- What is the current configuration of the setup?
- What are the main improvements compared to the original setup?
- What parameters can you measure automatically?
- How stable is the LED reference?
- What are the main remaining systematic uncertainties?

**Slide 5 – Software and analysis**
- How much of the analysis is automated?
- What is the achieved precision of the measurements?
- How do temperature corrections influence the results?
- How much has the baseline correction improved the signal extraction?

