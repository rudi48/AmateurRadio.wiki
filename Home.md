1.  1.  master-page:DockStarTemplate

2.  format wiki

3.  language en

\|\|\<tablestyle=\"float: right; margin: 0px;\"style=\"padding: 0.5em;
border: 0px none; font-size: 100%;\"\>\<`<TableOfContents>`{=html}\>
\|\|

/!\\ \~+**Vorläufig / Preliminary, work in progress**+\~ /!\\

1.  1.  [translated English version by
        google](https://translate.google.de/translate?sl=de&tl=en&js=y&prev=_t&hl=de&ie=UTF-8&u=http%3A%2F%2Fwww.rudiswiki.de%2Fwiki9%2FYanaVNA-BT&edit-text=&act=url "wikilink")

[Translate (Übersetzte) with
Google](https://translate.google.de/translate?hl=de&tab=wT&sl=en&tl=de&u=https%3A%2F%2Fwww.rudiswiki.de%2Fwiki9%2FnanoVNA "wikilink")

/!\\ If you mouse **click** on a **picture** it will be **expanded**.
You can go back to the web page with the **back arrow** of your web
browser.

NanoVNA
-------

A low cost **Vector Network Analyser** shows up on <https://amazon.de>
and some other usual places. It works from 50 KHz up to 900 MHz, the
**dynamic range** lowers at the higher frequencies.

The **main description** is here
[NanoVNA](https://github.com/ttrftech/NanoVNA "wikilink").

For more **nanoVNA applications** look
[here](nanoVNA-Applications "wikilink"), e.g.:

-   [RF Demo Kit with 18 Test
    Fields](nanoVNA-Applications#RF_Demo_Kit "wikilink")
-   [Coax\_Cable\_Impedance
    measurements](nanoVNA-Applications#Coax_Cable_Impedance "wikilink")
-   [Crystal\_measurement](nanoVNA-Applications#Crystal_measurement "wikilink")
-   [WSPR\_Audio\_Filter development and
    measurement](nanoVNA-Applications#WSPR_Audio_Filter "wikilink")
-   [SMA\_Torque\_Wrench\_Review](nanoVNA-Applications#SMA_Torque_Wrench_Review "wikilink")

A very good [web page](http://www.jh4vaj.com/archives/13425 "wikilink")
about the nanoVNA is unfortunately in Japanese, but can be easily
**translated in the local language** via Web-browser
[Chrome](https://www.google.com/intl/de_de/chrome/ "wikilink").

Unfortunately there are **different version** available, also the
accessory package could be different. You should look for the following
points:

1.  With battery (Li-Ion, 400 - 500 mAh)
2.  With 2 pieces 30 - 70 cm coax cable with SMA plugs
3.  USB-C cable
4.  SMA calibration set, Open, Short and 50 Ohm load
5.  SMA female-female adapter

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_black-Clone_DSC08115.jpg|attachment:nanoVNA_black-Clone_DSC08115.jpg|width="400"}}`{=mediawiki}](attachment:nanoVNA_black-Clone_DSC08115.jpg "wikilink")
\|\|

A shielding is not necessary.

See a **photo** of the black version on the right.

A good housing can be [3D
printed](https://www.thingiverse.com/thing:3818979 "wikilink"), see the
**photo** on the right.

I like to collect and document all useful informations about that
**NanoVNA**.

**Specification:**

-   Product Name: Vector Network Analyzer
-   Color: As picture shown
-   Measurement frequency: 50KHz \~ 300MHz (50KHz -900MHz, enable
    extended firmware)

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Housing_3818979_DSC08123.jpg|attachment:nanoVNA_Housing_3818979_DSC08123.jpg|width="400"}}`{=mediawiki}](attachment:nanoVNA_Housing_3818979_DSC08123.jpg "wikilink")
\|\|

-   RF output: -13dbm (maximum -9dbm)
-   RF input CH1: maximum -14dBm caused by the mixer SA612 IP3 point
-   Frequency accuracy: \<0.5ppm
-   Measurement range: 70dB (50kHz-300MHz), 50dB (300M-600MHz), 40dB
    (600M-900MHz) enable extended firmware)
-   Port SWR: \< 1.1
-   Display: 2.8 inch TFT (320 x240, touch screen)
-   USB interface: USB type-C
-   Communication mode: CDC (serial)
-   Power: USB 5V 120mA, built-in 400mAh battery, maximum charging
    current 0.8A
-   Number of calibration points: 101 (fixed)
-   Number of scanning points: 101 (fixed)
-   Display Tracking: 4, Marking: 4, Setting Save: 5
-   PCB: 54 mm x 85.5 mm x 11 mm/2.12\" x 3.36\" x 0.43\" (without
    connectors, switches)

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_DFU-jumper_DSC08119.jpg|attachment:nanoVNA_DFU-jumper_DSC08119.jpg|width="400"}}`{=mediawiki}](attachment:nanoVNA_DFU-jumper_DSC08119.jpg "wikilink")
\|\|

-   Measuring S parameters, voltage standing wave ratio, phase, delay,
    Smith chart\...
-   Push button/Jog switch: operate menu
-   LED\'s
    -   Green: Power ON
    -   Green: Battery full

On the right side you see a **picture** of the board.

Since June 2019 there is also a [news
group](https://groups.io/g/nanovna-users "wikilink") for information
exchange and useful **documentation** and a **wiki**. You have to
**create an acount** in order to access the **news group**.

There is a complete **tutorial** and getting started **manual** for the
use of the **nanoVNA** in German and English from [Gunthard Kraus
DG8DB](http://www.gunthard-kraus.de/ "wikilink"), (54 pages, including 5
practical examples), numbered V1.4.2 for the NanoVNA-saver Version
0.2.0.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA-2_Calibration_S11-open.PNG|attachment:nanoVNA-2_Calibration_S11-open.PNG|width="640"}}`{=mediawiki}](attachment:nanoVNA-2_Calibration_S11-open.PNG "wikilink")
\|\|

### Software NanoVNA {#software_nanovna}

There is also a Windows software **NanoVNA** version 1.03 for easier
usage, and also storing the data as **Touchstone** files, with specific
extensions e.g. .s1p and .s2p.

Windows 10 does have a **serial port** driver already on board.

The **screenshot** on the right shows a curve from a S11 (reflection,
open) **calibration**.

#### NanoVNA usage {#nanovna_usage}

-   Connect the nanoVNA board via USB cable to a Windows 10 PC.
-   Power ON the nanoVNA via switch, Windows will install a serial
    driver.
-   Start program nanoVNA, Select the proper Windows **Port Name**.
-   Click on button **Connect**.
-   For a first test click on button **Get Data** and see if you get a
    curve.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:Attenuators_6dB_DSC08104.jpg|attachment:Attenuators_6dB_DSC08104.jpg|width="400"}}`{=mediawiki}](attachment:Attenuators_6dB_DSC08104.jpg "wikilink")
\|\|

### Attenuator

For some applications you need 6 - 10 dB **attenuators** for the needed
frequency range.

You can either buy them (about 4.20 EUR on Ebay, 0 - 6 GHz) or if you
want to have it quick, and have the parts, you can build your own, which
must not be worse compared to a commercial one.

The resistor (SMD 0805) values are shown on the **photo** on the right.

.

.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:LTDZ_coax_cables_DSC08126.jpg|attachment:LTDZ_coax_cables_DSC08126.jpg|width="400"}}`{=mediawiki}](attachment:LTDZ_coax_cables_DSC08126.jpg "wikilink")
\|\|

