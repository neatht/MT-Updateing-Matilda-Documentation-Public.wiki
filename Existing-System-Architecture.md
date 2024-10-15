# Existing System Architecture

## 
![Architecture Diagram](https://github.com/2024-SWN90017-18/MT-Updating-Matilda/assets/97969553/eb65d768-0748-48fb-848d-ea0ef2addc87)
*Figure 2: Architecture diagram of MATILDA*

##
![Workflow](https://github.com/2024-SWN90017-18/MT-Updating-Matilda/assets/97969553/7b87a4d3-f9e6-4c9f-ac57-72ab8a1860f3)
*Figure 3: Architecture diagram of Instance Space Analysis system*

## Summary

MATILDA is a comprehensive system structured into two primary components, each serving distinct roles within the system's architecture:

### MATILDA Web Interface:

 - Built using Spring MVC and JSP within a Java environment, MATILIDA's web interface facilitates interaction with users' browsers, handling HTTP requests and responses. The Web is hosted on Virtual Machines within the Melbourne Research Cloud.

 - The User Interface (UI) is crafted with HTML, CSS, and JavaScript, featuring essential pages such as registration, user feedback, login, access denial, and a user dashboard. It employs AJAX for dynamic content loading and form submissions, ensuring a responsive user experience. Security measures like CAPTCHA and dynamic form validation are integrated to safeguard and enhance user interactions.

 - The Web Server leverages Spring MVC for request/response handling and incorporates Spring Security for robust authentication, authorization, and session management. Features include persistent token-based and security mechanisms like URL encryption/decryption for protected data sharing and communication.

### Instance Space Analysis Engine:
 - Serving as the computational core of MATILDA, the Instance Space Analysis is executed through MATLAB scripts, primarily hosted on Virtual Machines within the Melbourne Research Cloud.

 - Users interact with the system through the web interface, from which they can initiate computational jobs. These jobs are managed by a job scheduling system, Slurm, which arrange the workload across the available computational resources. Slurm queues the jobs and manages their execution order, resource allocation, and runtime scheduling.

 - Scheduled jobs are executed via bash scripts, which activate the MATLAB code on the designated processing core of the Virtual Machine. The MATLAB scripts are responsible for analytical computations necessary for the instance space analysis. The integration of MATLAB with Slurm ensures that the computational processes are efficient and scalable, allowing MATILIDA to handle complex analyses and large datasets effectively.

 - Post-analysis, the results are compiled into an output file, sent back to the web server, and displayed on the website, providing users with accessible and actionable insights.

### Data Storage and Management:

 - MATILDA integrates with a MySQL database for storage of user and application data, utilizing Hibernate as the ORM tool within the Spring framework. It facilitates efficient data management and retrieval, supporting the application's complex data-handling requirements.
