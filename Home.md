# E-Cube ELL Data Collection Tool

This page provides the context to the ECUBE ELL Data Collection Tool.

The ECUBE ELL is built with Moodle, the popular free and open source Learning Management System (LMS). However, While the Moodle installation itself is a standard one, the ELL installation process achieves the rather complex feat of installing all of the software dependencies first, including PHP, the Apache webserver and the MySQL database. The ELL installation package is therefore fully self-contained and is installed using a well-oiled installation script.
The tool collects data from the language lab database and the language lab computer's filesystem. The objective is to be able to analyze 

1. students' activities in the LMS and their performance (from the data recorded in the database), and 
2. students' spoken language outputs (from audio recordings saved to the file system).

The Moodle installation is preloaded with student usernames using a standardized naming scheme the incorporates the class, section and individual student roll number values. The teacher role has a similarly standardized username, as does the 'hm' (headmaster / headmistress) role.

The ELL is supported on KITE's own customized Ubuntu distribution KITE OS and on the standard Ubuntu 20.04 distribution. A docker based package is also available [here](https://docker.com) that can of course run anywhere.
