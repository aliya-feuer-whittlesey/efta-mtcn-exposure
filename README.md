# EFTA MTCN Exposure Through Inconsistent Redaction

While collecting files from the Department of Justice Epstein Files library, I found the same April 8, 2014 email thread released twice under two different Bates numbers, EFTA00669028 and EFTA01927561. The two releases were redacted differently. One hides the Western Union tracking number (MTCN) and the recipient's city and shows the full Cc line. The other hides Epstein's surname and email address and shows the tracking number and the city. Read together, they show a $405 Western Union transfer sent by Bella Klein of New York to a recipient in Tashkent, Uzbekistan, under MTCN 6189812725, with Jeffrey Epstein copied at jeevacation@gmail.com.

## What I Did

I hashed both PDFs in FTK Imager and HashCalc, staged them on a FAT32 volume, and imaged it with FTK Imager. The first image verified but did not contain the PDFs, and access to that lab environment ended with the course, so I re-hashed, re-staged, and re-imaged the evidence in a second environment and documented both acquisitions. I examined the image in EnCase and Autopsy, ran keyword searches in Autopsy on the tracking number, "MTCN," and the Bates numbers, checked metadata in Autopsy and FOCA, documented the case and chain of custody in OSForensics, and examined each PDF's internal structure in the OSForensics hex viewer.

## Findings

The MD5 and SHA1 values matched across every tool and both environments, so the evidence did not change from staging through export. Each redaction is burned into its page image, and the text layer was generated from the already redacted image, so neither file leaks redacted text on its own. The information is exposed only because the two releases were redacted differently. An earlier R1 Bates stamp on EFTA01927561, along with different page sizes, image dimensions, and color spaces, shows the email went through more than one production and the redactions were never reconciled.

## Tools

FTK Imager 4.7.2.11, HashCalc, EnCase Forensic, Autopsy 4.21.0, FOCA 3.4, and OSForensics 8.1, run in UMGC virtual labs.

## Author

Aliya Feuer-Whittlesey
