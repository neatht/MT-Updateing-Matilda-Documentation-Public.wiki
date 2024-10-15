# Overview
**Client:** Dr. Mario Andres Munoz Acosta 

**Project Mentor:** Ben Golding

**Project Name:** Updating MATILDA (Melbourne Algorithm Test Instance Library with Data Analytics)

The Melbourne Algorithm Test Instance Library with Data Analytics (MATILDA)  (https://matilda.unimelb.edu.au/matilda/) is a cloud research platform for experimental algorithmics. It implements the Instance Space Analysis methodology, which supports the analysis and design of new algorithms by providing automated analysis of experimental data. It has been successfully applied across a variety of fields such as combinatorial optimisation, continuous black-box optimisation, machine learning, time series forecasting, and software testing. MATILDA provides, besides interactive tools, access to code and data from previous published studies. MATILDA has a JavaScript front-end and a MATILAB back-end, each one deployed on independent virtual machines, with one and sixteen cores respectively. Users can request accounts to access MATILDA, and submit jobs managed through SLURM.  It is being used for over 150 unique users worldwide, and over 10000 total views of its download page since 2019.

Unfortunately, MATILDA has limited maintenance and support. Hence, it is becoming unable to maintain and enlarge its user base. The objective of this project will be to significantly upgrade MATILDA's capabilities, both in its front and back ends. The main tasks will be:

To change the back-end codebase from MATLAB to Python.
To convert the job management system to independent VM, following industry best practice.
Implement better user and data management systems, including password recovery, two-factor authentication and other industry best practices.
Better integration with existing platforms, such as FigShare and GitHub.

**Project Methodology:** https://matilda.unimelb.edu.au/matilda/our-methodology

# Project Requirements: 

## Minimum Viable Products: 
* Convert Matlab implementation to Python with matching outputs.
* Add New Staging architecture. 
* More efficient functionality, including input checking and error handling.
* Comprehensive documentation with well-commented code.



## Must Have: 
* Faster performance than the Matlab implementation, with optimisation and error handling.
* Extendable and maintainable design.
* Works with Viveck's dashboard 

## Should Have
* A basic website for demo. 
* A Python backend that's compatible with the local dashboard.

## Not Have
* Create a new interface from scratch to replace the current Java frontend
* Password recovery
* Slurm issues

## Acceptance Criteria & Tests

### 1. Migration

1. **Test Case:** Verify that instance space analysis provides insights into algorithm performance while maintaining consistency with previous results.
   - **Steps:**
     1. Perform instance space analysis for a selected algorithm using the new Python system.
     2. Compare the generated metrics and visualizations with the corresponding results obtained from the previous MATLAB system.
     3. Verify that the new results are consistent with the old results, ensuring continuity in analysis methodologies.
   - **Expected Result:** The instance space analysis should provide insights into algorithm performance across various problem instances, with consistency in results compared to the previous MATLAB system.

2. **Test Case:** Verify that the website functions properly after migration to Django, and the same functionalities are obtained as with the Java system.
   - **Steps:**
     1. Access the MATILDA website after the migration to Django.
     2. Navigate through different pages and features.
     3. Perform actions that were previously available with the Java system.
     4. Compare the available functionalities from the Django system with the results obtained from the Java system.
   - **Expected Result:** The website should function without any disruptions or loss of functionality, and the analysis results should be consistent with those obtained from the previous system.




# User Stories (Given by the Client)

NOTE: Since our project requires us to upgrade the existing MATILDA system from MATLAB to Python, the following User Stories are the system's existing capabilities, and our team will use them to ensure that the new system produces the same results as the existing one.

| ID | As a | I want to | So that
| --- | --- | --- | --- |
| US1 | researcher | be able to submit jobs to run on the MATLIDA system | I can validate the correctness of my algorithm across various test instances|
| US2 | researcher | see the output and status of each of the various stages of a job (e.g. loading, preparing data) | I can see that I have inputted the correct parameters and instances as input|
| US3 | researcher |  view the visualisations and outputs of my job | I can get a better understanding of the performance of my algorithm across various test instances|
| US4 | researcher | view the user dashboard | I can see the results and status of existing and ongoing jobs that I have submitted|
| US5 | researcher | view the library of problems | I can see examples of the various algorithms that can be tested, and have already been tested, and learn how to configure and run new jobs|
| US6 | researcher | view the getting started and video tutorials | I can get a better understanding of how to use the MATILDA system to run and test my algorithms|
| US7 | researcher | be able to create an account | I can run and test my algorithms on the MATILDA system|
| US8 | researcher | be able to login to my account | I can run and test my algorithms on the MATILDA system, as well as well existing and ongoing jobs|
| US9 |  researcher | be able to have the option to re-create a new password when I forget my old one | maintain access to my past jobs, and submit new ones to my existing account|
| US10 | administrator | to be able to approve or decline new user requests | I can restrict the use of MATILDA for research purposes|

