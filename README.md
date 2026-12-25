# Project Arcturus

Original Arduino and OpenMV robotics project from the two-week iDTech Autonomous and Self Driving Robotics Lab, hosted at MIT in July 2019. The camera source header dates the main OpenMV script to July 9, 2019.

The project explored embedded robotics, machine vision and PID-based template following. The original goal was human following; the implemented demonstration tracked a bitmap template of the letter A. The OpenMV camera was programmed in Python and communicated with the Arduino via UART. The Arduino source contains motor control, state-machine and ultrasonic distance-sensing code.

## Archived source

- `arduino/Final_Project_1/Final_Project/` through `arduino/Final_Project_4/Final_Project/`: recovered variants of the original Arduino sketch. The folder and primary sketch names are retained for Arduino IDE compatibility.
- `arduino/Aidan_sRobot1/`: an additional related sketch recovered separately, identified by the same serial-template tracking and PID control interface.
- `openmv/OpenMV_1/OpenMV/`: recovered original `finalProject.py`, template-matching and UART experiments, and the referenced `lettertemplate.bmp`.
- `openmv/OpenMV_2/OpenMV/` and `openmv/OpenMV_3/OpenMV/`: additional recovered template-matching and UART experiments and referenced template asset.
- `SOURCE_MANIFEST.tsv`: source location relative to the original repository collection, file size and SHA-256 hash for each recovered file.

## Preservation status

These are historical source snapshots, not reconstructed Git history or a modernised implementation. Their folder numbering is preserved; it does not establish creation order. Source bytes, names, comments and known incomplete code are unchanged, including empty sketch tabs and experimental variants. The original files remain untouched. The wider OpenMV coursework directory contained unrelated examples and personal assets; this archive includes only source and template assets directly associated with the project. No build or hardware test has been performed, and this is not a ready-to-deploy release. In particular, the recovered `finalProject.py` contains incomplete syntax in a historical branch of the script.

The later Northeastern Cornerstone Raspberry Pi Surveillance Robot is a separate project, with its own [repository](https://github.com/ArcKnight01/Northeastern-University-CoE-Final-Project-Surveillance-Robot), and is not included here.

[Project portfolio](https://arcknight01.github.io/project-arcturus-personal-robot/)
