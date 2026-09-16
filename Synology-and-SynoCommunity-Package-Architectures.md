This list is adopted from the one found on the [Synology Wiki](https://www.synology.com/en-us/knowledgebase/DSM/tutorial/General/What_kind_of_CPU_does_my_NAS_have) showing the CPU Models of current Synology Models.

Similar CPU Models are shown here on the same line disregarding specific Cores/Threads and Diskstation Model specific RAM.

The Generic Architecture may be used for Packages that do not depend on Kernel modules. There exist no `i686` generic packages as evensport is the only i686 arch by now.

Models and Series without documented **Latest DSM** will (probably) get updates for DSM 7.5 or DSM 8.x.

---
### Common package architectures for multiple models
| Arch	| Description |
| :-----------	| :--------	|
| noarch	| Suitable for all models, independent of the CPU architecture.	|
| dockerx64	| For virtual DSM running as docker container. 	|
| kvmx64	| For virtual DSM running as virtual machine. 	|
---
### PAS Series (OS is ´DSM Enterprise´ and not ´DSM´)
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| PAS7700 | AMD EPYC 7443P	| Epyc7003	| epyc7003	| x86_64	|
---
### FS Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch | Latest DSM	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	| :-----------	|
| FS6420 | AMD EPYC 7303	| Epyc7003	| epyc7003	| x86_64	| 	|
| FS6400 | Intel Xeon Silver 4110 x 2	| Purley	| purley	| x86_64	| 	|
| FS3600 | Intel Xeon D-1567	| Broadwellnk	| broadwellnk	| x86_64	| 	|
| FS3420 | Intel Xeon D-1739	| Icelaked	| icelaked	| x86_64	| 	|
| FS3410 | Intel Xeon D-1541	| Broadwellnkv2	| broadwellnkv2	| x86_64	| 	|
| FS3400 | Intel Xeon D-1541	| Broadwell	| broadwell	| x86_64	| 	|
| FS3017 | Intel Xeon E5-2620 v3 x 2	| Grantley	| grantley	| x86_64	| 7.4.x	|
| FS2500 | AMD Ryzen V1780B	| V1000	| v1000	| x86_64	| 	|
| FS2017 | Intel Xeon D-1541	| Broadwell	| broadwell	| x86_64	| 7.4.x	|
| FS1018 | Intel Pentium D-1508	| Broadwellnk	| broadwellnk	| x86_64	| 7.4.x	|
| FS200T | Intel Celeron J4125	| Geminilakenk	| geminilakenk	| x86_64	| 	|
---
### HD Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| HD6500 | Intel Xeon Silver 4210R x 2	| Purley	| purley	| x86_64	|
---
### SA Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| SA6400 | AMD EPYC 7272	| Epyc7002	| epyc7002	| x86_64	|
| SA3610 | Intel Xeon D-1567	| Broadwellnkv2	| broadwellnkv2	| x86_64	|
| SA3600 | Intel Xeon D-1567	| Broadwellnk	| broadwellnk	| x86_64	|
| SA3410 | Intel Xeon D-1541	| Broadwellnkv2	| broadwellnkv2	| x86_64	|
| SA3400 | Intel Xeon D-1541	| Broadwellnk	| broadwellnk	| x86_64	|
| SA3400D, SA3200D | Intel Xeon D-1521 x 2	| Broadwellntbap	| broadwellntbap	| x86_64	|
---
### x26 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| RS11626xs+	| AMD EPYC 7303	| Epyc7003	| epyc7003	| x86_64	|
| RS6426xs+, RS4826xs+	| Intel Xeon D-1739	| Icelaked	| icelaked	| x86_64	|
| RS3626xs, RS1626xs+	| Intel Xeon D-1726	| Icelaked	| icelaked	| x86_64	|
| RS1226+, RS1226RP+	| AMD Ryzen V1500B	| V1000nk	| v1000nk	| x86_64	|
| RS826+, RS826RP+	| AMD Ryzen V1500B	| V1000	| v1000	| x86_64	|
---
### x25 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| RS2825RP+	| AMD Ryzen V1780B	| V1000nk	| v1000nk	| x86_64	|
| DS1825+, DS1525+, DS925+, <br>DS1825neo+, DS1525neo+, DS925neo+	| AMD Ryzen V1500B	| V1000nk	| v1000nk	| x86_64	|
| DS725+, DS725neo+	| AMD Ryzen R1600	| R1000nk	| r1000nk	| x86_64	|
| DS425+, DS225+	| Intel Celeron J4125	| Geminilakenk	| geminilakenk	| x86_64	|
---
### x24 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS224+	| Intel Celeron J4125	| Geminilake	| geminilake	| x86_64	|
| DS124	| Realtek RTD1619B	| rtd1619b	| rtd1619b	| aarch64 (armv8)	|
---
### x23 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS1823xs+, RS2423+, RS2423RP+	| AMD Ryzen V1780B	| V1000	| v1000	| x86_64	|
| DS923+, DS723+	| AMD Ryzen R1600	| R1000	| r1000	| x86_64	|
| DS423+	| Intel Celeron J4125	| Geminilake	| geminilake	| x86_64	|
| DS223, DS423, DS223j	| Realtek RTD1619B	| rtd1619b	| rtd1619b	| aarch64 (armv8)	|
---
### x22 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS1522+, RS422+	| AMD Ryzen R1600	| R1000	| r1000	| x86_64	|
| DS3622xs+	| Intel Xeon D-1531	| Broadwellnk	| broadwellnk	| x86_64	|
| DS2422+, RS822+, RS822RP+	| AMD Ryzen V1500B	| V1000	| v1000	| x86_64	|
---
### x21 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| RS4021xs+, RS3621xs+	| Intel Xeon D-1541	| Broadwellnk	| broadwellnk	| x86_64	|
| RS3621RPxs	| Intel Xeon D-1531	| Broadwellnk	| broadwellnk	| x86_64	|
| RS2821RP+, RS2421+, RS2421RP+	| AMD Ryzen V1500B	| V1000	| v1000	| x86_64	|
| DS1821+, RS1221+, RS1221RP+	| AMD Ryzen V1500B	| V1000	| v1000	| x86_64	|
| DS1621xs+	| Intel Xeon D-1527	| Broadwellnk	| broadwellnk	| x86_64	|
| DS1621+	| AMD Ryzen V1500B	| V1000	| v1000	| x86_64	|
---
### x20 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| RS820+, RS820RP+ | Intel Atom C3538	| Denverton	| denverton	| x86_64	|
| DS720+, DS920+, DS1520+ | Intel Celeron J4125	| Geminilake	| geminilake	| x86_64	|
| DS620slim	| Intel Celeron J3355	| Apollolake	| apollolake	| x86_64	|
| DS220+, DS420+ | Intel Celeron J4025	| Geminilake	| geminilake	| x86_64	|
| DS220j, DS420j	| Realtek RTD1296	| rtd1296	| rtd1296	| aarch64 (armv8)	|
| DS120j	| Marvell A3720	| armada37xx	| armada37xx	| aarch64 (armv8)	|
---
### x19 Series [Latest DSM: 7.4.x]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| RS1219+	| Intel Atom C2538	| Avoton	| avoton	| x86_64	|
| RS1619xs+	| Intel Xeon D-1527	| Broadwell	| broadwell	| x86_64	|
| RS819	        | Realtec RTD1296	| rtd1296 	| rtd1296 	| aarch64 (armv8) |
| DS1819+, DS2419+ DS2419+II | Intel Atom C3538	| Denverton	| denverton	| x86_64	|
| DS1019+	| Intel Celeron J3455	| Apollolake	| apollolake	| x86_64	|
| DS119j	| Marvell A3720	| armada37xx	| armada37xx	| aarch64 (armv8)	|
| DS419slim	| Marvell A385 88F6820	| armada38x	| armada38x	| armv7	|
---
### x18 Series [Latest DSM: 7.4.x]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS3018xs	| Intel Pentium D1508	| Broadwellnk	| broadwellnk	| x86_64	|
| RS3618xs	| Intel Xeon D-1521	| Broadwell	| broadwell	| x86_64	|
| DS718+, DS918+	| Intel Celeron J3455	| Apollolake	| apollolake	| x86_64	|
| DS218+, DS418play	| Intel Celeron J3355	| Apollolake	| apollolake	| x86_64	|
| RS2818RP+, RS2418+, RS2418RP+, DS1618+	| Intel Atom C3538	| Denverton	| denverton	| x86_64	|
| RS818+, RS818RP+	| Intel Atom C2538	| Avoton	| avoton	| x86_64	|
| DS118, DS218, DS218play, DS418	| Realtek RTD1296	| rtd1296	| rtd1296	| aarch64 (armv8)	|
| DS418j	| Realtek RTD1293	| rtd1296	| rtd1296	| aarch64 (armv8)	|
| DS218j	| Marvell Armada 385 88F6820	| Armada38x	| armada38x	| armv7	|
---
### x17 Series [Latest DSM: 7.4.x]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| RS4017xs+	| Intel Xeon D-1541	| Broadwell	| broadwell	| x86_64	|
| RS18017xs+, RS3617xs+	| Intel Xeon D-1531	| Broadwell	| broadwell	| x86_64	|
| DS3617xs, DS3617xsII	| Intel Xeon D-1527	| Broadwell	| broadwell	| x86_64	|
| RS3617RPxs	| Intel Xeon D-1521	| Broadwell	| broadwell	| x86_64	|
| RS3617xs	| Intel Xeon E3-1230 v2	| Bromolow	| bromlow	| x86_64	|
| DS1517+, DS1817+	| Intel Atom C2538	| Avoton	| avoton	| x86_64	|
| RS217	| Marvell Armada 385 88F6820	| Armada38x	| armada38x	| armv7	|
| DS1517, DS1817	| Annapurna Labs Alpine AL-314	| Alpine	| alpine	| armv7	|
---
### x16 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch | Latest DSM	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	| :-----------	|
| RS18016xs+	| Intel Xeon E3-1230 v2	| Bromolow	| bromlow	| x86_64	| 7.4.x	|
| RS2416+, RS2416RP+	| Intel Atom C2538	| Avoton	| avoton	| x86_64	| 7.4.x	|
| DS916+	| Intel Pentium N3710	| Braswell	| braswell	| x86_64	| 7.4.x	|
| DS716+II	| Intel Celeron N3160	| Braswell	| braswell	| x86_64	| 7.4.x	|
| DS716+	| Intel Celeron N3150	| Braswell	| braswell	| x86_64	| 7.4.x	|
| DS216+II, DS416play	| Intel Celeron N3060	| Braswell	| braswell	| x86_64	| 7.4.x	|
| DS216+	| Intel Celeron N3050	| Braswell	| braswell	| x86_64	| 7.4.x	|
| DS416	| Annapurna Labs Alpine AL-212	| Alpine4k	| alpine	| armv7	| 7.4.x	|
| DS116, DS216j, DS216, DS416slim, RS816	| Marvell Armada 385 88F6820	| Armada38x	| armada38x	| armv7	| 7.4.x	|
| DS416j	| Marvell Armada 388 88F6828	| Armada38x	| armada38x	| armv7	| 7.4.x	|
| DS216se	| Marvell Armada 370 88F6707	| Armada370	| armada370	| armv7	| 7.1.1-42962	|
| DS216play	| STM STiH412	| Monaco	| monaco	| armv7	| 7.4.x	|
---
### x15 Series [Latest DSM: 7.1.1-42962]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| RC18015xs+	| Intel Xeon E3-1230 v2	| Bromolow	| bromlow	| x86_64	|
| DS3615xs	| Intel Core i3-4130	| Bromolow	| bromlow	| x86_64	|
| DS415+, DS1515+, DS2415+, DS1815+, RS815+, RS815RP+	| Intel Atom C2538	| Avoton	| avoton	| x86_64	|
| DS415play	| Intel Atom CE5335	| Evansport	| evansport	| i686	|
| DS2015xs	| Annapurna Labs Alpine AL-514	| Alpine	| alpine	| armv7	|
| DS715, DS1515	| Annapurna Labs Alpine AL-314	| Alpine	| alpine	| armv7	|
| DS215+	| Annapurna Labs Alpine AL-212	| Alpine4k	| alpine	| armv7	|
| RS815	| Marvell Armada XP MV78230	| Armadaxp	| armadaxp	| armv7	|
| DS115, DS215j	| Marvell Armada 375 88F6720	| Armada375	| armada375	| armv7	|
| DS115j	| Marvell Armada 370 88F6707	| Armada370	| armada370	| armv7	|
---
### x14 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch | Latest DSM	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	| :-----------	|
| RS3614xs+	| Intel Xeon E3-1230 v2	| Bromolow	| bromlow	| x86_64	| 7.1.1-42962	|
| RS3614xs, RS3614RPxs	| Intel Core i3-4130	| Bromolow	| bromlow	| x86_64	| 7.1.1-42962	|
| RS814+, RS814RP+, RS2414+, RS2414RP+	| Intel Atom D2700	| Cedarview	| cedarview	| x86_64	| 7.1.1-42962	|
| DS214, DS214+, DS414, RS814	| Marvell Armada XP MV78230	| Armadaxp	| armadaxp	| armv7	| 7.1.1-42962	|
| DS114, DS214se, DS414slim, RS214	| Marvell Armada 370 88F6707	| Armada370	| armada370	| armv7	| 7.1.1-42962	|
| EDS14	| Marvell Armada 370 88F6707	| Armada370	| armada370	| armv7	| 6.0.3-8754	|
| DS414j	| Mindspeed Comcerto C2000	| Comcerto2k	| comcerto2k	| armv7	| 7.1.1-42962	|
| DS214play	| Intel Atom CE5335	| Evansport	| evansport	| i686	| 7.1.1-42962	|
---
### x13 Series
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch	| Latest DSM	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	| :-----------	|
| RS3413xs+, RS10613xs+	| Intel Xeon E3-1230 v2	| Bromolow	| bromlow	| x86_64	| 7.1.1-42962	|
| DS713+, DS1513+, DS1813+, DS2413+	| Intel Atom D2700	| Cedarview	| cedarview	| x86_64	| 7.1.1-42962	|
| DS213+, DS413	| Freescale P1022	| Qoriq	| qoriq	| ppc	| 6.2.4-25556	|
| DS213air, DS213, DS413j	| Marvell Kirkwood 88F6282	| 88f628x	| 88f6281	| armv5	| 6.2.4-25556	|
| DS213j	| Marvell Armada 370 88F6707	| Armada370	| armada370	| armv7	| 7.1.1-42962	|
---
### x12 Series [Latest DSM: 6.2.4-25556]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS3612xs, RS3412xs, RS3412RPxs	| Intel Core i3-2100	| Bromolow	| bromlow	| x86_64	|
| DS412+, DS1512+, DS1812+, RS812+, RS812RP+, RS2212+, RS2212RP+	| Intel Atom D2700	| Cedarview	| cedarview	| x86_64	|
| DS712+	| Intel Atom D425	| X86	| x86	| x86_64	|
| DS112, DS112+, DS212, DS212+, RS212, RS812	| Marvell Kirkwood 88F6282	| 88f628x	| 88f6281	| armv5	|
| DS212j	| Marvell Kirkwood 88F6281	| 88f628x	| 88f6281	| armv5	|
| DS112j	| Marvell Kirkwood 88F6702	| 88f628x	| 88f6281	| armv5	|
---
### x11 Series [Latest DSM: 6.2.4-25556]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS3611xs, RS3411xs, RS3411RPxs	| Intel Core i3-2100	| Bromolow	| bromlow	| x86_64	|
| DS411+II, DS1511+, DS2411+, RS2211+, RS2211RP+	| Intel Atom D525	| X86	| x86	| x86_64	|
| DS411+	| Intel Atom D510	| X86	| x86	| x86_64	|
| DS111, DS211, DS211+, DS411slim, DS411, RS411	| Marvell Kirkwood 88F6282	| 88f628x	| 88f6281	| armv5	|
| DS211j, DS411j	| Marvell Kirkwood 88F6281	| 88f628x	| 88f6281	| armv5	|
---
### x10 Series [Latest DSM: 5.2-5967]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS1010+, RS810+, RS810RP+	| Intel Atom D510	| X86	| x86	| x86_64	|
| DS710+	| Intel Atom D410	| X86	| x86	| x86_64	|
| DS110+, DS210+, DS410	| Freescale MPC8533E	| Ppc853x	| ppc853x	| ppc	|
| DS110j, DS210j, DS410j	| Marvell Kirkwood 88F6281	| 88f628x	| 88f6281	| armv5	|
---
### x09 Series [Latest DSM: 4.2-3259]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS109+, DS209+II, DS409+, RS409RP+, DS509+	| Freescale MPC8533	| Ppc853x	| ppc853x	| ppc	|
| DS209+	| Freescale MPC8241	| Ppc824x	| ppc824x	| ppc	|
| DS109, DS209, DS409, DS409slim, RS409	| Marvell Kirkwood 88F6281	| 88f628x	| 88f6281	| armv5	|
| DS109j, DS209j	| Freescale MPC8241	| Powerpc	| powerpc	| ppc	|
---
### x08 Series [Latest DSM: 4.0-2265]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS408, RS408, RS408RP, DS508	| Freescale MPC8533	| Ppc854x	| ppc854x	| ppc	|
| DS108j	| Freescale MPC8241	| Powerpc	| powerpc	| ppc	|
---
### x07 Series [Latest DSM: 3.1-1639]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| DS107+, DS207+, CS407, RS407	| Marvell Feroceon 88f5281	| 88f5281	| 88f5281	| armv5	|
| DS107, DS107e, DS207, CS407e	| Freescale MPC8241	| Powerpc	| powerpc	| ppc	|
---
### USB Station [Latest DSM: 3.2-1983]
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch |
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	|
| USB Station 2	| Marvel Kirkwood 88F6180	| 88f6180	| 88f6180	| armv5	|
---
### Router Models
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch | Latest SRM	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	| :-----------	|
| WRX560	| Qualcomm Hawkeye IPQ8071A	| hawkeye	| _tbd_	| armv7 (toolchain)<br/>(cpu is aarch64)		| 	|
| RT6600ax	| Qualcomm Cypress IPQ6018	| cypress	| cypress	| aarch64 (armv8)	| 	|
| MR2200ac	| Qualcomm IPQ4019	| dakota	| dakota	| armv7	| 	|
| RT2600ac	| Qualcomm IPQ8065	| ipq806x	| ipq806x	| armv7	| 	|
| RT1900ac	| Broadcom BCM58622	| northstarplus	| northstarplus	| armv7	| 1.2.5-8227	|
---
### Network Video Recorder Models
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch | Latest DSM	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	| :-----------	|
| DVA1622	| Intel Celeron J4125	| Geminilake	| geminilake	| x86_64	|
| DVA3221	| Intel Atom C3538	| Denverton	| denverton	| x86_64	|
| DVA3219	| Intel Atom C3538	| Denverton	| denverton	| x86_64	|  6.2.4-25556	|
| NVR1218	| HiSilicon Hi3535	| hi3535	| hi3535	| armv7l	|  6.2.4-25556	|
| NVR216	| HiSilicon Hi3535	| hi3535	| hi3535	| armv7l	|  6.2.4-25556	|
---
### VisualStation Models
| System Model	| CPU Model	| Synology Package Arch	| SynoCommunity Arch	| Generic Arch | Latest VSM	|
| :-----------	| :--------	| :-----------	| :-----------	| :-----------	| :-----------	|
| VS600HD	| Intel Celeron J4125	| Geminilake	| geminilake	| x86_64	|
| VS960HD	| HiSilicon Hi3536	| hi3536	| 	| 	|  3.0.3-3281	|
| VS360HD	| HiSilicon Hi3535	| hi3535	| hi3535	| armv7l	|  5.0.3-6281	|
---