### SMA cables {#sma_cables}

The detailed data of the shown coax cables see
[SpectrumAnalyzer\_LTDZ\#SMA\_cable](SpectrumAnalyzer_LTDZ#SMA_cable "wikilink")

See the **picture** on the right side, which shows all mentioned coax
cables.

The **semi rigid** coax cables have very low loss, but are primarily
used to box internal connections.

The best coax cables for **measuring** is in my opinion **RG316**.

Some hints from Tom DG8SAQ regarding **measurements cables**. When I did
use [VNAs](VNAs "wikilink") professionally in a big lab, I did two
things before I started taking serious measurements with a set of
measurement cables.

1.  **I pulled at the connectors**. Sometimes, they would come off. Then
    the cable was dumped to the trash.
2.  **I wobbled at the cables** while doing a measurement. If the
    measurement results changed then again the cables went to the trash
    can. Most **sensitive** to mechanical stress is an **S11
    measurement** of a good load. But note that **anything below -40
    dB** for this measurement is **insignificant**.

### Calibration

All **Vector Network Analyzers** need to be **calibrated**.

Compared with a **Scalar** Network Analyzer the **phase** (0 - 360
degree) of the radio frequency comes into the game. While at **1 GHz**
the wave length is **300 mm**, one degree is less than a **Millimeter**.

/!\\ **So, we have to take care about a Millimeter length!**

Because measuring just at the **SMA connector** is not practical,
usually a flexible coax cable (20 - 50 cm) is used. Therefore the
**calibration** must be made at the **end of the coax cable**. This is
now your **Reference plane**.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Calibration-Tools_DSC08149.jpg|attachment:nanoVNA_Calibration-Tools_DSC08149.jpg|width="400"}}`{=mediawiki}](attachment:nanoVNA_Calibration-Tools_DSC08149.jpg "wikilink")
\|\|

Usually the necessary parts come with the **nanoVNA**. See the
**picture** on the right.

-   **Coax cables**: for a connection to a **test object** (jig) you
    need **two paired** coax cables with a length of about **30 - 70
    cm** each.
-   **Open**: Because the often delivered **Open SMA part** is not good
    suited it is better to use a **female-female** adapter instead. The
    reason is, that the **Open SMA part** does not have a good coax
    structure.
-   **Short**: In this case the delivered part is usually OK. In order
    to protect the thread from wear, a permanent **female-female**
    adapter is recommended.
-   **Load 50 Ohm**: This resistor should have a **tolerance** of better
    than **2%**. In order to protect the thread from wear, a permanent
    **female-female** adapter is recommended.
-   **Through**: In this case two coax cables are connected with an
    **female-female** adapter, between **CH0 and CH1** of the nanoVNA.
-   **Isolate**: In this case at **CH0** a coax cable with the **50 Ohm
    Load** must be connected. The other coax cable must be connected to
    **CH1**, best with another **50 Ohm Load** resistor. The quality
    must not be very good, a home made version with a **SMA socket** and
    two **SMD 0805 1% 100 Ohm resistors** soldered in parallel should do
    it.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Screen_ch_CH0-50Ohm-Load.png|attachment:nanoVNA_Screen_ch_CH0-50Ohm-Load.pngg|width="480"}}`{=mediawiki}](attachment:nanoVNA_Screen_ch_CH0-50Ohm-Load.png "wikilink")
\|\|

The **screen capture** on the right shows a **CH0 S11** (Reflection) of
the **50 Ohm Load** resistor **after calibration** (101 points).

In order for better reading I have it expanded by a **factor of 2** (640
pixel wide).

On the left side of the screen you see the **Calibration Status Cn
DRSTX** in vertical writing, if a calibration **was already made**
(saved).

-   **C0**: Calibration **OK, location 0** (**default** at power up)
-   **c0**: Measuring out of the calibration **frequency range**
-   **D: Directivity**
-   **R: Reflection Tracking**
-   **S: Source Match**
-   **T: Transmission Tracking**
-   **X: Isolation**

The little **green spot** in the center of the **Smith Chart** shows a
very good calibration.

