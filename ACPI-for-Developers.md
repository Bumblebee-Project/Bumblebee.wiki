*please share your ACPI knowledge*

ACPI is an abbreviation of Advanced Configuration and Power Interface. The standard can be found at [http://acpi.info][1].

Resources:

- The [ACPI spec][2] is the most authoritative resource, the current version is 4.0a (released April 5, 2010; 731 pages)
- [ACPI implementation on FreeBSD][3]

### ACPI and the nvidia card
`_ON` and `_OFF` should not be called directly, `_PS0` and `_PS3` already calls them. Calling one of them is not complete. *@ArchangeGabriel please add some extra details*

 [1]: http://acpi.info/
 [2]: http://acpi.info/spec.htm
 [3]: http://www.usenix.org/event/usenix02/tech/freenix/full_papers/watanabe/watanabe_html/