Discrete Graphics card can be disabled by using ACPI methods. The module `acpi_call` allows Bumblebee to do this. Please note that `acpi_call` is just the postman, it should not be blamed for inexistent methods or misbehavior. See also [[ACPI Removed]].

To be able to manage the card at ACPI level, we need to know the model-specific calls for each computer. Work is in progress to make online database containing the models and ACPI tables, but until then, you've to submit it manually.

Since August 5th, additional information have been requested. Those submissions with these additional details have been listed in the below table.

Hover over the table header for showing the unabbreviated text in a tooltip. The Intel and nVidia Card numbers are their product IDs. To find out the related name, look in `/usr/share/misc/pci.ids` (Ubuntu) or `/usr/share/hwdata/pci.ids` (Fedora and Archlinux).

<table>
<tr>
  <th>Marketing Name</th>
  <th title="baseboard-manufacturer">BM</th>
  <th title="baseboard-product-name">BP</th>
  <th title="baseboard-version">BV</th>
  <th title="system-manufacturer">SM</th>
  <th title="system-product-name">SP</th>
  <th title="system-version">SV</th>
  <th>Intel Card</th>
  <th>nVidia Card</th>
</tr>
<tr>
  <td>Alienware M11x R1</td>
  <td>Alienware</td>
  <td>0VWGCV</td>
  <td>A05</td>
  <td>Alienware</td>
  <td>M11x</td>
  <td>A05</td>
  <td>2a42</td>
  <td>0caf</td>
</tr>
<tr>
  <td>Alienware M11x R3</td>
  <td>Alienware</td>
  <td>M11xR3</td>
  <td>A03</td>
  <td>Alienware</td>
  <td>M11xR3</td>
  <td>A03</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Alienware M11x R3</td>
  <td>Alienware</td>
  <td>M11xR3</td>
  <td>A04</td>
  <td>Alienware</td>
  <td>M11xR3</td>
  <td>A04</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Alienware M14x R1</td>
  <td>Alienware</td>
  <td>M14xR1</td>
  <td>A01</td>
  <td>Alienware</td>
  <td>M14xR1</td>
  <td>A01</td>
  <td>0126</td>
  <td>0dcd</td>
</tr>
<tr>
  <td>Alienware M14x R1</td>
  <td>Alienware</td>
  <td>M14xR1</td>
  <td>A05</td>
  <td>Alienware</td>
  <td>M14xR1</td>
  <td>A05</td>
  <td>0116</td>
  <td>0dcd</td>
</tr>
<tr>
  <td>Acer Aspire 3750G</td>
  <td>Acer</td>
  <td>JE30</td>
  <td>Base Board Version</td>
  <td>Acer</td>
  <td>Aspire 3750G</td>
  <td>V1.12</td>
  <td>0116</td>
  <td>1050</td>
</tr>
<tr>
  <td>Acer Aspire 3830TG</td>
  <td>Acer</td>
  <td>JM30_HR</td>
  <td>Base Board Version</td>
  <td>Acer</td>
  <td>Aspire 3830TG</td>
  <td>V1.05</td>
  <td>0116</td>
  <td>0df4</td>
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
  <td>Acer Aspire 5742G</td>
  <td>Acer</td>
  <td>Aspire 5742G</td>
  <td>V1.15</td>
  <td>Acer</td>
  <td>Aspire 5742G</td>
  <td>V1.15</td>
  <td>0046</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Acer Aspire 5750G</td>
  <td>Acer</td>
  <td>JE50_HR</td>
  <td>Base Board Version</td>
  <td>Acer</td>
  <td>Aspire 5750G</td>
  <td>V1.15</td>
  <td>0116</td>
  <td>0df7</td>
</tr>
<tr>
  <td>Acer Aspire TimeLineX 5830TG</td>
  <td>Acer</td>
  <td>JM50_HR</td>
  <td>Base Board Version</td>
  <td>Acer</td>
  <td>Aspire 5830TG</td>
  <td>V1.04</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Acer Aspire 7739G</td>
  <td>Acer</td>
  <td>HMA71_CP</td>
  <td>Type2 - Board Version</td>
  <td>Acer</td>
  <td>Acer-Aspire 7739G</td>
  <td>V1.01</td>
  <td>0046</td>
  <td>1050</td>