The **yellow curve** S11 represents how much power is reflected from the
**Load**, and hence is known as the reflection coefficient or **return
loss** (in dB). If S11 = 0 dB, then all the power is reflected. The
higher the dB value, the better is the impedance match. This value is a
bit noisy on the screen.

-   Up to 300 MHz the **return loss** is about below 50 dB.
-   Between 300 to 600 MHz the **return loss** is about below 40 dB.
-   Between 600 to 900 MHz the **return loss** is about below 30 dB.
-   Considering an **antenna**, a **return loss** of more than 30 dB is
    still a very good value (SWR 1:1.06 = 0.1% of reflected power).

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Screen_ch_Calibration-900MHz.png|attachment:nanoVNA_Screen_ch_Calibration-900MHz.png|width="480"}}`{=mediawiki}](attachment:nanoVNA_Screen_ch_Calibration-900MHz.png "wikilink")
\|\|

The **screen capture** on the right shows a **CH0 - CH1 Through** after
calibration.

It is obvious, that the **input impedance** of the nanoVNA **CH1 input**
does not perfect match the **50 Ohm Load resistor**. But how much?
**About 1.8%**. That is not bad, compared with **reactance difference**.

-   Up to 300 MHz the **return loss** is about below 27 dB \<\
    \>(Reflection \< 5%).
-   Between 300 to 600 MHz the **return loss** is about below 18 dB
    (Reflection \< 13%).
-   Between 600 to 900 MHz the **return loss** is about below 14 dB
    (Reflection \< 20%).

The actual settings for the **Reference Plane** are:

-   C0: 50 cm RG316
-   C1: Testboard
-   C2: NanoVNA SMA

### 50 Ohm measuring {#ohm_measuring}

In order to measure the **50 Ohm** values more accurate, without a
R-Bridge, a **Current-Voltage** measuring could be done. What does you
need for?

1.  A **Current meter** with minimum 4 digits and full scale of 40 - 60
    mA.
2.  A **Volt meter** with minimum 4 digits and full scale of 2 - 4 V.
3.  A stable **voltage source** about 2 - 3 VDC.
4.  A SMA male plug to connect.
5.  Some wires and clips to connect.
6.  The + of the voltage source is connected to the + of the current
    meter.
7.  The - of the current meter is connected to the center pin of the SMA
    plug, and the + of the volt meter.
8.  The - of the voltage source is connected to the GND of the SMA plug
    and the - of the volt meter.

In my case I have a multimeter with **60 mA full scale** for the current
measuring. The volt meter is a multimeter with **4 V full scale**. Now
to the measurements:

-   50 Ohm Load SMA: 57.00 mA, 2.891 V -\> 50.72 Ohm, +1,44%
-   NanoVNA CH0 Input SMA: 58.68 mA, 2.889 V -\> 49.23 Ohm, -1.54%
-   NanoVNA CH1 Input SMA: 57.69 mA, 2.892 V -\> 50.13 Ohm, +0,26%

I am aware that the Ohm values are not precise to the 4th digit, but the
**differences** should be OK. Unfortunately the **difference** CH0 input
to the 50 Ohm load is in the opposite direction from 50 Ohm, it is about
**3% mismatch**. That is compensated by the calibration.

### SDR-Kits Testboard {#sdr_kits_testboard}

From company
[SDR-Kits](https://www.sdr-kits.net/DG8SAQ-VNWA-Testboard-kit "wikilink")
you can buy a very useful **Testboard**. Fortunately the
**documentation** can be downloaded from the web page, so you are able
to make a **home made version**. See the **picture** below.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Testboard_50R_DSC08154.jpg|attachment:nanoVNA_Testboard_50R_DSC08154.jpg|width="900"}}`{=mediawiki}](attachment:nanoVNA_Testboard_50R_DSC08154.jpg "wikilink")
\|\| \...\...\....\<\
\> With the very useful Python software
[nanoVNA-saver](https://github.com/mihtjel/nanovna-saver/releases/latest "wikilink")
you can calibrate more detailed, e.g. with **505 points** instead of the
standard **101 points**. See below a diagram of the **50.0 Ohm Load** in
the **Testboard**, calibrated with **505 points**.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Testboard_Calibration_50R_small.png|attachment:nanoVNA_Testboard_Calibration_50R_small.png|width="920"}}`{=mediawiki}](attachment:nanoVNA_Testboard_Calibration_50R_small.png "wikilink")
\|\|

. \<\
\> That can be even **improved** by **Calibration Settings**
(compensation). With the **Load Settings**:

-   Inductance: 2000e-12 H, because at 900 MHz the **impedance** was
    **capacitive** (lower part)
-   Offset: -60 ps, because at 900 MHz the **curve trend** was in the
    direction to **Open** (right border)

See the **diagram** below. The S11 **Return Loss** was improved at **900
MHz by about 10 dB**.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Testboard_Calibration_50R-Setting-Testboard_small.png|attachment:nanoVNA_Testboard_Calibration_50R-Setting-Testboard_small.png|width="920"}}`{=mediawiki}](attachment:nanoVNA_Testboard_Calibration_50R-Setting-Testboard_small.png "wikilink")
\|\|

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA-saver13_Calibration_Testboard.png|attachment:nanoVNA-saver13_Calibration_Testboard.png|width="644"}}`{=mediawiki}](attachment:nanoVNA-saver13_Calibration_Testboard.png "wikilink")
\|\|

.

For an easier finding of the **Calibration Setting** fields have a look
at the **Calibration window** on the right.

For a better remembering of the **Calibration File Name** I put it in
the **Notes** field.

In order to enter **Calibration standards** settings, you have to remove
the **mark** in the field **Use ideal values**.

Then enter in the block **Load** the settings:

-   **Inductance (H(e-12))**: 2000
-   **Offset Delay (ps)**: -60

In the field **Saved settings** it is good practice to set a name, in my
case **Testboard**.

With a click on the button **Save** the settings are stored for the next
use.

At the next use select at **Saved settings** in the **name field** the
**name of your settings**. Then click on **Load**.

In nanoVNA-saver version 0.1.3 it happened to me, that after clicking on
button **Load**, no settings appeared in the fields. Clicking on the two
fields made them visible.

.

### PC Software {#pc_software}

There are several free PC program available, most are for Windows, but
there is also a **Multiplatform** program nanoVNA-saver.

#### nanoVNA-saver {#nanovna_saver}

nanoVNAS-aver is available on
[latest](https://github.com/mihtjel/nanovna-saver/releases/latest "wikilink").
It can be used on Windows, Linux, MacOS (Python 3 based). A pre-compiled
version of Windows is also available, Click **nanovna-saver.v0.1.3.exe**
to download the packaged **windows** version. More information is on
[GitHub](https://github.com/mihtjel/nanovna-saver "wikilink").

Launch the downloaded file and the software will launch directly (no
installation required). On first boot, you may get a security warning
from Windows. In this case, click **Detailed Information** and click the
**Execute** button.

For the first use connect the NanoVNA unit with the USB cable and turn
on the power. Windows should have given a [COMx](COMx "wikilink") port
to the NanoVNA.

Start NanoVNA-Saver. The connection between NanoVNA-Saver and NanoVNA
itself is done by **Serial port control** at the lower left of
NanoVNA-Saver. The COM port to which the NanoVNA unit is connected
should be automatically recognized. If you start NanoVNA-Saver before
turning on the power, it will not be recognized automatically, so press
the **Rescan** button to recognize the port. When the COM port is
recognized, press the **Connect to NanoVNA** button. This links to the
USB connection. After that, it obtains data from the NanoVNA and draws
graphs.

If just the **50 Ohm Load** is connected to channel **CH0**, you get an
**S11 drawing** like the one below.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA-saver13_Calibration_Smith-Diagram.png|attachment:nanoVNA-saver13_Calibration_Smith-Diagram.png|width="920"}}`{=mediawiki}](attachment:nanoVNA-saver13_Calibration_Smith-Diagram.png "wikilink")
\|\|

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA-saver13_Calibration_Marker.png|attachment:nanoVNA-saver13_Calibration_Marker.png|width="400"}}`{=mediawiki}](attachment:nanoVNA-saver13_Calibration_Marker.png "wikilink")
\|\|

.

When the **Connect to NanoVNA** button is pressed, the current **sweep
range** (frequency) is read from the NanoVNA main unit, and displayed in
the block **Sweep control**.

To change the sweep range, simply write the desired frequency in this
field, but the **Hz unit** is a bit cumbersome. In that case, use **M or
K** for ease (upper case). This is the same as the input method on the
NanoVNA main unit.

By a click on the **Sweep button** you start a new sweep.

An important field is **Segments**. Because NanoVNA sweep length is 101
points (frequencies) only, NanoVNA-saver can collect **several
segments** for one sweep in NanoVNA-saver. In case of the shown diagram,
**5 segments** are used.

Another good feature are the **markers**. Once selected, they can be
moved in the diagram with the mouse.

Each marker data is evaluated and listed, as shown in the **right
chart**.

#### [NanoVNASharp](NanoVNASharp "wikilink")

[NanoVNASharp MOD
v3](https://groups.io/g/nanovna-users/topic/36316642 "wikilink") by QRP
RX

-   CAPTURE button gets screenshot from NanoVNA
-   Communication layer now works more reliably
-   Improved error handling
-   Calibration now works as expected, added RESET button
-   Improved user interface for calibration (button highlighting, etc)
-   Fixed frequency setup issues
-   Improved S1P and S2P export
-   Improved support for different firmware versions
-   Firmware version detect and display in the app title
-   [MATLAB
    scripts](https://groups.io/g/nanovna-users/message/5894 "wikilink")
-   Originally provided by Hugen without source; binary available on
    [Google
    Drive](https://drive.google.com/drive/folders/1IZEtx2YdqchaTO8Aa9QbhQ8g_Pr5iNhr "wikilink")
-   [YouTube
    video](https://www.youtube.com/watch?v=zw7Dp1nwvD8 "wikilink")
-   [more from Tomi
    Engdahi](http://www.epanorama.net/newepa/2019/08/11/nanovna-handheld-vector-network-analyzer-vna/ "wikilink")

#### TAPR VNA {#tapr_vna}

-   [groups.io folder, from
    Erik](https://groups.io/g/nanovna-users/files/NanoVNA%20PC%20Software/TAPR%20VNA "wikilink")
-   [Source code on
    Github](https://github.com/erikkaashoek/Tapr-VNA "wikilink")

#### Python, from Hugen {#python_from_hugen}

There is a nice **Multiplatform, command line** Python3 program for
basic usage. You find the archive in
[python.zip](https://drive.google.com/drive/folders/1IZEtx2YdqchaTO8Aa9QbhQ8g_Pr5iNhr "wikilink").

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_python_plot-50-Ohm.png|attachment:nanoVNA_python_plot-50-Ohm.png|width="320"}}`{=mediawiki}](attachment:nanoVNA_python_plot-50-Ohm.png "wikilink")
\|\|

    $ python3 nanovna.py -help
    Usage: nanovna.py: [options]

    Options:
      -h, --help            show this help message and exit
      -f FILE, --file=FILE  read from FILE
      -r RAWWAVE, --raw=RAWWAVE
                            plot raw waveform
      -p, --plot            plot rectangular
      -s, --smith           plot smith chart
      -L, --polar           plot polar chart
      -D, --delay           plot delay
      -G, --groupdelay      plot groupdelay
      -W, --vswr            plot VSWR
      -H, --phase           plot phase
      -U, --unwrapphase     plot unwrapped phase
      -T, --timedomain      plot TDR
      -c, --scan            scan by script
      -P PORT, --port=PORT  port
      -d DEV, --dev=DEV     device node
      -F FREQ, --frequency=FREQ
                            frequency
      -g GAIN, --gain=GAIN  gain (0-95)
      -O OFFSET, --offset=OFFSET
                            offset frequency
      -S STRENGTH, --strength=STRENGTH
                            drive strength(0-3)
      -v, --verbose         verbose output
      -l, --filter          apply IF filter on raw wave plot
      -C FILE, --capture=FILE
                            capture current display to FILE

    # Example plot
    $ python3 python/nanovna.py -p
    # see the diagram on the right.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_edy555-7_crystal-8MHz-Tee_5Hz.png|attachment:nanoVNA_edy555-7_crystal-8MHz-Tee_5Hz.png|width="480"}}`{=mediawiki}](attachment:nanoVNA_edy555-7_crystal-8MHz-Tee_5Hz.png "wikilink")
