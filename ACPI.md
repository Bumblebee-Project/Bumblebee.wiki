Discrete Graphics card can be disabled by using ACPI methods. The module `acpi_call` allows Bumblebee to do this. Please note that `acpi_call` is just the postman, it should not be blamed for inexistent methods or misbehavior. See also [[ACPI Removed]].

To be able to manage the card at ACPI level, we need to know the model-specific calls for each computer. In order to do that, we are setting up a Wiki at http://hybrid.graphics.free.fr. To help us support your model, first see if your computer is in the above list:

Computer for which I have the tables (sorted by manufacturer and then alphabetic order):

Alienware M14xR1 - A03  
Asus K73SV - 1.0  
Asus N53Jf - 1.0  
Asus N53Jg - 1.0  
Asus N71Jv - 1.0  
Asus P52Jc - 1.0  
Asus U35JC - 1.0  
Asus UL80Jt - 1.0  
Clevo B5130M  
Clevo P150HMx  
Clevo W170HR (B7110)  
Dell Latitude E6520 - 01  
Dell Vostro 3500 - A10  
LG A520-5500 (A520-P.BE51P1-TBD)
MSI FX 600 MX (MS-16G7 - Ver.001)  
MSI FX 603 Rev 1.0  
Samsung SF310-S01  (QX310_QX410_QX510_SF310_SF410_SF510 - 05MX)  
Samsung SF310-02  

Since August 5th, additional information have been requested. Those submissions with these additional details have been listed in the below table.

Hover over the table header for showing the unabbreviated text in a tooltip. The Intel and nVidia Card numbers are their product IDs. To find out the related name, look in `/usr/share/misc/pci.ids` (Ubuntu) or `/usr/share/hwdata/pci.ids` (Fedora and Archlinux).

<table>
<tr>
  <th>Marketing Name</th>
  <th title="Baseboard manufacturer">BM</th>
  <th title="Baseboard productname">BP</th>
  <th title="Baseboard version">BV</th>
  <th title="System manufacturer">SM</th>
  <th title="System productname">SP</th>
  <th title="System version">SV</th>
  <th>Intel Card</th>
  <th>nVidia Card</th>
</tr>
<tr>
  <td>Acer Aspire 4830TG</td>
  <td>Acer</td>
  <td>JM40_HR</td>
  <td>Base Board Version</td>
  <td>Acer</td>
  <td>Aspire 4830TG</td>
  <td>V1.05</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Asus K52Jc</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K52Jc</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K52Jc</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0a70</td>
</tr>
<tr>
  <td>Asus N53SN</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N53SN</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N53SN</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df6</td>
</tr>
<tr>
  <td>Asus N53SV</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N53SV</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N53SV</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Asus N55SF</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N55SF</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N55SF</td>
  <td>1.0</td>
  <td>0116</td>
  <td>1247</td>
</tr>
<tr>
  <td>Asus U31SD</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U31SD</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U31SD</td>
  <td>1.0</td>
  <td>0116</td>
  <td>1050</td>
</tr>
<tr>
  <td>Asus U43Jc</td>
  <td>PEGATRON CORPORATION</td>
  <td>U43Jc</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U43Jc</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0a70</td>
</tr>
<tr>
  <td>Asus U46SV</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U46SV</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U46SV</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Clevo W150HRM / Sager NP5165</td>
  <td>CLEVO CO.</td>
  <td>W150HRM</td>
  <td>N/A</td>
  <td>CLEVO CO.</td>
  <td>W150HRM</td>
  <td>N/A</td>
  <td>0116</td>
  <td>0dce</td>
</tr>
<tr>
  <td>Dell XPS 15</td>
  <td>Dell Inc.</td>
  <td>XXXXXX</td>
  <td>A00</td>
  <td>Dell Inc.</td>
  <td>Dell System XPS L502X</td>
  <td>Not Specified</td>
  <td>0126</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Dell XPS 15</td>
  <td>Dell Inc.</td>
  <td>0YR8NN</td>
  <td>A00</td>
  <td>Dell Inc.</td>
  <td>Dell System XPS L502X</td>
  <td>Not Specified</td>
  <td>0116</td>
  <td>0df5</td>
