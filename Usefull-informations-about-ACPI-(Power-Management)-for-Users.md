The discrete graphics card can be disabled by using ACPI methods. We're using either bbswitch (a module developed by Lekensteyn) or vga_switcheroo to do this in Bumblebee.

With bbswitch, we have a way to detects what ACPI methods belong to each laptop, but it may fails sometimes. If it's your case, please follow the instructions at the bottom of the page. Here is a table of the problematic models for which we have the necessary informations to work on.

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
  <th title="bios-vendor">BM</th>
  <th title="bios-version">BV</th>
  <th title="bios-release-date">BR</th>
  <th>Intel Card</th>
  <th>nVidia Card</th>
</tr>
</table>

If Power Management doesn't work on you model, to help us support it, if you didn't see your computer in this list (please check each value, you can find yours by running `sudo dmidecode -s <name of the field>` for field from 2 to 10), please do the followings and email the resulting archive to hybrid.graphics@free.fr:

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

Please copy the name of the archive in the mail's subject (to help us sort them) and add in your mail the result of the following command:

    lspci -vnn | grep '\''[030[02]\]'

Please also precise the marketing reference of your computer (name under which you bought it).