\|\|

**Example display capture** of a 8.0 Mhz crystal in **Tee connect**, see
on the right side.

    # Display capture
    $ python3 python/nanovna.py -C nanoVNA_edy555-7_crystal-8MHz-Tee_5Hz.png

Unfortunately I had to edit the **USB address** in Python3 program
**nanovna.py**, see:

    # line 356
        nv = NanoVNA(opt.device or '/dev/cu.usbmodem401')
    # must be
        nv = NanoVNA(opt.device or '/dev/cu.usbmodem4001')

### Measurement Examples {#measurement_examples}

#### SW Windom Antenna 80m {#sw_windom_antenna_80m}

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA-saver_Windom-80m-small.png|attachment:nanoVNA-saver_Windom-80m-small.png|width="920"}}`{=mediawiki}](attachment:nanoVNA-saver_Windom-80m-small.png "wikilink")
\|\| .\<\
\> A previous measuring of the
[WindomAntennaFD4](WindomAntennaFD4 "wikilink") with the
[VA5](https://www.sdr-kits.net/VA5-Antenna-Analyzer-Kit "wikilink")
Vector Antenna Analyzer showed comparable results.

It is very nice to include in the graph a vertical **gray bar** which
spans the radio amateur **frequency band**.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:Ecoflex15_SMA_IMG_1685.jpg|attachment:Ecoflex15_SMA_IMG_1685.jpg|width="400"}}`{=mediawiki}](attachment:Ecoflex15_SMA_IMG_1685.jpg "wikilink")
\|\|

