# M480C Input Module · Input Pre Amps

Ward-Beck Systems M480C, 1982|15. Wiki page: [M480C on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/WBSps.ca/Github.WardBeckSystems/MODULES.INPUT-PRE-AMPS.M480C-Input-Module/)

| Folder | What is in it | Files |
|---|---|---|
| [SCHEMATICS/](SCHEMATICS/) | electrical drawings: schematics, functional diagrams, component layouts, wiring | 28 |
| [MECHANICAL/](MECHANICAL/) | front panels, cover plates, metalwork, assemblies; the front panel as vectors | 11 |
| [PINOUTS/](PINOUTS/) | the RTO-144 connector: connection sheets, connector layouts, rear views | 10 |
| [MANUALS/](MANUALS/) | manuals, manual pages, price lists, brochures, documents | 174 |
| [PHOTOS/](PHOTOS/) | photographs of the module | 14 |
| [KICAD/](KICAD/) | KiCad schematics traced from the drawings, the symbol, PCB projects | 9 |
| [OCR/](OCR/) | the note of every file: date, origin, title block, OCR text | 47 |

<!-- module data: tools/module_specs.py, tools/forum_quotes.py -->

**On the WBSps forum (2006|39 - 2014|47):** [22 topics](FORUM.md): what owners and technicians said about it.

**For sale:** [5 listings](LISTINGS/README.md) seen on eBay, Reverb and Facebook Marketplace: pictures at full size, price, place and date.

**Rumblings from the factory:** [10 answers](RUMBLINGS.md) from the Beck family: how it was made, bought and looked after.

## Specifications

From the technical data sheet: [1982 - M480C - P02 - 1-1.jpg](MANUALS/1982%20-%20M480C%20-%20P02%20-%201-1.jpg) page 1 (read by OCR; check against the page). As data: [`Specifications.json`](Specifications.json).

| | |
|---|---|
| **Input sensitivities** |  |
| &nbsp;&nbsp;Line | Mic: Mic/Pad +10 dBm (ref 600 ohm source) ~40 dBm (ref-150 ohm source) -20 dBm (ref.150 ohm source) |
| **Frequency response** | 0.25 dB from Hz 20 kHz. (Equalizer bypass position). |
| **Noise** | -125 dB EIN maximum Sensitivity (20 Hz 20 kHz). dB S/N with Sensitivity set dBm Linc (20 Hz 20 kHz) |
| **Harmonic distortion** | Less than 0.357 THD from Hz 20 KHz dBm less at insertion point. Less than 0.17 kAz +27 dBm. Equalizer controls flat positions not inserted |
| **Source impedances** | Line Mic 600 ohms less balanced/unbalanced_ 150 ohms, balanced unbalanced Inpul Impedances |
| **Line** | Mic: 000 ohms 750 oNmis minimum |
| **Output impedance** | Less than 100 ohms (at Tnscrtion point) sok ohms 180k ohms current source (at module outputs) |
| **Load impedance** | 600 ohms, balanced (at insertion point) _ Less than ohms (at moduloutputs) |
| **Output level** | dBm nominal +27 dBm maximum (at insertion point) |
| **Phasing** | Input and Output terminals designated by numbers are phase |

## Circuit description

From [1982 - M480C - Input Module.pdf](MANUALS/1982%20-%20M480C%20-%20Input%20Module.pdf) pages 4-9 (read by OCR; check against the pages). As data: [`CircuitDescription.json`](CircuitDescription.json).

<details><summary>Read it</summary>

M480c INPUT MODULE The M48oc Input Module provides the necessary input selection, equalization and output assignment for the operation of cach input channel of the T1202A transportable consoleInput Input Selector switches Sw2 (A/B Select) and SW4 (Mic/Line Select) permit the selection of inputs between two Line and two microphone sources Sw3 inserts 20 dB pad into the microphone inpul. SW1 selects the +LBV phantom power for condenser' microphone applications The module input presents bridging load of greater than 750 ohms to microphone Sources and 30k ohms 10 Line sources. AI selected inputs to the module are transformer coupled to thc preamplifier circuity Preamel ifier The secondary side of the input transformer T1 connects to the pre= amplifier, comprising 01,02,U1 and their associated components. Sensitivity control R25 allows continuous level adjustment of all input signals over range of 30 dB _ The Sensitivity control permits one [0 operate with microphone input level variances Trom 70 dBm [0 ~L0 dBm (-50 dBm [0 20 dBm with pad inserted) and Line input levels Trom 20 dBm to +10 dBm for the same nominal output level of dBm. Equalizer The signal output from the preamplifier is fed to the output amplifier via the Eq insert Switch, SWs This signal is also fed to the equalizer mix amplifiers u2. These amplifiers also receive feeds from the equalizer filter circuitry. R29 is the cut/BOOST Control for the High Frequency section of the equalizer and feeds an in-phase or out-of-phase proportional signal Trom the input or trom the output of UZA Lo the summing input of U2A via capacitor C15 and resistor R33. Depending upon its phase, this signal is either added or subtracted from the main signal through U2A affecting cut or boost to the high frequency portion of [he audio spectrum

