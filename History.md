A historical overview of the libyal projects and related publications, listed by year of creation.

### Publications
#### 2012

##### Infiltrate the Vault: Security Analysis and Decryption of Lion Full Disk Encryption
[Infiltrate the Vault: Security Analysis and Decryption of Lion Full Disk Encryption](http://eprint.iacr.org/2012/374.pdf) discusses FileVault 2 (or FileVault Full Disk Encryption) and its structures to perform the volume decryption.

##### Windowless Shadow Snapshots
[Windowless Shadow Snapshots](https://googledrive.com/host/0B3fBvzttpiiSZDZXRFVMdnZCeHc/Paper%20-%20Windowless%20Shadow%20Snapshots.pdf) discusses forensic analysis of Volume Shadow Snapshots (VSS) without using Windows. The work in paper was presented at the Open Source Digital Forensics Conference 2012.

#### 2010
##### Windows Search forensics
[Windows Search forensics](https://googledrive.com/host/0B3fBvzttpiiSN082cmxsbHB0anc/Forensic%20analysis%20of%20the%20Windows%20Search%20database.pdf) discusses forensic analysis of Windows Search database files.

#### 2009
##### Shrinking the gap: Carving NTFS-compressed files
[Shrinking the gap: Carving NTFS-compressed files](https://googledrive.com/host/0B3fBvzttpiiSXzFYdm55enhGLU0/Carving%20for%20NTFS%20compressed%20files.pdf) discusses carving/recovering deleted NTFS compressed files.

##### Email and appointment falsification analysis
[Email and appointment falsification analysis](https://googledrive.com/host/0B3fBvzttpiiScU9qcG5ScEZKZE0/PFF%20forensics%20-%20e-mail%20and%20appoinment%20falsification%20analysis.pdf) discusses techniques for detecting email and appointment falsification in Outlook PST/OST files.

##### Personal Folder File (PFF) forensics
[Personal Folder File (PFF) forensics](https://googledrive.com/host/0B3fBvzttpiiScU9qcG5ScEZKZE0/PFF%20Forensics%20-%20analyzing%20the%20horrible%20reference%20file%20format.pdf) discusses forensic analysis of Outlook PST/OST files.

#### 2007
##### Analysis of 2007 DFRWS forensic carving challenge, the 07 smart carving approach
[Analysis of 2007 DFRWS forensic carving challenge, the 07 smart carving approach](https://googledrive.com/host/0B3fBvzttpiiSXzFYdm55enhGLU0/dfrws2007_carving_challenge.pdf) discusses findings for the DFRWS 2007 carving challenge and how to improve carving.

#### 2006
##### Analysis of 2006 DFRWS forensic carving challenge, a smart carving approach
[Analysis of 2006 DFRWS forensic carving challenge, a smart carving approach](https://host/0B3fBvzttpiiSXzFYdm55enhGLU0/dfrws2006_carving_challenge.pdf) discusses findings for the DFRWS 2006 carving challenge and how to improve carving.

##### Native EnCase evidence file support within the SleuthKit
[Native EnCase evidence file support within the SleuthKit](http://www.sleuthkit.org/informer/sleuthkit-informer-23.txt) discusses Expert Witness Compression format and the integration of libewf into the SleuthKit.

### Projects
#### 2014
##### libsigscan
The [libagdb project](https://github.com/libyal/libagdb) provides a library and tooling for binary signature scanning. It is C rewrite of the Python signature scanner used in [dfVFS](https://github.com/log2timeline/dfvfs) and [plaso](https://github.com/log2timeline/plaso) at the time.

##### documentation
The [documentation project](https://github.com/libyal/documentation) provides a home for various file format working documents.

##### libagdb
The [libagdb project](https://github.com/libyal/libagdb) provides a library and tooling for reading Windows SuperFetch database (AGDB) format. SuperFetch used by Windows, which we occasionally encounter in investigations.

##### libmdmp
The [libmdmp project](https://github.com/libyal/libmdmp) provides a library and tooling for reading Windows Minidump (MDPM) format. Minidump is primarily used by Windows, which we occasionally encounter in investigations.

##### esedb-kb
The [esedb-kb project](https://github.com/libyal/esedb-kb) is dedicated to various Extensible Storage Engine (ESE) Database File resources initially intended for forensics analysis.

##### libvslvm
The [libvslvm project](https://github.com/libyal/libvslvm) provides a library and tooling for reading Linux Logical Volume Manager (LVM) volume system format. LVM is used by Linux, which we occasionally encounter in investigations.

#### 2013
##### Digital Forensics Virtual File System (dfVFS)
The Digital Forensics Virtual File System or [dfVFS project](https://github.com/log2timeline/dfvfs/) provides read-only access to file-system objects from various storage media types and file formats. The goal of dfVFS is to provide a generic interface for accessing file-system objects, for which it uses several back-ends that provide the actual implementation of the various storage media types, volume systems and file systems.

Though dfVFS is not a libyal project it is closely related. dfVFS relies on several libyal projects like libqcow and libvshadow and is used libyal projects like winreg-kb and winevt-kb.

##### libluksde
The [libluksde project](https://github.com/libyal/libluksde) provides a library and tooling for reading LUKS Disk Encryption encrypted volumes. LUKS is used by Linux, which we occasionally encounter in investigations.

##### libcreg
The [libcreg project](https://github.com/libyal/libcreg) provides a library and tooling to support the Windows 9x/Me Registry File (CREG) format. The Windows Registry contain useful artifacts for incident response and forensic analysis.

##### winevt-kb
The [winevt-kb project](https://github.com/libyal/winevt-kb) is dedicated to various Windows Event Log resources initially intended for forensics analysis.

##### winreg-kb
The [winreg-kb project](https://github.com/libyal/winreg-kb) is dedicated to various Windows Registry resources initially intended for forensics analysis.

#### 2012
##### libfsrefs
The [libfsrefs project](https://github.com/libyal/libfsrefs) provides a library support the Resilient File System (ReFS). The ReFs format has not been made public by Microsoft.

##### libvhdi
The [libvhdi project](https://github.com/libyal/libvhdi) provides a library and tooling for reading the Virtual Hard Disk (VHD) image format. VHD is used by various Microsoft virtualization products like Virtual PC, Virtual Server and Hyper-V Server, which we occasionally encounter in investigations.

##### libyal
The [libyal project](https://github.com/libyal/libyal) provides an overview of the different projects and home for scripts to help maintain the projects.

#### 2011
##### libfvde
The [libfvde project](https://github.com/libyal/libfvde) provides a library and tooling for reading FileVault2 Drive Encryption (FVDE) encrypted volumes. As of Lion the MacOS-X operating system provide the functionality to encrypt the system volume. The project aimed to provided more insight into this format and to the create tooling. Currently work is in progress to add support for CoreStorage encrypted non-system volumes and Mac OS X 10.8 support.

##### libbde
The [libbde project](https://github.com/libyal/libbde) provides a library and tooling for reading BitLocker Drive Encryption (BDE) encrypted volumes. As of Vista some version of the Windows operating system provide the functionality to encrypt the system volume. The project aimed to improve the currently available tooling, additionally it provided more insight into this format.

##### libevtx
The [libevtx project](https://github.com/libyal/libevtx) provides a library and tooling to read Windows EventLog (EVTX) files. The EVT format was superseded by the EVTX format in Windows Vista. The EVTX format used a binary XML variant with templating to store the events. The project aims to improve the currently available tooling.

##### libevt
The [libevt project](https://github.com/libyal/libevt) provides a library and tooling for reading Windows EventLog (EVT) files. The project aims to improve the currently available tooling. To fully reconstruct the event logs, information from the Windows Registry is needed to determine the name of the PE/COFF executable files that contain the event messages strings.

During the project the additional cross-platform libraries libexe and libwrc were created for this purpose. Making this work cross-platform can be tricky because of the difference in case-sensitivity between the various operating systems and file systems.

##### libexe
The [libexe project](https://github.com/libyal/libexe) provides a library and tooling for reading DOS/Windows executable files. This functionality was initially needed for retrieving EventLog message strings from executable files.

##### libwrc
The [libwrc project](https://github.com/libyal/libwrc) provides a library and tooling reading resource structures from the .rsrc stream in PE/COFF files. This functionality was initially needed for retrieving EventLog message strings, which requires being able to parse part of the multi-language user interface (MUI) resources in PE/COFF executable files.

##### libscca
The [libscca project](https://github.com/libyal/libscca) provides a library and tooling to read Windows Prefetch (PF) files, which have a SCCA file signature. The project aims to improve the currently available tooling.

This project was previously known as libpf, but the name was changed due to name conflicts with existing projects.

##### libvshadow
The [libvshadow project](https://github.com/libyal/libvshadow) provides a library and tooling for reading Volume Service Snapshot (VSS) volumes. As of Vista the Windows operating system can make snapshots of volumes using VSS. These snapshots can be used to reconstruct earlier versions of the file system and file data. The VSS format has not been made public by Microsoft.

##### libqcow
The [libqcow project](https://github.com/libyal/libqcow) provides a library and tooling to support the QEMU Copy-On-Write (QCOW) image format. It was initially created to be access QCOW images from other forensic tooling like the SleuthKit, but was extended with a FUSE mount tool to be less dependent on the roadmap of other projects.

##### libodraw
The [libodraw project](https://github.com/libyal/libodraw) provides a library to support the RAW optical disc images. These images a typical 'dd' or raw copies of optical discs like CD-ROM, DVD, BD that come in the form of BIN/CUE or ISO/CUE. It was initially created to be used in the tooling provided by libewf.

#### 2010
##### libfsntfs
The [libfsntfs project](https://github.com/libyal/libfsntfs) provides a library support the New Technology File System (NTFS). The NTFS format has not been made public by Microsoft.

##### libfsclfs
The [libfsclfs project](https://github.com/libyal/libfsclfs) provides a library support the Windows Common Log File System (CFLS). CLFS is a transaction journal/log format used in Transactional NTFS (TxF) and Transactional Registry (TxR). The project aims to look for artifacts useful for incident response and forensic analysis. The CLFS, TxF and TxR formats have not been made public by Microsoft.

##### libwtcdb
The [libwtcdb project](https://github.com/libyal/libwtcdb) provides a library to support the Windows (Vista/7) Explorer thumbnail cache database format (thumbcache.db). The thumbcache.db format has not been made public by Microsoft.

##### libnsfdb
The [libnsfdb project](https://github.com/libyal/libnsfdb) provides a library and tools to read the Notes Storage Facility (NSF) database file format. The NSF database format is used in Lotus Notes/Domino files which contain useful artifacts for forensic analysis. The NSF format has not been made public by Lotus/IBM.
This project currently only provides basic format access.

##### libfwsi
The [libfwsi project](https://github.com/libyal/libfwsi) provides a Windows Shell Item format as used in other file formats like Windows Shortcut files and the Windows Registry. The Shell Item format has not been made public by Microsoft.

##### libfguid
The [libfguid project](https://github.com/libyal/libfguid) provides a library to support the GUID/UUID format as used in other file formats. It was initially created to support the GUID format in libpff but proved to be useful in nearly every library that read a Windows format.

##### libsmdev
The [libsmdev project](https://github.com/libyal/libsmdev) provides a library to read from storage media devices on multiple platforms like Linux, MacOS-X, Windows. It was initially created to be used in the tooling provided by libewf.

##### libsmraw
The [libsmraw project](https://github.com/libyal/libsmraw) provides a library and tooling to support the (split) RAW storage media images. These images a typical 'dd' or raw copies of hard drives, flash drives, floppies. It was initially created to be used in the tooling provided by libewf, but was extended with a tool to easily FUSE mount split RAW images.

#### 2009
##### libesedb
The [libesedb project](https://github.com/libyal/libesedb) provides a library and tooling to support the Extensible Storage Engine (ESE) database format. This database format is used by various subsystems in Microsoft products, e.g. Windows Search, Exchange Server, Active Directory. These databases contain useful artifacts for incident response and forensic analysis. The ESEDB format has not been made public by Microsoft.

##### libvmdk
The [libvmdk project](https://github.com/libyal/libvmdk) provides a library and tooling t to support the VMware Virtual Disk (VMDK) format. VMDK is used by various VMWare virtualization products like VMWare Workstation, VMWare Server and ESX Server, which we occasionally encounter in investigations.

##### liblnk
The [liblnk project](https://github.com/libyal/liblnk) provides a library and tooling to support the Windows Shortcut File (LNK) format. Shortcuts contain useful artifacts for incident response and forensic analysis.

##### libregf
The [libregf project](https://github.com/libyal/libregf) provides a library and tooling to support the Windows NT Registry File (REGF) format. The Windows Registry contain useful artifacts for incident response and forensic analysis.

##### libmsiecf
The [libmsiecf project](https://github.com/libyal/libmsiecf) provides a library and tooling to support the Microsoft Internet Explorer (MSIE) Cache File format. These files are also referred to index.dat files and can provide information about browsed history which are useful artifacts for incident response and forensic analysis. The index.dat format has not been made public by Microsoft.

##### libnk2
The [libnk2 project](https://github.com/libyal/libnk2) provides a library and tooling to support the Nickfile (NK2) format. NK2 files are also known as the Outlook aliases files which contain useful artifacts for forensic analysis. The NK2 format has not been made public by Microsoft.

##### libfdatetime
The [libfdatetime project](https://github.com/libyal/libfdatetime) provides a library to support various data and time formats as used in other file formats. It provides support for Windows filetime, DOS/FAT date and/or time, NSF Julian Day, Unix/POSIX 32-bit timestamp. It was initially created to support the various date time formats in libpff but proved to be useful in nearly every library that read a Windows format.

##### libbfio
The [libbfio project](https://github.com/libyal/libbfio) provides a library to provide basic file input/output abstraction. Libbfio is used in multiple other libraries like libewf, libmsiecf, libnk2, libolecf and libpff. It is used to chain I/O to support file-in-file access to e.g. interface with Python file-like objects.

#### 2008
##### libolecf
The [libolecf project](https://github.com/libyal/libolecf) provides a library and tools to support the OLE 2 Compound File (OLECF) format. The OLECF format is used to store Microsoft Office files, the Windows XP thumbnail database (thumbs.db) and contain useful artifacts for forensic analysis.

##### libuna
The [libuna project](https://github.com/libyal/libuna) provides a library and tooling for ASCII to Unicode conversion. It provides support for various Windows codepages, like 874, 932, 936, 949, 950, 1250 through 1258, the ISO 8859 and KOI8 codepages. Is also supports various Unicode encodings like UTF 7, 8, 16 and 32, and base 16, 32 and 64 encoding. The tooling also provides functionality to perform byte-order mark (BOM) and end of line conversions. It was initially created to support the various encodings in libpff but proved to be useful in nearly every library that read a Windows format.

##### libpff
The [libpff project](https://github.com/libyal/libpff) provides a library to support the Personal Folder File (PFF) format and tooling to process such files. The PFF format is used in Outlook PST and OST files which contain useful artifacts for forensic analysis. It is a complete rewrite for forensic analysis purposes based on the versions of [libpst](http://www.five-ten-sg.com/libpst/) available at the time.

##### libtableau
The [libtableau project](https://github.com/libyal/libtableau) provides Linux/Unix library to support reading values from the Tableau(TM) forensic bridges (write blockers) based on [tableau-parm](http://projects.sentinelchicken.org/tableau-parm/).

#### 2007
##### revit07
[revit07](https://github.com/libyal/reviveit), still a proof-of-concept, is a rewrite of revit06. The engine for file format carving was improved, using other characteristics like byte entropy drops and rises. Also basic fragmentation handling was added.

#### 2006
##### revit06
[revit06](https://github.com/libyal/reviveit) is a proof-of-concept file carving application. This carver implement the concept of file format carving to larger extent than carver tools before. It also is one of the first carvers that distinguishes between known fragments and completely carved files.

##### libewf
The [libewf project](https://github.com/libyal/libewf) provides a library and tooling to support the Expert Witness Compression Format (EWF). It support various EWF variant from EnCase 1 to 7, FTK Imager (E01 and Ex01), SMART (s01) and Logical Evidence Files (L01 and Lx01). The extension to the EWF version 1 format have not been made public by Guidance Software. Guidance Software has published part of the EWF version 2 format specification.