#### [SimSmith](SimSmith "wikilink") Coax Cable S11 {#simsmith_coax_cable_s11}

In order to compare **S11** reflection **measurement** and
**simulation** with program
[SimSmith](https://w0qe.com/SimSmith.html "wikilink") I used 2 **open
end** coax cables with SMA plug to show the effect of **cable loss**.

The used coax cables are:

1.  **RG316**, 100 cm long, attenuation **86 dB/100 m**
2.  similar [Ecoflex
    15](https://www.koax24.de/produktinfos/koaxialkabel/koaxialkabel-50-ohm/140-150mm-gr7/ecoflex-15.html "wikilink"),
    116 cm long, attenuation **10 dB/100 m**, see the **picture** on the
    right. The coax cable was an old surplus part, and adopted to a
    **SMA plug**.

After **calibration** direct at the **nanoVNA CH0 SMA female plug**, a 1
m coax cable connected to the reference plane with **open** at its other
end, should give **perfect circles spiraling inwards** in the smith
chart, see below.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA2_C1_RG316-100cm.png|attachment:nanoVNA2_C1_RG316-100cm.png|width="480"}}`{=mediawiki}](attachment:nanoVNA2_C1_RG316-100cm.png "wikilink")
\|\|

Compared with the measured **101 points** of the **nanoVNA**, the curve
in the*\' nanoVNA-saver program*\' looks much smoother with **505
points**. See the*\' picture*\' on the right and below.

What also is measured by the Python3 program
[nanovna-saver.py](https://github.com/mihtjel/nanovna-saver "wikilink")
is the **TDR** (Time Domain Reflectometry) **cable length** shown on the
left side of the window. In this case **1.004 m**, which is correct.
Before the measurement you have to define via menu the **velocity
factor** of the specific type of the coax cable, in this case **0.695**.

In the program nanoVNA-saver **no extra calibration** was used.

The diagram **nanoVNA2\_RG316-100cm-900MHz-RL.png** below shows the
measurement of a **100 cm RG316** coax cable with **SMA male plugs**.
The **calibration** of the nanoVNA was made at the **CH0 female plug**,
and saved in **C1**. The measured **Return Loss** of 1.82 dB fits good
to the **theory** of 1.78 dB.

    # RG316 100 cm   SMA plug
    2 x 0.86 dB + 2 x 0.03 dB = 1.78 dB

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA2_RG316-100cm-900MHz-RL.png|attachment:nanoVNA2_RG316-100cm-900MHz-RL.png|width="920"}}`{=mediawiki}](attachment:nanoVNA2_RG316-100cm-900MHz-RL.png "wikilink")
\|\| .

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA2_RG316-100cm-900MHz-TDR.png|attachment:nanoVNA2_RG316-100cm-900MHz-TDR.png|width="920"}}`{=mediawiki}](attachment:nanoVNA2_RG316-100cm-900MHz-TDR.png "wikilink")
\|\| .

Below is the **!SimSmith** simulation of the previous coax cable setup.
To me it looks very similar to the previous measurement, so I assume
that my measurement is correct. The coax **cable data** (Mdl) where
found in the !SimSmith data base.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:SimSmith_RG316-100cm-900MHz.png|attachment:SimSmith_RG316-100cm-900MHz.png|width="920"}}`{=mediawiki}](attachment:SimSmith_RG316-100cm-900MHz.png "wikilink")
\|\| .

Next comes a **low loss** rigid coax cable, with measurement and
simulation. Because of the **lower loss** the width of the spiral
boarder is much thinner than in the case before, see below.