</tr>
<tr>
  <td>Acer Aspire 7739ZG</td>
  <td>Acer</td>
  <td>HMA71_CP</td>
  <td>Type2 - Board Version</td>
  <td>Acer</td>
  <td>Acer-Aspire 7739ZG</td>
  <td>V1.00</td>
  <td>0046</td>
  <td>1050</td>
</tr>
<tr>
  <td>Asus EeePC 1015PN</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>1015PN</td>
  <td>x.xx</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>1015PN</td>
  <td>x.x</td>
  <td>a011</td>
  <td>0a6f</td>
</tr>
<tr>
  <td>Asus EeePC 1215N</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>1215N</td>
  <td>x.xx</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>1215N</td>
  <td>x.x</td>
  <td>a001</td>
  <td>0a76</td>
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
  <td>Asus K53SC</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K53SC</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K53SC</td>
  <td>1.0</td>
  <td>0116</td>
  <td>1051</td>
</tr>
<tr>
  <td>Asus K53SJ</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K53SJ</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K53SJ</td>
  <td>1.0</td>
  <td>0116</td>
  <td>1050</td>
</tr>
<tr>
  <td>Asus K53SV/X53SV</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K53SV</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K53SV</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Asus K73SV/X73SV</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K73SV</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K73SV</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Asus K93SV/X93SV</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K93SV</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>K93SV</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Asus N43SL</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N43SL</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N43SL</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Asus N53Jg</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N53Jg</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N53Jg</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0dee</td>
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
  <td>Asus N61Jv/X64J</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N61Jv</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N61Jv</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0a35</td>
</tr>
<tr>
  <td>Asus N71Jv/X77J</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N71Jv</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N71Jv</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0a35</td>
</tr>
<tr>
  <td>Asus N73JF</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N73JF</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N73JF</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0df0</td>
</tr>
<tr>
  <td>Asus N73SV</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N73SV</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N73SV</td>
  <td>1.0</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Asus N82JV</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N82JV</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>N82JV</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0caf</td>
</tr>
<tr>
  <td>Asus P52Jc</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>P52Jc</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>P52Jc</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0a70</td>
</tr>
<tr>
  <td>Asus U30Sd</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U30Sd</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U30Sd</td>
  <td>1.0</td>
  <td>0116</td>
  <td>1050</td>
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
  <td>Asus U35JC</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U35JC</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U35JC</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0a70</td>
</tr>
<tr>
  <td>Asus U36JC</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U36JC</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U36JC</td>
  <td>1.0</td>
  <td>0046</td>
  <td>0a70</td>
</tr>
<tr>
  <td>Asus U36SD</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U36SD</td>
  <td>1.0</td>
  <td>ASUSTeK Computer Inc.</td>
  <td>U36SD</td>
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
  <td>Clevo WH150HNQ / W150HNM / Sager NP5160</td>
  <td>CLEVO CO.</td>
  <td>W150HNM /W170HN</td>
  <td>D03</td>
  <td>CLEVO CO.</td>
  <td>W150HNM /W170HN</td>
  <td>0.1</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Clevo W150HRM / Sager NP5165 / BTO P•BOOK 15CL35</td>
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
  <td>Dell Inspiron 15R/N5110</td>
  <td>Dell Inc.</td>
  <td>0HVRTT</td>
  <td>A03</td>
  <td>Dell Inc.</td>
  <td>Inspiron N5110</td>
  <td>Not Specified</td>
  <td>0116</td>
  <td>0df5</td>
</tr>
<tr>
  <td>Dell Inspiron 15R/N5110</td>
  <td>Dell Inc.</td>
  <td>0HVRTT</td>
  <td>A05</td>
  <td>Dell Inc.</td>
  <td>Inspiron N5110</td>
  <td>Not Specified</td>
  <td>0116</td>
  <td>0df5</td>
</tr>
<tr>
  <td>Dell Latitude E6420</td>
  <td>Dell Inc.</td>
  <td>032T9K</td>
  <td>A01</td>
  <td>Dell Inc.</td>
  <td>Latitude E6420</td>
  <td>01</td>
  <td>0126</td>
  <td>1056</td>
</tr>
<tr>
  <td>Dell Latitude E6520</td>
  <td>Dell Inc.</td>
  <td>0J4TFW</td>
  <td>A01</td>
  <td>Dell Inc.</td>
  <td>Latitude E6520</td>
  <td>01</td>
  <td>???</td>
  <td>1056</td>