</tr>
<tr>
  <td>Dell XPS 15</td>
  <td>Dell Inc.</td>
  <td>0NJT03</td>
  <td>A00</td>
  <td>Dell Inc.</td>
  <td>Dell System XPS L502X</td>
  <td>Not Specified</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Lenovo ThinkPad T410</td>
  <td>LENOVO</td>
  <td>2539BW6</td>
  <td>Not Available</td>
  <td>LENOVO</td>
  <td>2539BW6</td>
  <td>ThinkPad T410</td>
  <td>0046</td>
  <td>0a6c</td>
</tr>
<tr>
  <td>Medion Erazer X6816</td>
  <td>Medion</td>
  <td>X6816</td>
  <td>1.0</td>
  <td>Medion</td>
  <td>X6816</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0dce</td>
</tr>
<tr>
  <td>MSI FX700</td>
  <td>MICRO-STAR INTERNATIONAL CO., LTD</td>
  <td>MS-1751</td>
  <td>REV:1.0</td>
  <td>MICRO-STAR INTERNATIONAL CO., LTD</td>
  <td>MS-1751</td>
  <td>REV:1.0</td>
  <td>0046</td>
  <td>0df0</td>
</tr>
<tr>
  <td>Samsung RF711</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RF511_RF411_RF711</td>
  <td>10HX</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RF511_RF411_RF711</td>
  <td>10HX</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Toshiba Qosmio X770</td>
  <td>TOSHIBA</td>
  <td>PGRAA</td>
  <td>1.00</td>
  <td>TOSHIBA</td>
  <td>Qosmio X770</td>
  <td>PSBY5C-01H00Q</td>
  <td>0116</td>
  <td>1251</td>
</tr>
</table>

If you didn't see your computer in this list, please do the followings and mail the resulting archive to hybrid.graphics@free.fr:

If on Ubuntu:

    sudo apt-get install acpidump iasl

If on Fedora:

    sudo yum install pmtools iasl

To gather the information, run:

    mkdir ~/acpiinfo ; cd ~/acpiinfo
    sudo acpidump > acpidump.txt
    sudo acpixtract acpidump.txt
    ls *.dat | while read i; do iasl -d "${i}"; done && name=`sudo dmidecode -s baseboard-manufacturer`-`sudo dmidecode -s baseboard-product-name`-`sudo dmidecode -s baseboard-version`-`sudo dmidecode -s system-manufacturer`-`sudo dmidecode -s system-product-name`-`sudo dmidecode -s system-version`
    mkdir "${name}" && cp *.dsl "${name}"/ && tar czf "${name}.tar.gz" "${name}"/ && ls -l "$( pwd )/${name}".tar.gz

Please copy the name of the archive in the mail's subject (to help me sort them) and add in your mail the result of the following command:

    lspci -vnnn | perl -lne 'print if /^\d+\:.+(\''[\S+\:\S+\])/' | grep VGA

Please also precise the marketing reference of your computer (name under which you bought it).

***
### Issues
As of August 1st, 2011, there are [many][1] [open][2] [issues][3] with messages like:

    acpi_call: Calling \_SB.PCI0.PEG0.PEGP._ON
    acpi_call: Call successful: {[stripped]
    nvidia 0000:01:00.0: power state changed by ACPI to D0
    nvidia 0000:01:00.0: power state changed by ACPI to D0
    nvidia 0000:01:00.0: enabling device (0006 -> 0007)
    nvidia 0000:01:00.0: PCI INT A -> GSI 16 (level, low) -> IRQ 16
    nvidia 0000:01:00.0: setting latency timer to 64
    vgaarb: device changed decodes: PCI:0000:01:00.0,olddecodes=none,decodes=none:owns=none
    NVRM: The NVIDIA GPU 0000:01:00.0 (PCI ID: 10de:0df5) installed
    NVRM: in this system is not supported by the 280.11 NVIDIA Linux
    NVRM: graphics driver release.  Please see 'Appendix A -
    NVRM: Supported NVIDIA GPU Products' in this release's README,
    NVRM: available on the Linux graphics driver download page at
    NVRM: www.nvidia.com.
    nvidia 0000:01:00.0: PCI INT A disabled
    nvidia: probe of 0000:01:00.0 failed with error -1
    NVRM: The NVIDIA probe routine failed for 1 device(s).
    NVRM: None of the NVIDIA graphics adapters were initialized!
Some even experience lockups (one user [reported][4] it, unconfirmed)

 [1]: https://github.com/MrMEEE/bumblebee/issues/502
 [2]: https://github.com/MrMEEE/bumblebee/issues/540
 [3]: https://github.com/MrMEEE/bumblebee/issues/537
 [4]: https://github.com/MrMEEE/bumblebee/issues/539