What also is measured by the Python3 program nanovna-saver.py is the TDR
(Time Domain Reflectometry) **cable length** shown on the left side of
the window. In this case **1.16 m**, which is correct. Before the
measurement you have to define via menu the **velocity factor** of the
specific type of the coax cable, in this case **0.82**.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:nanoVNA_Ecoflex15-116cm-900MHz.png|attachment:nanoVNA_Ecoflex15-116cm-900MHz.png|width="920"}}`{=mediawiki}](attachment:nanoVNA_Ecoflex15-116cm-900MHz.png "wikilink")
\|\| .

Below is the **!SimSmith** simulation of the previous coax cable setup.
To me it looks very similar to the previous measurement, so I assume
that my measurement is correct. The coax **cable data** (Mdl) where not
found in the !SimSmith data base, therefore inserted manually.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:SimSmith_EcoFlex15-116cm-900MHz.png|attachment:SimSmith_EcoFlex15-116cm-900MHz.png|width="920"}}`{=mediawiki}](attachment:SimSmith_EcoFlex15-116cm-900MHz.png "wikilink")
\|\| .

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:VA5_NanoVNA_Nr2_CH0-input-passive.png|attachment:VA5_NanoVNA_Nr2_CH0-input-passive.png|width="699"}}`{=mediawiki}](attachment:VA5_NanoVNA_Nr2_CH0-input-passive.png "wikilink")
\|\|

#### Input resistance with VA5 {#input_resistance_with_va5}

In order to have a reference I measured with the [Vector Antenna
Analyzer VA5](https://www.sdr-kits.net/VA5_Page "wikilink") the **Input
Resistance** of the **NanoVNA** channel 0 and channel 1.

The VA5 was connected directly with an adapter **BNC to SMA male**.

The NanoVNA was not powered on while the measurement.

.

.

.

The measurement **traces** are:

1.  S11 in dB (Return Loss)
2.  S11 Smith Chart
3.  S11 RealZ
4.  S11 parallel C

.

\|\|\<tablestyle=\"float:right;\"\>[`{{attachment:VA5_NanoVNA_Nr2_CH1-input-passive.png|attachment:VA5_NanoVNA_Nr2_CH1-input-passive.png|width="699"}}`{=mediawiki}](attachment:VA5_NanoVNA_Nr2_CH1-input-passive.png "wikilink")
\|\|

.

.

It surprised me, that the **RealZ** of channel 1 is much lower (38.4
Ohm) than channel 0 (43.2 Ohm) at 600 MHz.

.

.

.

.

.

.

.

.

.

.

.

.

### Firmware

/!\\ USB **Product ID** must be **DF11**, not 0000

-   Reasons to upgrade

1.  1.  TDR (Time Domain Reflectometry) capability in firmware (measure
        coax cable length).
    2.  Operation up to 1500 MHz (at reduced performance).
    3.  Switch into DFU mode without hardware jumper.
    4.  Change from 2 trace to 4 trace firmware (or vice versa).

-   -   no longer needed with Hugen **aa** firmware 0.4.0-3

`   * There you have a bigger font `**`and`**` 4 traces if needed`

1.  1.  better synergy with PC software, e.g. TAPR
        [VNAR4](VNAR4 "wikilink") fast scan
    2.  Enable **electrical delay** setting, see
        [here](https://groups.io/g/nanovna-users/topic/electrical_delay_port/34193944?p=,,,20,0,0,0::recentpostdate%2Fsticky,,,20,2,20,34193944 "wikilink")
        for an explanation

Many special firmware are available elsewhere with different naming, and
without aa versions having larger text.

#### [DiSlord](DiSlord "wikilink")

!DiSlord has made a very good firmware for the nanoVNA, version [1.0.50
Download](https://groups.io/g/nanovna-beta-test/attachment/2644/0/NanoVNA%20v1.0.50.rar "wikilink").

To flash it with **dfu-util** in the **Terminal** (Linux and MacOS):

    # Replace the SPACE character in the file name with _

    # extract archive
    $ unrar e NanoVNA_v1.0.50.rar

    # nanoVNA must be in DFU mode
    $ dfu-util -a 0 -D NanoVNA-H_v1.0.50.dfu

For more details and a **menu map** see
[nanoVNA-FirmwareDiSlord](nanoVNA-FirmwareDiSlord "wikilink")

#### Hugen

-   My favorite, **aa version**
-   !HuGen firmware **naming conventions** and differences from eddy555
    firmware
    -   A typical name is NanoVNA-H\_900\_ch\_20191003.dfu
-   recent **aa** (larger text, 2 trace) firmware **no longer requires
    separate clear memory**.

NanoVNA-H

-   owner or special purpose.
-   eddy555 \"owns\" NanoVNA; !HuGen \"owns\" NanoVNA-H
-   !HuGen originally provided 4 versions for each release date.

900 \<- obsolete

-   most devices can overclock for 900MHz third harmonic.
-   To avoid artifacts with weaker devices, use 800 firmware versions
-   since 20191009, overclock tuning is user-adjustable

aa / ch

-   aa (Antenna Analyzer) limited to 2 traces but usefully larger text.
-   Use ch for 4 traces, but smaller text

20191003

-   date code; newer is not always better (but e.g. 20191009 is better
    than 20191003).
-   Some group messages report bugs.

.dfu

-   format for DFU utilities, e.g. verify that firmware matches USB
    device ID

`   .hex is simpler, lacks ID matching. DFU utility can convert either way.`

differences from eddy555 firmware thanks to QRP

1.  hugen79 firmware has imbalance gain correction, which is missing
    from eddy555 firmware

`2. hugen79 firmware has a little different logic for frequency band/gain change.`\
`3. hugen79 firmware has correct default touch calibration,`

-   -   which works ok with NanoVNA-H hardware even with no touch
        calibration.
    -   eddy555 firmware default touch calibration is incompatible with
        NanoVNA-H hardware;
    -   touch screen calibration is required after installing eddy555
        firmware.

#### [STM32](STM32 "wikilink") programming {#stm32_programming}

On **Windows** [STSW-STM32080
package](https://www.st.com/en/development-tools/stsw-stm32080.html "wikilink")

-   drivers and DFU utilities for managing and installing firmware
-   available
    [here](https://drive.google.com/drive/folders/1IRz6E1wlkRyV0u7sbqj0lhWST-GV1szY "wikilink")
    without registering
    -   [STMicroelectronics](STMicroelectronics "wikilink") wants
        package users to register, then send confirmation to your email
        address for access.
    -   This requires browser cookies for ST\'s website at least
        temporarily enabled\...
    -   Windows installation includes a User Guide
    -    The installer is probably named !DfuSe\_Demo\_V3.0.6\_Setup.exe
        because ST expects their target audience to create firmware
        installers motivated by this.
-   [DfuSe utility
    introduction](http://www.emcu.eu/how-to-program-the-stm32/#DFU "wikilink")
-   Converting other firmware formats to **DFU** format.
    -   !DfuSe\_Demo\_V3.0.6\_Setup.exe also installs !DfuFileMgr.exe
        e.g. in
        -   C:\\Program Files
            (x86)\\STMicroelectronics\\Software\\!DfuSe v3.0.6\\Bin

```{=html}
<!-- -->
```
-   -   First, get e.g. an eddy555 firmware file

`   click e.g. nanovna-firmware-0.2.2.zip to download.`\
`   e.g. in C:\addons `

-   -   Next, unzip it e.g. in C:\\addons\\nanovna-firmware-0.2.2
    -   Next, to convert e.g. that
        C:\\addons\\nanovna-firmware-0.2.2\\build\\ch.bin to DFU format:

`   Launch !DfuFileMgr.exe`\
`   Choose GENERATE DFU from HEX and click OK.`

-   -   **Choose your action:** I want to GENERATE a DFU file from S19,
        HEX or BIN file
    -   Click half way down on the right side.
    -   Navigate to e.g. C:\\addons\\nanovna-firmware-0.2.2\\build\\
    -   Click on e.g. ch.hex, and then Open.
    -   Click Generate\...

`   *  You will be asked to save the file e.g. as eddy555_0.2.2.dfu, and saved it in the same directory.`\
`   *  For message Success for Image for alternate setting..., click OK.`

-   Use e.g.
    C:\\addons\\nanovna-firmware-0.2.2\\build\\eddy555\_0.2.2.dfu to
    flash NanoVNA by !DfuSe Demo 3.0.6.exe

On **Linux** it needs some expertise:

    # Install program
    $ sudo apt-get install dfu-util
    # show the help info
    $ man dfu-util

    # for example Hugen version 0.4.0-3
    $ dfu-util -a 0 -D NanoVNA-H_20191125_AA.dfu

On **MacOS** it needs some expertise:

    # Install program
    $ brew install dfu-util
    # show the help info
    $ man dfu-util

    # for example Hugen version 0.4.0-3
    $ dfu-util -a 0 -D NanoVNA-H_20191125_AA.dfu

**!DfuSe fails?** Use [ST-Link V2
adapter](https://www.ebay.com/itm/381374717427 "wikilink") with **hex
format** to [recover bricked
devices](https://groups.io/g/nanovna-users/topic/34149616 "wikilink")

#### Clearing nanoVNA flash memory {#clearing_nanovna_flash_memory}

-   cleaning settings to default states in **old firmware**, before
    **DFU command** is provided in menu.
-   If the old firmware has a **clearconfig** command:
    -   connect to your NanoVNA with a **Terminal Emulation**, with e.g.
        PuTTY (9600 baud 8N1)
    -   enter **help** to list all supported commands
    -   entering **clearconfig** resets all configuration settings to
        defaults
    -   power nanoVNA **off and on** for default settings to take effect
-   If no **clearconfig** command is provided:
    -   Download
        [DMR-CLEAR\_MEMORY\_DFU.dfu](https://groups.io/g/nanovna-users/files/Firmware/All%20%28known%29%20publicly%20available%20NanoVNA%20DFU%20files%20from%20May%205,%202019%20through%20to%20Sept%2029,%202019/DMR/DMR-CLEAR_MEMORY_DFU.dfu "wikilink")
    -   A *few* firmware installations fail until after first loading
        **DMR-CLEAR\_MEMORY\_DFU.dfu**.
    -   After loading this, your nanoVNA will not again work until after
        installing other firmware.

### Links

#### General

1.  [Manuals, Timing, Ham Radio, Test Equipment,
    KO4BB](http://www.ko4bb.com/getsimple/index.php?id=ham-radio "wikilink")
2.  [Power vs.
    Voltage](http://wera.cen.uni-hamburg.de/DBM.shtml "wikilink")
3.  [Online dBm - Volt
    converter](https://www.random-science-tools.com/electronics/dBm-Watts-volts.htm "wikilink")
4.  [Comment from Vitor CT2JSA to this Spectrum
    Analyzer](https://vma-satellite.blogspot.com/2019/06/new-nwt-clone-appeared-on-banggood-not.html "wikilink")
5.  [Capacitor Impedance
    Calculator](https://www.allaboutcircuits.com/tools/capacitor-impedance-calculator/ "wikilink")
6.  [VA5 Antenna
    Analyzer](https://www.sdr-kits.net/VA5-Antenna-Analyzer-Kit "wikilink")
7.  [wikipedia,
    Smith-Chart](https://en.wikipedia.org/wiki/Smith_chart "wikilink")
8.  [MegiQ, RF Tools,
    Video](https://www.youtube.com/watch?v=cZ6ya_EL3EA "wikilink")
9.  [electronic-notes, what is a
    VNA?](https://www.electronics-notes.com/articles/test-methods/rf-vector-network-analyzer-vna/what-is-a-vna.php "wikilink")
10. [Agilent BTB\_Network\_2005-1.pdf, VNA
    Tutorial](https://www.keysight.com/upload/cmc_upload/All/BTB_Network_2005-1.pdf "wikilink")
11. [nanoVNA user documentation,
    ormpoa](http://ormpoa.altervista.org/nVhelp.htm "wikilink")
12. [Wheatstone bridge,
    oristopo](https://oristopo.github.io/nVhelp/html/bridge.htm "wikilink")
13. [Using the VNWA Testboard Kit
    ](https://groups.io/g/nanovna-users/topic/34383654#3865 "wikilink")
14. [RF Demo Kit Testing tutorial
    released](https://groups.io/g/nanovna-users/message/7768 "wikilink")
15. [inductor current time delay,
    w8ji](http://www.w8ji.com/inductor_current_time_delay.htm "wikilink")
16. [nanovna-H -- mobile UHF antenna VSWR sweep, owen
    duffy](https://owenduffy.net/blog/?p=16042 "wikilink")
17. [ A way to improve the accuracy of the calibration of a male SMA
    connector](https://groups.io/g/nanovna-users/message/4609 "wikilink")
18. [7.5 MHz peak, fix, owen
    duffy](https://owenduffy.net/blog/?p=16058 "wikilink")
19. [Noise
    improvements](https://github.com/hugen79/NanoVNA-H/issues/14 "wikilink")

```{=html}
<!-- -->
```
1.  [Good explanations about nanoVNA, Ohan Smit
    ZS1SCI](https://zs1sci.com/blog/nanovnasaver "wikilink")
2.  [Tests de mesures avec le NanoVNA par Yvon F6GLE, translate within
    Chrome](http://alloza.eu/david/WordPress3/?p=826 "wikilink")
3.  [Getting Started with the NanoVNA -Part 3 -- PC Software,
    [HexAndFlex](HexAndFlex "wikilink")](https://hexandflex.com/2019/09/15/getting-started-with-the-nanovna-part-3-pc-software/ "wikilink")
4.  [DG8SAQ-VNWA-software-documentation-user-guide](https://www.sdr-kits.net/DG8SAQ-VNWA-software-documentation-user-guide "wikilink")
5.  [wikipedia, coax
    cables](https://en.wikipedia.org/wiki/Coaxial_cable "wikilink")
6.  [Hagster, 3D print
    examples](https://www.thingiverse.com/Hagster/about "wikilink")
7.  [nanoVNA Power
    Output](https://groups.io/g/nanovna-users/wiki/13116#nanoVNA-power-output "wikilink")
8.  [Touchstone file
    explained](https://www.kirkbymicrowave.co.uk/Support/FAQ/What-is-a-Touchstone-file/ "wikilink")
9.  [keysight, touchstone File
    format](http://na.support.keysight.com/plts/help/WebHelp/FilePrint/SnP_File_Format.htm#Touchstone2 "wikilink")

#### Firmware {#firmware_1}

1.  [Firmware versions,
    oristopo](https://oristopo.github.io/nVhelp/html/firmware.htm "wikilink")
2.  [Replace NanoVNA Firmware from Windows,
    PDF](https://groups.io/g/nanovna-users/files/Firmware/Windows%20guide%20on%20how%20to%20write%20firmware.pdf "wikilink")

-   -   USB **Product ID** must be **DF11**, not 0000

1.  [nanoVNA shell
    commands](https://groups.io/g/nanovna-users/wiki/shellcommands "wikilink")
2.  [Hugen VNA-H, releases on github, 0.4.0-3, AA-version
    installed](https://github.com/hugen79/NanoVNA-H/releases "wikilink")

-   -   [Hugen release notes,
        PDF](https://groups.io/g/nanovna-users/files/Firmware/hugen%27s%20firmware%20release%20notes.pdf "wikilink")
    -   recent **aa** (larger text, 2 trace) firmware no longer requires
        separate clear memory.

1.  [Hugen
    archive](https://drive.google.com/drive/folders/1-JViWLBOIzaHTdwdONX2RP8S4EgWxoND "wikilink")
2.  [edy555, ttrftech, originator
    ](https://github.com/ttrftech/NanoVNA/releases "wikilink")

-   -   [program version
        log](https://circleci.com/gh/ttrftech/NanoVNA "wikilink")

1.  [Erik](https://groups.io/g/nanovna-users/files/Firmware/NanoVNA%20firmware%20build%20by%20Erik "wikilink")

-   -   primarily intended for use with [TAPR VNA v4 PC
        software](https://groups.io/g/nanovna-users/files/NanoVNA%20PC%20Software/TAPR%20VNA "wikilink")

1.  [Android [DfuSe](DfuSe "wikilink")
    programming](https://groups.io/g/nanovna-users/message/3487 "wikilink")
2.  **!DfuSe fails?** Use [ST-Link V2
    adapter](https://www.ebay.com/itm/381374717427 "wikilink") with
    **hex format** to [recover bricked
    devices](https://groups.io/g/nanovna-users/topic/34149616 "wikilink")

[up to top](# "wikilink")

### Contact Email, please enter your Email address {#contact_email_please_enter_your_email_address}

/!\\ The entered Email address will not be published, or given away.
\<`<AddComment>`{=html}\>

### List of pages in this category: {#list_of_pages_in_this_category}

\<\<FullSearch(category:CategoryAmateurRadio)\>\>

\-- [RudolfReuter](RudolfReuter "wikilink")
\<\<DateTime(2019-09-23T16:03:27Z)\>\>

------------------------------------------------------------------------

Go back to [CategoryAmateurRadio](CategoryAmateurRadio "wikilink") or
[FrontPage](FrontPage "wikilink")
