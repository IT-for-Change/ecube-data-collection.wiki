# E-Cube ELL Data Collection Tool

This page provides the context to the ECUBE ELL Data Collection Tool.

The ECUBE ELL is built with Moodle, the popular free and open source Learning Management System (LMS). The installed Moodle software itself is a standard one with minor theme customizations, but the ELL installation process achieves the rather complex feat of installing all of the software dependencies first, including PHP, the Apache webserver and the MySQL database. The ELL is therefore a fully self-contained package and is installed using a neat script.

The tool collects data from the language lab database and the language lab computer's filesystem. The objective is to be able to analyze 

1. students' activities in the LMS and their performance (from the data recorded in the database), and 
2. students' spoken language outputs (from audio recordings saved to the file system).

The Moodle installation is preloaded with student usernames using a standardized naming scheme the incorporates the class, section and individual student roll number values. The teacher role has a similarly standardized username, as does the 'hm' (headmaster / headmistress) role.

The ELL is supported on KITE's own customized Ubuntu distribution KITE OS and on the standard Ubuntu 20.04 distribution. The software download package is [here](https://kite.kerala.gov.in/llabdownload.html). A docker based package is also available for download (Direct [link](https://kite.kerala.gov.in/KITE/downloads/ecube_docker.tar.gz)). The docker package can of course run on any system that can run docker. 

# Why do we need this tool?

The ECUBE ELL software is designed to be completely self-contained to be used offline on a workstation. Given that the ELL caters to multiple levels of language learners spread across grades and classrooms, a typical school deployment of the ELL will involve installations of ELL on multiple workstations. Thus, student usage data is fragmented across computers by design. To collect data from each of the ELL workstations in a manner that will facilitate their aggregation later, a custom tool is necessary. This tool fulfills the need.

The companion tool to aggregate the data extracted from each of the systems for ease of analysis in under development. 