CIRcUIT DESCRIPTION MaBOC NPuT MODULE Similarly, the cut/BOOST control R28 for the Low Frequency section feeds signal to the low-pass filter, consisting of U3A and its associated comiponenis. R35 and C18 are the frequency determining components of this filter. The output trom U3A is fed through R34 to the summIng input of UZA to be either added Or' subtracted from the main signal through U2A, thus effecting cut or boost to the low frequency portion of the audio spectrum. The Mid-Frequency cuT/BOOST control R54 derives its signal across U2B Depending on the setting of R54 an in-phase or oul-of-phase proportional signal i5 fed to the state variable band-pass filter formed by U3B,U4 and their associated components. The band-pass center frequency is determined by C24,C25 and C28,C29 in con junction with tne setting of frequency control RL7/R52, covering frequency range from 400 Hz to 6.4 kHz. The bandwidth of the filter maybe altered by 4 switch SW6 Tne 0-factor is set [0 for high and 1.5 Tor low The band-pass filter output is fed back to pin of U2B where it i5 added to Or' subtracted from the main signal depending upon its phase relationship Thus It effects cut Or boost of the audio signal in the mid-frequency region of the audio spectrum Both Ine High Frequency and the Low Frequency sections of the equalizer provide shelving type equalization with maximum cu [ Or boost of 15 dB at the respective corner frequencies (10 kHz and 100 Hz) The Mid Frequency section provides bell-shaped peaking response curve with maximum cut Or boost of 15 dB at the selected center frequency Refer to pages 3-1 and 3-2 for equalizer char_ acteristic detail. Oulput Amplifier The output of the equalizer section from pin of U2B connects to the normally open contact of the Equalizer Insert switch Sws The normally closed contact of this switch connects directly to the output ot the preamplifier via coupling capacitor Ci1 The arm 0t the Equalizer Insert switch SWs connects to the output amplifier inpul via coupling capacitor C30 U5,U6 and their associated components form an amplifier with an actively balanced output

Mhaoc inPUT MODULE QUtPUL Amplifier (Cont_ This output i5 routed to the Attenuator Insert point, appearing 0 module connector pins 16 &amp; TIt is also connected to the Solo/Cue switch SW12, the Pre/Post switch Sw7 of the Auxiliary output and to the PGM/PEAK Indicator circuitry _ Booster Amgl lifier The output frOm tne external mixing attenuator is connected to pins 10 &amp; and in turn fed to the booster amplifier input vid coupling capacitors, C40 and C41 The actively balanced booster amplifier circuity, consisting of u7 with its associated componen [S, provides 15 dB of gain to recover the loss incurred with the fader placed in its nominal 15 dB &quot;in-hand&quot; setting. The output signal trom this amplifier is coupled [0 tne module outputs via capacitors C44 and C45_ Pan Control The Pan Control R80/R81/R82/R83 allows cross-fade of the output signal to be made between the M1 and the M2 outputs. This control 15 only active when the Pan Insert swilch Sw8 is depressed. Master Assignment The booster amplifier output is routed to the master assignment switches SW9 and Sw10 via the pan circuit. MI and M2 outputs are current sources and operate into zero Impedance summing nodes via 91k ohms mixing resistors. The M1 and M2 assignment switches also provide DC control contact closure for external signal ing Tt should be noted that these contact closures arf intended to operate with smal signal ing voltages and currents only to minimize the possibility of creating Sw i itching transients within the audio system i[ is recommended that external control buffers be utilized to isolate inductive relay loads, large in-rush currents from incandescent Lamps, ctc.

**CIRCULI DESCRIPTION**

Ma8oc inPuT MODULE Aux Output An Aux output i5 provided to feed an auxiliary mixing bus. The Pre/ Post switch Sw? allows the signal to be picked up either ahead of the fader (Pre) Or after the fader (Post) When the fader is Sel to its nominal 15 dB in-hand selling, the levels of either the Pre or the Post position are equal Potentiometer R90 is the level control for the AuX channel and switch Swi| is the assignment switch. The AuX oulpul, appearing 4[ pins &amp; D of the module connector is designed as 91k ohms current source, operating into the zuro impedance summing node of the Aux mixing bus_ Solo/Cue Output The signal for tne Solo/Cue circuit is bridged off the Output amplifier output at pins 16 and routed through SW12 to summing resistors R97 and R98,_ The Solo/Cue output appears at pins &amp; E of the module connector. The Solo/Cue switch Sw12 also provides DC control coniacl [o effect control of external circuitry. PGMPEAK_Indicators PGM/PEAK Indicator provides visual Level indication for the M480C. The two-color LED DS2 will flash green ith normal program Levels of vu and above 4 [ the fader insert point. It wiii change to red 4[ approximately +22 dBm to indicate Peak overload condition Indicator threshold trim control R104 and resistors RiOS to R107 set the reference voltages for comparators U8A and u8B The outputs of comparators UBA and UBB are normally high Tor audio levels below the calibrated threshold points Comparator UBB is activated for norMa program levels of vu or greater. The output ol u8B going low turns on 05 i luminating the green section ol Ds2 (note 04 is on at this timc) When the preamplifier output reaches peak level of approximately +22 aBm UBA is activated. Pin of UBA qoe5 low turning on 03 Muminating the red section of DS2. Simultaneity 04 Ts turned off, removing the drive current to the green section of DS2.2 4 WAAD-BECK Bystemb LTD CIRcUIT DESCRIPTION M4boC INPUT_MODULE Refer to T12024 installation section for set-up and calibration of indicator threshold control R104. Power SUPply Decoupling Power supply decoupling is provided by 06 to 09 and their associated components The decoupl ing network reduces the +/-25v supply voltage [0 +/-18 volts Diodes CR6 and CR7 guard against inadvertent application of reverse power supply voltages.

**FREQUENCY RESPONSE CHARACIERLSICS**

M4boc INPuT MODULE EQUALIZER

Low FREQUENCY section BoostTcut: +7 -75 dB. FREQUENCY: 100 Hz.

J0hI HIGH FREQUENCY section BoosT/cuT: +7-15 dB. FREQUENCY: 10 kHz.

</details>

<!-- /module data -->

## Photos

_Photographs of the module itself: front, back, inside, racked._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKODl4ZjhxUjI5ejA/view?resourcekey=0-3GWTXms3Xw5x7rydh48G3g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKODl4ZjhxUjI5ejA&resourcekey=0-3GWTXms3Xw5x7rydh48G3g" width="240" alt="1982 - M480C - 001 (2).jpg"></a><br><sub>1982|15 · 001 (2)</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKcTFnMnhLQ1VheUE/view?resourcekey=0-8RePCz5zsU-0LFTRI90fqw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKcTFnMnhLQ1VheUE&resourcekey=0-8RePCz5zsU-0LFTRI90fqw" width="240" alt="1982 - M480C - 001.jpg"></a><br><sub>1982|15 · 001</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKaWdaZHRURFBWc0U/view?resourcekey=0-y9-f6spmYPoR7Vj1mIM-qA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKaWdaZHRURFBWc0U&resourcekey=0-y9-f6spmYPoR7Vj1mIM-qA" width="240" alt="1982 - M480C - 002 (2).jpg"></a><br><sub>1982|15 · 002 (2)</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKUWlkSnRpM2J2aFU/view?resourcekey=0-CN9COtvHnn5PfQ2R0_w4eA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKUWlkSnRpM2J2aFU&resourcekey=0-CN9COtvHnn5PfQ2R0_w4eA" width="240" alt="1982 - M480C - 002.jpg"></a><br><sub>1982|15 · 002</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKc2Rrd2xrUTQ2S1U/view?resourcekey=0-xfaeCiz4kLQZ2b9KmfJZXg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKc2Rrd2xrUTQ2S1U&resourcekey=0-xfaeCiz4kLQZ2b9KmfJZXg" width="240" alt="1982 - M480C - 003.jpg"></a><br><sub>1982|15 · 003</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKX3JlMGR6OGdFS0k/view?resourcekey=0-6sGV98goAO6ozVIHJOm2dg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKX3JlMGR6OGdFS0k&resourcekey=0-6sGV98goAO6ozVIHJOm2dg" width="240" alt="1982 - M480C - 004 (2).jpg"></a><br><sub>1982|15 · 004 (2)</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKclB6XzNscnIxLW8/view?resourcekey=0-hOAMWxj9fCAvUHl9tU5Opw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKclB6XzNscnIxLW8&resourcekey=0-hOAMWxj9fCAvUHl9tU5Opw" width="240" alt="1982 - M480C - 004.jpg"></a><br><sub>1982|15 · 004</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKS1pfbmNGbjhOWDQ/view?resourcekey=0-mQB4pndalkDDMGIBaA73CA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKS1pfbmNGbjhOWDQ&resourcekey=0-mQB4pndalkDDMGIBaA73CA" width="240" alt="1982 - M480C - 005 (2).jpg"></a><br><sub>1982|15 · 005 (2)</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQmxic0FUTWxFSEE/view?resourcekey=0-e70XqrAgUZs33WpvACFtSw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQmxic0FUTWxFSEE&resourcekey=0-e70XqrAgUZs33WpvACFtSw" width="240" alt="1982 - M480C - 005.jpg"></a><br><sub>1982|15 · 005</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKR2Z4SGFDTmlPSUk/view?resourcekey=0-cLapB1zkMkgrUinxXNTApA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKR2Z4SGFDTmlPSUk&resourcekey=0-cLapB1zkMkgrUinxXNTApA" width="240" alt="1982 - M480C - 006.jpg"></a><br><sub>1982|15 · 006</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKd1ZEcFpuWFJTRUk/view?resourcekey=0-wnLNOgFyDuQAcZn-MeADTQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKd1ZEcFpuWFJTRUk&resourcekey=0-wnLNOgFyDuQAcZn-MeADTQ" width="240" alt="1982 - M480C - 007.jpg"></a><br><sub>1982|15 · 007</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKck1CaTdlMXRVMHM/view?resourcekey=0-cRl6FuzxDlUc-Lx9uC3y_Q" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKck1CaTdlMXRVMHM&resourcekey=0-cRl6FuzxDlUc-Lx9uC3y_Q" width="240" alt="1982 - M480C - 008.jpg"></a><br><sub>1982|15 · 008</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKazFINXE1MkdDdkU/view?resourcekey=0-zOlAZ3RvUh_mJEYPnUgMzA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKazFINXE1MkdDdkU&resourcekey=0-zOlAZ3RvUh_mJEYPnUgMzA" width="240" alt="1982 - M480C - 009.jpg"></a><br><sub>1982|15 · 009</sub></td></tr>
</table>

## Mechanical

_Mechanical drawings: front panels, cover plates, metalwork and hardware (-03- drawings), AutoCAD files, each with its `(EXTRACTED).svg` vectors; `<module> - front panel.svg` is the front panel as vectors._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQXlXcUVUaW51WEk/view?resourcekey=0-rQ_rqjXqrtyICK95V5wz9Q" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQXlXcUVUaW51WEk&resourcekey=0-rQ_rqjXqrtyICK95V5wz9Q" width="240" alt="1982 - M480C - 480-04-006 - MABOC INPUT MODULE FRONT PANEL ISSE.jpg"></a><br><sub>1982|15 · 480-04-006 - MABOC INPUT MODULE FRONT PANEL ISSE · <a href="MECHANICAL/1982%20-%20M480C%20-%20480-04-006%20-%20MABOC%20INPUT%20MODULE%20FRONT%20PANEL%20ISSE%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSWQ4LWo2N01MRW8/view?resourcekey=0-HONMjFQUNiYS3FNM5KZfNw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSWQ4LWo2N01MRW8&resourcekey=0-HONMjFQUNiYS3FNM5KZfNw" width="240" alt="19xx - M480C - DOC - 1202-04-007 - OSCILLATOR CUE-SOLO RE-ENTRY AND AUX LEVEL SCHEMATIC.jpg"></a><br><sub>19xx - M480C - DOC - 1202-04-007 - OSCILLATOR CUE-SOLO RE-ENTRY AND AUX LEVEL SCHEMATIC · <a href="MECHANICAL/19xx%20-%20M480C%20-%20DOC%20-%201202-04-007%20-%20OSCILLATOR%20CUE-SOLO%20RE-ENTRY%20AND%20AUX%20LEVEL%20SCHEMATIC%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

## 3-D model

[`MECHANICAL/M480C.stl`](MECHANICAL/M480C.stl) (GitHub turns it in 3-D) · [view, change and generate it on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/2026/stl.html?m=M480C)

- **Size:** 63.63 × 315.73 mm panel, 165 mm deep, 3.2 mm plate (the drawing sheet, taken as drawn 1:1)
- **From the drawing:** 23 holes and cut-outs, 0 knobs (front panel: `MECHANICAL/M480C - front panel.svg`)
- the drawn panel is 0.15 wide to high, the size 0.20: placed by its height
- Made by `tools/module_models.py` (→ `MECHANICAL/M480C.model.json`) and `tools/stl/make_stl.mjs` in [WBSps.ca](https://github.com/WardBeckSystems/WBSps.ca); the site makes the same STL from the same JSON.

## Schematics

_Electrical drawings: schematics (-02-), functional diagrams (-01-), component layouts (-06-), wiring (-09-), PCB files (.pcb .dsn), and beside each scan its `(EXTRACTED).svg`: the vectors traced from it._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSVRNSzRXcDlMMlU/view?resourcekey=0-rx29Gv6cN4Gtsy-cS-wu3w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSVRNSzRXcDlMMlU&resourcekey=0-rx29Gv6cN4Gtsy-cS-wu3w" width="240" alt="1982 - M480C - 480-01-002 - CUE-SOLO SOLO CONTROL CONTROL COMMON ISSU.jpg"></a><br><sub>1982|15 · 480-01-002 - CUE-SOLO SOLO CONTROL CONTROL COMMON ISSU · <a href="SCHEMATICS/1982%20-%20M480C%20-%20480-01-002%20-%20CUE-SOLO%20SOLO%20CONTROL%20CONTROL%20COMMON%20ISSU%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKek9PV2JCLUNodUE/view?resourcekey=0-FvNTXbh9L_GsBZfKqyaffA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKek9PV2JCLUNodUE&resourcekey=0-FvNTXbh9L_GsBZfKqyaffA" width="240" alt="1982 - M480C - 480-06-004 - INPUT MODULE COMPONENT LAYOUT.jpg"></a><br><sub>1982|15 · 480-06-004 - INPUT MODULE COMPONENT LAYOUT · <a href="SCHEMATICS/1982%20-%20M480C%20-%20480-06-004%20-%20INPUT%20MODULE%20COMPONENT%20LAYOUT%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNXFRTzhKUkIySzQ/view?resourcekey=0-VSvZUweyj6neUxLemKBq-A" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNXFRTzhKUkIySzQ&resourcekey=0-VSvZUweyj6neUxLemKBq-A" width="240" alt="1982 - M480C - M480C - 1202-01-002 T1202A M480C(1) - DOCUMENT.jpg"></a><br><sub>1982|15 · M480C - 1202-01-002 T1202A M480C(1) - DOCUMENT · <a href="SCHEMATICS/1982%20-%20M480C%20-%20M480C%20-%201202-01-002%20T1202A%20M480C(1)%20-%20DOCUMENT%20(EXTRACTED).svg">vectors</a></sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQ2N0UkdkMlp6Njg/view?resourcekey=0-zg4-NNmX3rdNkML8Fmckog" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQ2N0UkdkMlp6Njg&resourcekey=0-zg4-NNmX3rdNkML8Fmckog" width="240" alt="1982 - M480C - P23 - Schematic.jpg"></a><br><sub>1982|15 · P23 - Schematic · <a href="SCHEMATICS/1982%20-%20M480C%20-%20P23%20-%20Schematic%20(EXTRACTED).svg">vectors</a></sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKSW9DVDFJUjhHNDA/view?resourcekey=0-LsRL7zmoNnMRkR9JkF5V2A" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKSW9DVDFJUjhHNDA&resourcekey=0-LsRL7zmoNnMRkR9JkF5V2A" width="240" alt="19xx - M480C - DOC - 1202-02-017 - POSTS CHASSIS GROUND.jpg"></a><br><sub>19xx - M480C - DOC - 1202-02-017 - POSTS CHASSIS GROUND · <a href="SCHEMATICS/19xx%20-%20M480C%20-%20DOC%20-%201202-02-017%20-%20POSTS%20CHASSIS%20GROUND%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

Shared privately on Google Drive (opens after sign-in): [1982|15 · M480C - 1202-01-002 - 400 MON MUTE CONTROL COLO HON 1 HOM - FUNCTIONAL](https://drive.google.com/file/d/0B0yR0b5T78SKMmtZQW0yQWRnRXM/view?resourcekey=0-O2zDz3f-PF6OAh_Jsv9plg)

## Pinouts

_Pinouts: the RTO-144 edge connector (connection sheets, connector layouts and rear views, strapping), and the pinout / connections drawings made from them. The module root `RTO.json` lists every contact._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKeTJlTE8wM2tXUG8/view?resourcekey=0-Nsn2CpRDxAk81aqIdpMTWg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKeTJlTE8wM2tXUG8&resourcekey=0-Nsn2CpRDxAk81aqIdpMTWg" width="240" alt="1982 - M480C - P18 - 5-1 - pinout.jpg"></a><br><sub>1982|15 · P18 - 5-1 - pinout · <a href="PINOUTS/1982%20-%20M480C%20-%20P18%20-%205-1%20-%20pinout%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

## RTO-144 pinout

Read from 1 pinout picture (each its own `.pinout.json` beside it); the RTO-144 sheet agrees on 20 of 20 contacts. Every contact, with where it was read: [`RTO.json`](RTO.json). How a picture becomes this table: [the pinout decision tree](https://github.com/WardBeckSystems/WBSps.ca/blob/main/2026/Engineering/PINOUTS.md).

**Inserts:** FADER INSERT: FADER INSERT OUT → FADER INSERT IN

| Pin | Signal | Kind | Port | Confidence |
|---|---|---|---|---|
| 1 | MIC B INPUT | in | MIC B INPUT | high |
| 2 | MIC A INPUT | in | MIC A INPUT | high |
| 3 | SHIELD | shield | shield | high |
| 4 | AUX OUTPUT | out | AUX OUTPUT | high |
| 5 | CUE/SOLO OUTPUT | out | CUE/SOLO OUTPUTS | high |
| 6 | M1 OUTPUT | out | M1 OUTPUT | high |
| 7 | M2 OUTPUT | out | M2 OUTPUT | high |
| 8 | N/C | nc |  | high |
| 9 | N/C | nc |  | high |
| 10 | FADER INSERT IN | insert_return | FADER INSERT IN | high |
| 11 | N/C | nc |  | high |
| 12 | N/C | nc |  | high |
| 13 | LINE A INPUT | in | LINE A INPUT | high |
| 14 | LINE B INPUT | in | LINE B INPUT | high |
| 15 | N/C | nc |  | high |
| 16 | FADER INSERT OUT | insert_send | FADER INSERT OUT | high |
| 17 | N/C | nc |  | high |
| 18 | CONTROL COMMON | ground |  | high |
| 19 | -25 V | power |  | high |
| 20 | COMMON | ground |  | high |
| 21 | +25 V | power |  | high |
| 22 | CHASSIS | ground |  | high |
| A | MIC B INPUT | in | MIC B INPUT | high |
| B | MIC A INPUT | in | MIC A INPUT | high |
| C | SHIELD | shield | shield | high |
| D | AUX OUTPUT | out | AUX OUTPUT | high |
| E | CUE/SOLO OUTPUT | out | CUE/SOLO OUTPUTS | high |
| F | M1 OUTPUT | out | M1 OUTPUT | high |
| H | M2 OUTPUT | out | M2 OUTPUT | high |
| J | N/C | nc |  | high |
| K | N/C | nc |  | high |
| L | FADER INSERT IN | insert_return | FADER INSERT IN | high |
| M | N/C | nc |  | high |
| N | N/C | nc |  | high |
| P | LINE A INPUT | in | LINE A INPUT | high |
| R | LINE B INPUT | in | LINE B INPUT | high |
| S | N/C | nc |  | high |
| T | FADER INSERT OUT | insert_send | FADER INSERT OUT | high |
| U | N/C | nc |  | high |
| V | N/C | nc |  | high |
| W | M1 CONTROL | control_in | M1 CTL | high |
| X | M2 CONTROL | control_in | M2 CTL | high |
| Y | +48 V PHANTOM | power |  | high |
| Z | N/C | nc |  | high |

## Manuals and documents

_Manuals and manual pages, price lists, RTO-144 connection sheets, brochures, ads and other document scans._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKYWxjTXY1SXlMcjA/view?resourcekey=0-mOuauNT8504cG5h8afJs5w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKYWxjTXY1SXlMcjA&resourcekey=0-mOuauNT8504cG5h8afJs5w" width="240" alt="1982 - M480C - Input Module (2).pdf"></a><br><sub>1982|15 · Input Module (2)</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNFRaSHZwRjFWa00/view?resourcekey=0-vMDSCzeXLunw3hqH5Zh52w" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNFRaSHZwRjFWa00&resourcekey=0-vMDSCzeXLunw3hqH5Zh52w" width="240" alt="1982 - M480C - Input Module.pdf"></a><br><sub>1982|15 · Input Module</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWUJQVjVFeXlRaTA/view?resourcekey=0-tJnf0qT4qDt2f_nI-M4arw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWUJQVjVFeXlRaTA&resourcekey=0-tJnf0qT4qDt2f_nI-M4arw" width="240" alt="1982 - M480C - P01 - TOC.jpg"></a><br><sub>1982|15 · P01 - TOC</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKa25Pa0RMdFNTUk0/view?resourcekey=0-EKCEUDs1jNmsmv3xMl6_Xw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKa25Pa0RMdFNTUk0&resourcekey=0-EKCEUDs1jNmsmv3xMl6_Xw" width="240" alt="1982 - M480C - P02 - 1-1.jpg"></a><br><sub>1982|15 · P02 - 1-1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKUGFvbl9hN2JwNms/view?resourcekey=0-KIzIIh40930GC0aPVF83lA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKUGFvbl9hN2JwNms&resourcekey=0-KIzIIh40930GC0aPVF83lA" width="240" alt="1982 - M480C - P03 - 1-2.jpg"></a><br><sub>1982|15 · P03 - 1-2</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKOHJSalRkRmNYSzA/view?resourcekey=0-ipBYU0Xk96zBWh-wOns5dw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKOHJSalRkRmNYSzA&resourcekey=0-ipBYU0Xk96zBWh-wOns5dw" width="240" alt="1982 - M480C - P04 - 2-1.jpg"></a><br><sub>1982|15 · P04 - 2-1</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKUmMzYy0xZkxPYVE/view?resourcekey=0-owHQbZEGEdb9RHEFSf5bVA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKUmMzYy0xZkxPYVE&resourcekey=0-owHQbZEGEdb9RHEFSf5bVA" width="240" alt="1982 - M480C - P05 - 2-2.jpg"></a><br><sub>1982|15 · P05 - 2-2</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKRVRodTlHczdKbUU/view?resourcekey=0-DhnOB3GI-DxiDsGGmpGwRw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKRVRodTlHczdKbUU&resourcekey=0-DhnOB3GI-DxiDsGGmpGwRw" width="240" alt="1982 - M480C - P06 - 2-3.jpg"></a><br><sub>1982|15 · P06 - 2-3</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNDkyTEFLQXFjeWM/view?resourcekey=0-jjs58HNxYbLww5xrKIu7HQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNDkyTEFLQXFjeWM&resourcekey=0-jjs58HNxYbLww5xrKIu7HQ" width="240" alt="1982 - M480C - P07 - 2-4.jpg"></a><br><sub>1982|15 · P07 - 2-4</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKQmIzVGtfUVViYWc/view?resourcekey=0-ZE6QeU4eb2KbvK-Jy-eAkw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKQmIzVGtfUVViYWc&resourcekey=0-ZE6QeU4eb2KbvK-Jy-eAkw" width="240" alt="1982 - M480C - P08 - 2-5.jpg"></a><br><sub>1982|15 · P08 - 2-5</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKUlZabDdLeHQ4WEE/view?resourcekey=0-GpDVy0gnRnHQ7cHdwKgnUw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKUlZabDdLeHQ4WEE&resourcekey=0-GpDVy0gnRnHQ7cHdwKgnUw" width="240" alt="1982 - M480C - P09 - 3-1.jpg"></a><br><sub>1982|15 · P09 - 3-1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZ2ZCSEF3SWdiUU0/view?resourcekey=0-FjGL_Of794ULFKu_QnMzHg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZ2ZCSEF3SWdiUU0&resourcekey=0-FjGL_Of794ULFKu_QnMzHg" width="240" alt="1982 - M480C - P10 - 3-2.jpg"></a><br><sub>1982|15 · P10 - 3-2</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWlBFWUdpX0x4MVE/view?resourcekey=0-OLBUZms1hbdQ42RA6Ejo3g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWlBFWUdpX0x4MVE&resourcekey=0-OLBUZms1hbdQ42RA6Ejo3g" width="240" alt="1982 - M480C - P11 - 4-1.jpg"></a><br><sub>1982|15 · P11 - 4-1</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKajlTc3REWHMyZG8/view?resourcekey=0-SrOjncxhVZyHdRiLaLzCYw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKajlTc3REWHMyZG8&resourcekey=0-SrOjncxhVZyHdRiLaLzCYw" width="240" alt="1982 - M480C - P12 - 4-2.jpg"></a><br><sub>1982|15 · P12 - 4-2</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNFQtd1ZJQk53WTA/view?resourcekey=0-8LXM4KIuBV1awZ7wANnSiA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNFQtd1ZJQk53WTA&resourcekey=0-8LXM4KIuBV1awZ7wANnSiA" width="240" alt="1982 - M480C - P12 - 4-3.jpg"></a><br><sub>1982|15 · P12 - 4-3</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKYWpPOUhsU3VJWFk/view?resourcekey=0-5_EJFqbiIVUlrx781TQb5Q" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKYWpPOUhsU3VJWFk&resourcekey=0-5_EJFqbiIVUlrx781TQb5Q" width="240" alt="1982 - M480C - P13 - 4-4.jpg"></a><br><sub>1982|15 · P13 - 4-4</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKam50SEJvWGNNa00/view?resourcekey=0-kD2Hp90cjqCtLf1Fjj0CZg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKam50SEJvWGNNa00&resourcekey=0-kD2Hp90cjqCtLf1Fjj0CZg" width="240" alt="1982 - M480C - P14 - 4-5.jpg"></a><br><sub>1982|15 · P14 - 4-5</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKeHJESXR5Z2dkck0/view?resourcekey=0-KENLwqINkVHbIGKf2JBxGg" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKeHJESXR5Z2dkck0&resourcekey=0-KENLwqINkVHbIGKf2JBxGg" width="240" alt="1982 - M480C - P15 - 4-6.jpg"></a><br><sub>1982|15 · P15 - 4-6</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKZldZUkJRWWxTLVk/view?resourcekey=0-NfYZhkFblffdDZyEL1IuDw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKZldZUkJRWWxTLVk&resourcekey=0-NfYZhkFblffdDZyEL1IuDw" width="240" alt="1982 - M480C - P16 - 4-7.jpg"></a><br><sub>1982|15 · P16 - 4-7</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKaEpYbU8xRTNLcDQ/view?resourcekey=0-cR6i8GCJp_gB0Kms3IJThA" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKaEpYbU8xRTNLcDQ&resourcekey=0-cR6i8GCJp_gB0Kms3IJThA" width="240" alt="1982 - M480C - P17 - 4-8.jpg"></a><br><sub>1982|15 · P17 - 4-8</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKNzVaM3FrcDhucWc/view?resourcekey=0-0xmRIlHHDUHR5W9y4poY4g" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKNzVaM3FrcDhucWc&resourcekey=0-0xmRIlHHDUHR5W9y4poY4g" width="240" alt="1982 - M480C - P19 - 6-1.jpg"></a><br><sub>1982|15 · P19 - 6-1</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKYVNtQVlVb1J6Ulk/view?resourcekey=0-DLNuZR7iFUAUqJEklj3Afw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKYVNtQVlVb1J6Ulk&resourcekey=0-DLNuZR7iFUAUqJEklj3Afw" width="240" alt="1982 - M480C - P20 - 6-2.jpg"></a><br><sub>1982|15 · P20 - 6-2</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKMTRpS3V4cFZMWGM/view?resourcekey=0-KHyuITO2p6bVB4dclqwNhw" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKMTRpS3V4cFZMWGM&resourcekey=0-KHyuITO2p6bVB4dclqwNhw" width="240" alt="19xx - M480C - DOC - L1202A - P16 - 11-4.jpg"></a><br><sub>19xx - M480C - DOC - L1202A - P16 - 11-4</sub></td><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/0B0yR0b5T78SKWEh5NUxNdUMtdDQ/view?resourcekey=0-aN8Pm3MtXS5DftM3C-LdBQ" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=0B0yR0b5T78SKWEh5NUxNdUMtdDQ&resourcekey=0-aN8Pm3MtXS5DftM3C-LdBQ" width="240" alt="19xx - M480C - DOC - L1202A - P17 - 11-5.jpg"></a><br><sub>19xx - M480C - DOC - L1202A - P17 - 11-5</sub></td></tr>
</table>

## KiCad

_KiCad: a schematic (`.kicad_sch`) traced from each electrical drawing, the module symbol (`.kicad_sym`) and its PCB projects. Traced schematics are the line work only: redraw with symbols over them._

- [1982 - M480C - 480-01-002 - CUE-SOLO SOLO CONTROL CONTROL COMMON ISSU.kicad_sch](KICAD/1982%20-%20M480C%20-%20480-01-002%20-%20CUE-SOLO%20SOLO%20CONTROL%20CONTROL%20COMMON%20ISSU.kicad_sch)
- [1982 - M480C - Input Module (2) p23.kicad_sch](KICAD/1982%20-%20M480C%20-%20Input%20Module%20(2)%20p23.kicad_sch)
- [1982 - M480C - Input Module p23.kicad_sch](KICAD/1982%20-%20M480C%20-%20Input%20Module%20p23.kicad_sch)
- [1982 - M480C - M480C - 1202-01-002 - 400 MON MUTE CONTROL COLO HON 1 HOM - FUNCTIONAL.kicad_sch](KICAD/1982%20-%20M480C%20-%20M480C%20-%201202-01-002%20-%20400%20MON%20MUTE%20CONTROL%20COLO%20HON%201%20HOM%20-%20FUNCTIONAL.kicad_sch)
- [1982 - M480C - M480C - 1202-01-002 T1202A M480C(1) - DOCUMENT.kicad_sch](KICAD/1982%20-%20M480C%20-%20M480C%20-%201202-01-002%20T1202A%20M480C(1)%20-%20DOCUMENT.kicad_sch)
- [1982 - M480C - P23 - Schematic.kicad_sch](KICAD/1982%20-%20M480C%20-%20P23%20-%20Schematic.kicad_sch)
- [19xx - M480C - DOC - 1202-02-017 - POSTS CHASSIS GROUND.kicad_sch](KICAD/19xx%20-%20M480C%20-%20DOC%20-%201202-02-017%20-%20POSTS%20CHASSIS%20GROUND.kicad_sch)
- [M480C - P22 - Functional Diagram.kicad_sch](KICAD/M480C%20-%20P22%20-%20Functional%20Diagram.kicad_sch)
- [M480C.kicad_sym](KICAD/M480C.kicad_sym)

---
Archive: Anthony Peter Kuzub · [WBSps.ca](https://WBSps.ca) · [WBSps.Kuzub.com](https://WBSps.Kuzub.com)