</tr>
<tr>
  <td>Dell Precision M4600</td>
  <td>Dell Inc.</td>
  <td>08V9YG</td>
  <td>A00</td>
  <td>Dell Inc.</td>
  <td>Precision M4600</td>
  <td>01</td>
  <td>0126</td>
  <td>0dda</td>
</tr>
<tr>
  <td>Dell Precision M6600</td>
  <td>Dell Inc.</td>
  <td>04YY4M</td>
  <td>A00</td>
  <td>Dell Inc.</td>
  <td>Precision M6600</td>
  <td>01</td>
  <td>0126</td>
  <td>0e3a</td>
</tr>
<tr>
  <td>Dell Vostro 3500</td>
  <td>Dell Inc.</td>
  <td>0NVXFV</td>
  <td>A10</td>
  <td>Dell Inc.</td>
  <td>Vostro 3500</td>
  <td>A10</td>
  <td>0046</td>
  <td>0a75</td>
</tr>
<tr>
  <td>Dell Vostro 3700</td>
  <td>Dell Inc.</td>
  <td>07VWR8</td>
  <td>A10</td>
  <td>Dell Inc.</td>
  <td>Vostro 3700</td>
  <td>A10</td>
  <td>0046</td>
  <td>0a29</td>
</tr>
<tr>
  <td>Dell Vostro 3750</td>
  <td>Dell Inc.</td>
  <td>0VP036</td>
  <td>A00</td>
  <td>Dell Inc.</td>
  <td>Dell System Vostro 3750</td>
  <td>Not Specified</td>
  <td>0116</td>
  <td>0df5</td>
</tr>
<tr>
  <td>Dell XPS 15z</td>
  <td>Dell Inc.</td>
  <td>060G42</td>
  <td>A00</td>
  <td>Dell Inc.</td>
  <td>Dell System XPS 15Z</td>
  <td>Not Specified</td>
  <td>0126</td>
  <td>0df5</td>
</tr>
<tr>
  <td>Dell XPS 15</td>
  <td>Dell Inc.</td>
  <td>00CKNG</td>
  <td>A04</td>
  <td>Dell Inc.</td>
  <td>XPS L501X</td>
  <td>A04</td>
  <td>0046</td>
  <td>0df1</td>
</tr>
<tr>
  <td>Dell XPS 15</td>
  <td>Dell Inc.</td>
  <td>00CKNG</td>
  <td>A08</td>
  <td>Dell Inc.</td>
  <td>XPS L501X</td>
  <td>A08</td>
  <td>0046</td>
  <td>0df1</td>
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
  <td>Dell XPS 17</td>
  <td>Dell Inc.</td>
  <td>0K4H3G</td>
  <td>FAB1</td>
  <td>Dell Inc.</td>
  <td>Dell System XPS L702X</td>
  <td>Not Specified</td>
  <td>0126</td>
  <td>0dd6</td>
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
  <td>Lenovo ThinkPad T420</td>
  <td>LENOVO</td>
  <td>4180P39</td>
  <td>Not Available</td>
  <td>LENOVO</td>
  <td>4180P39</td>
  <td>ThinkPad T420</td>
  <td>0126</td>
  <td>1057</td>
</tr>
<tr>
  <td>Lenovo ThinkPad T420s</td>
  <td>LENOVO</td>
  <td>4173RB4</td>
  <td>Not Available</td>
  <td>LENOVO</td>
  <td>4173RB4</td>
  <td>ThinkPad T420s</td>
  <td>0126</td>
  <td>1056</td>
</tr>
<tr>
  <td>Lenovo ThinkPad T420s</td>
  <td>LENOVO</td>
  <td>4174PEG</td>
  <td>Not Available</td>
  <td>LENOVO</td>
  <td>4174PEG</td>
  <td>ThinkPad T420s</td>
  <td>0126</td>
  <td>1056</td>
</tr>
<tr>
  <td>Medion Akoya P7812</td>
  <td>Medion</td>
  <td>P7812</td>
  <td>To be filled by O.E.M.</td>
  <td>Medion</td>
  <td>P7812</td>
  <td>To be filled by O.E.M.</td>
  <td>0116</td>
  <td>1248</td>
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
  <td>MSI ?</td>
  <td>MICRO-STAR INTERNATIONAL CO., LTD</td>
  <td>MS-168A</td>
  <td>REV 1.0</td>
  <td>MICRO-STAR INTERNATIONAL CO., LTD</td>
  <td>MS-168A</td>
  <td>REV 1.0</td>
  <td>0046</td>
  <td>0a70</td>
