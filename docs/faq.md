# Frequently Asked Questions

The frequently asked questions for WWIV are separated by category.

### Table of Contents

[TOC] 

### Chains

Why does WWIV say that NetFoss isn't installed correctly.

	WWIV doesn't include NetFoss. Download NETF125.ZIP from
	https://github.com/wwivbbs/wwiv/raw/507c7dd43b09479b1b3e526eeab79330688fc953/install/platform/win32/NETF125.ZIP
	and extract it into C:\WWIV\NETFOSS (assuming that C:\wwiv is where
	WWIV is installed), or into the directory NETFOSS_DIR in wwiv.ini names.
	WWIV looks for netfoss.com in that directory.

### Linux

Why do I get a sigsegv at startup?

	Make sure your user is correct, if WWIV can not write to the logs directory
	(either the current directory or the logs directory specified in WWIVconfig)
	then the BBS or command will crash.

Does WWIV support ARM64

	WWIV seems to run on a Raspberry PI 4 without issue. We have a pre-compiled binary
	built on raspian

