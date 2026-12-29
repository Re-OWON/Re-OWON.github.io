# Re:OWON

## What it is

Re:OWON is a new firmware for a handheld oscilloscope with a multimeter and a signal generator. It is written from scratch and
replaces the firmware that the maker ships: the program of the processor and the design of the measuring chip (the FPGA). It
contains no part of the original firmware. Re:OWON is an independent project and has nothing to do with OWON, the maker of the scope.

## The scope and the original firmware

Re:OWON is made for one model, the **OWON HDS307S**. The first install was tried only from the **original firmware V8.8.2**
(on the scope: System key, System, About). The start of the installer is made for this model and this version only.

## State

There are two installers. "The page" is the installer of this website, which runs in the browser. "The tool" does the same from the
command line and is part of the sources.

**State, December 2026.** The tool has done all three jobs on the one scope of the authors: the first install over the original firmware
(twice), the way back to it (once) and updates (three times). Every checksum was right, and the scope started each time. A backup took about
75 seconds, a first install or the way back a little over three minutes more. The page has not been used with a scope: it is tested
on a PC, against the loader's own code. No write has been cut on a scope, so what the install guide says about cuts describes the programs
and their tests, not an experience.

So: this is early work, proven on one scope. An install can leave a scope that does not start. Read
[the install guide](docs/INSTALL.md) to the end before you begin.

## What you need

- an OWON HDS307S with the original firmware V8.8.2
- a PC with a desktop browser that offers Web Serial, such as Chromium, Chrome or Edge. Firefox, Safari and phones do not work
- a USB cable, and about 11 MB of room on the PC for each backup
- the charger connected the whole time, and a battery reading of 3.5 V or more: the installer refuses to write below it
- the release file `REOWON.UPP`, see below

## The installer

**The installer is not online yet.** Its place on this website will be `installer/`.

It works in three steps: it starts a small program in the scope's memory, takes a backup of the whole scope, then writes the new
firmware. Every step, and what to do when something goes wrong: [the install guide](docs/INSTALL.md).

## The release file

All of Re:OWON is in one file, `REOWON.UPP`. You download it to your PC and choose it in the installer; the same file serves for
the first install, for updates and for a repair.

The file is not offered yet. Its place on this website will be `installer/release/REOWON.UPP`, with the file `manifest.json`
beside it. Its SHA-256 checksum will stand in [site.json](site.json), in the entry of that file. Compare it with the checksum of
your download before you install.

## The way back

The installer can write the original firmware back. It takes it from the backup of your own scope, made before the first install;
no file from OWON is needed. **Without that first backup there is no way back**, and the backup of another scope does not replace
it. The backup is stored on your own PC only. The installer sends nothing anywhere, so nobody else has a copy: keep it in two
places. The steps: [the way back to the original firmware](docs/INSTALL.md#the-way-back-to-the-original-firmware).

## Where the facts come from

The scope has no public documentation. Many facts about its board were learned by studying the original device and its original
firmware. Which ones, and which file formats are kept compatible on purpose: [PROVENANCE.md](docs/PROVENANCE.md). Words of the
project are explained in [GLOSSARY.md](docs/GLOSSARY.md).

## Code of other projects

The firmware contains program libraries and fonts of other projects. Their names, versions and licences:
[THIRD-PARTY.md](docs/THIRD-PARTY.md).

## Licence and sources

No licence has been chosen for Re:OWON yet. Until one is stated here, these pages give you no right to copy or reuse them. The
sources are not public yet.

## Report a fault

There is no public place for fault reports yet. It will be named here.
