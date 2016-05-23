**Autoruns Persistence Categories**

_The following are the various categories of persistence locations that the current version of Autoruns lists. Each category is explained <sup>[1](#src1)</sup>,<sup>[2](#src2)</sup> as are suggestions on what to look for.  Data stacking is a key part of the process - if you are unfamiliar with it, Mandiant has a good introduction to it<sup>[3](#src3)</sup>._

**Drivers** - _Shows all non-disabled drivers at the time of log generation_  
-ELSA Query: groupby:path - Show all results outside of the system32 & syswow64 Folders  
-ELSA Query: Look for unsigned drivers

**Explorer** - _Shell extensions, addons, etc_  
-ELSA Query: groupby:path - Stack

**Services** - _Shows all Autostart services on the system at the time of log generation_  
-ELSA Query: groupby:path - Show all results outside of the System32 Folder - Stack  
-ELSA Query: groupby:company - Stack  
Malware Example: [Hupigon family backdoor](http://www.screencast.com/t/iOgQA1Vm1ilm)

**Codecs**- _Shows all codecs loaded at the time of log generation_  
-ELSA Query: groupby:path -  Stack

**Tasks** - _Shows all registered tasks on the system at the time of log generation_  
-ELSA Query: groupby:path -  Stack

**Winlogon** - _Winlogon entries_  
-ELSA Query: groupby:path -  Stack

**KnownDLLs** - _Cached DLLs<sup>[4](#src4)</sup>_  
-ELSA Query: Confirm that everything listed is a verified Windows component.  
-ELSA Query: Confirm that everything listed is found in the system directory<sup>[5](#src5)</sup>

**Network Providers** - _Winsock protocol and network providers_  
-ELSA Query: groupby:path -  Stack

**Logon** - _Common Startup areas including Run & RunOnce keys, Start Menu, etc._  
-ELSA Query: groupby:path, +users - Stack  
-ELSA Query: groupby:company -  Stack

**LSA Providers** - _LSA security providers_  
-ELSA Query: groupby:path -  Stack

**Print Monitors** - _Printer monitor DLLs_  
-ELSA Query: Path: Show all results outside of the System32 Folder - Stack  
-ELSA Query: Company: Out of ordinary companies?

**Boot Execute** - _Startup during system boot_  
-ELSA Query: groupby:path - Closely review any non-Microsoft entries

**Internet Explorer** - _Shows all IE Addons at the time of log generation_  
-ELSA Query: groupby:path -  Stack

**Office Addins** - _Shows all office addins at the time of log generation_  
-ELSA Query: groupby:path -  Stack

**Hijacks** - _Shows all image hijacks at the time of log generation_  
-ELSA Query: groupby:path - Closely review any entries  
Malware Example: [Adware hijacking Tasklist.exe](http://screencast.com/t/xYGiBigp)

**WMI** - _WMI Entries at the time of log generation_  
-ELSA Query: groupby:path -  Stack

References:
- <a name="src1">1</a>: [Official Technet documentation](https://technet.microsoft.com/en-us/sysinternals/bb963902.aspx)
- <a name="src2">2</a>: [HowToGeek "Using Autoruns to Deal with Startup Processes and Malware"](http://www.howtogeek.com/school/sysinternals-pro/lesson6/all/)
- <a name="src3">3</a>: [Indepth Data Stacking](https://www.fireeye.com/blog/threat-research/2012/11/indepth-data-stacking.html)
- <a name="src4">4</a>: [The Known DLLs Balancing Act](https://technet.microsoft.com/en-us/magazine/2007.09.windowsconfidential.aspx)
- <a name="src5">5</a>: [DLL Hijacking Like A Boss!](https://www.renditioninfosec.com/whitepapers/hackfest-dll.pdf)
 