</tr>
<tr>
  <td>MSI FR600 3D</td>
  <td>Micro-Star International Co., Ltd</td>
  <td>MS-16G1</td>
  <td>Ver.001</td>
  <td>Micro-Star International Co., Ltd</td>
  <td>MS-16G1</td>
  <td>Ver.001</td>
  <td>0046</td>
  <td>0a35</td>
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
  <td>MSI GE620 / FX620DX</td>
  <td>Micro-Star International</td>
  <td>GE620/ FX620DX</td>
  <td>To be filled by O.E.M.</td>
  <td>Micro-Star International</td>
  <td>GE620/ FX620DX</td>
  <td>To be filled by O.E.M.</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>MSI X460DX</td>
  <td>Micro-Star International Co., Ltd</td>
  <td>MS-1491</td>
  <td>To be filled by O.E.M.</td>
  <td>Micro-Star International Co., Ltd</td>
  <td>X460/X460DX</td>
  <td>To be filled by O.E.M.</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Packard Bell EasyNote TS13HR</td>
  <td>Packard Bell</td>
  <td>SJV50_HR</td>
  <td>Base Board Version</td>
  <td>Packard Bell</td>
  <td>EasyNote TS13_HR</td>
  <td>v1.10</td>
  <td>0116</td>
  <td>1050</td>
</tr>
<tr>
  <td>Packard Bell EasyNote TK85</td>
  <td>Packard Bell</td>
  <td>EasyNote TK85</td>
  <td>v1.23</td>
  <td>Packard Bell</td>
  <td>EasyNote TK85</td>
  <td>v1.23</td>
  <td>0046</td>
  <td>0df1</td>
</tr>
<tr>
  <td>Samsung RC530</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RC530_RC730</td>
  <td>01WD</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RC530_RC730</td>
  <td>01WD</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Samsung RF511</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RF511_RF411 _RF711</td>
  <td>12HX</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RF511_RF411 _RF711</td>
  <td>12HX</td>
  <td>0116</td>
  <td>0df4</td>
</tr>
<tr>
  <td>Samsung RF711</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RF511_RF411 _RF711</td>
  <td>10HX</td>
  <td>SAMSUNG ELECTRONICS CO., LTD.</td>
  <td>RF511_RF411 _RF711</td>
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
<tr>
  <td>Toshiba Satellite A660</td>
  <td>TOSHIBA</td>
  <td>NWQAA</td>
  <td>1.00</td>
  <td>TOSHIBA</td>
  <td>Satellite A660</td>
  <td>PSAW3E-0M0040FR</td>
  <td>0046</td>
  <td>0a29</td>
</tr>
</table>

To help us support your model, if you didn't see your computer in this list (please check each value, you can find yours by running `sudo dmidecode -s <name of the field>` for field from 2 to 7), please do the followings and email the resulting archive to hybrid.graphics@free.fr:

If on Ubuntu:

    sudo apt-get install acpidump iasl

If on Fedora:

    sudo yum install pmtools iasl

To gather the information (ACPI tables, motherboard, model and BIOS names/version), run:

    mkdir ~/acpiinfo ; cd ~/acpiinfo
    sudo acpidump > acpidump.txt
    acpixtract acpidump.txt
    for i in *.dat; do iasl -d "$i"; done
    : > dmidecode.txt
    info="system-manufacturer system-product-name system-version"
    info="$info baseboard-manufacturer baseboard-product-name baseboard-version"
    info="$info bios-vendor bios-version bios-release-date"
    for key in $info;do printf "%-22s: %s\n" $key "$(sudo dmidecode -s $key)" >>dmidecode.txt;done
    name="$(head -2 dmidecode.txt | sed 's/ *$//;s/^[^:]*: *//;s/[^A-Za-z0-9.,-]/_/g' | tr '\n' - | sed 's/-$//')"
    mkdir -p "$name" && cp *.dsl *.txt "$name" && tar czf "$name.tar.gz" "$name" && ls -l "$PWD/$name.tar.gz"

Please copy the name of the archive in the mail's subject (to help me sort them) and add in your mail the result of the following command:

    lspci -vnn | grep '\''[030[02]\]'

Please also precise the marketing reference of your computer (name under which you bought it).

Also, if you're not having any ACPI calls working for your laptop, mention it, we will answer you with at least level 1 ones (see [[ACPI-Removed]]).