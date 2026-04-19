---
type: Guide
tags: [Guide, RTK, OEM]
---
## Description:

How to generate an [[RTK]] for [[OEM]] partners

Filepaths:

```
C:\dev\rssbus\tools\scripts> .\Decode-RTK.ps1

C:\dev\rssbus_svn\tools\licprint sln
```


1.  public string Generate90DayRTK(string part, string nodeid, int bld, bool sendRTK) { string keystring = Activate90DayReg(part, nodeid, bld, true); keystring = keystring.Substring(keystring.IndexOf("RTK"="")+6); string rtk = keystring.Substring(0, keystring.IndexOf('"')); return rtk; } public string Generate60DayRTK(string part, string nodeid, int bld, bool sendRTK) { string keystring = Activate60DayReg(part, nodeid, bld, true); keystring = keystring.Substring(keystring.IndexOf("RTK"="")+6); string rtk = keystring.Substring(0, keystring.IndexOf('"')); return rtk; }

---

## Steps:

1. Open LicMgr.net
2. UnitTests
3. partPref = "SK"; Console.WriteLine("Kafka 2022"); Console.WriteLine(k.Generate90DayRTK(partPref + "RH-V", "Alationx", 0, true));