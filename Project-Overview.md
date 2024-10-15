# Project Overview

**Client:** Dr. Mario Andrés Muñoz

**Project Mentor:** Ben Golding

**Project Name:** Updating MATILDA (Melbourne Algorithm Test Instance Library with Data Analytics)

The Melbourne Algorithm Test Instance Library with Data Analytics (MATILDA)  (https://matilda.unimelb.edu.au/matilda/) is a cloud research platform for experimental algorithmics. It implements the Instance Space Analysis methodology, which supports the analysis and design of new algorithms by providing automated analysis of experimental data. It has been successfully applied across a variety of fields such as combinatorial optimisation, continuous black-box optimisation, machine learning, time series forecasting, and software testing. MATILDA provides, besides interactive tools, access to code and data from previous published studies. MATILDA has a JavaScript front-end and a MATILAB back-end, each one deployed on independent virtual machines, with one and sixteen cores respectively. Users can request accounts to access MATILDA, and submit jobs managed through SLURM.  It is being used for over 150 unique users worldwide, and over 10000 total views of its download page since 2019.

Unfortunately, MATILDA has limited maintenance and support. Hence, it is becoming unable to maintain and enlarge its user base. The objective of this project will be to significantly upgrade MATILDA's capabilities, both in its front and back ends. The main tasks will be:

- To change the back-end codebase from MATLAB to Python.
- To convert the job management system to independent VM, following industry best practice.
- Implement better user and data management systems, including password recovery, two-factor authentication and other industry best practices.
- Better integration with existing platforms, such as FigShare and GitHub.
