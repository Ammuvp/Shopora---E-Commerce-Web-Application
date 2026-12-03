# Shopora---E-Commerce-Web-Application
Web Application Security Testing and SQL Injection Detection using Node.js, Express.js and Application Logging.
# Shopora – SQL Injection Detection via Web Logging

## Project Overview
Shopora is a vulnerable web application developed using Node.js and Express.js for cybersecurity testing and learning purposes.

This project focuses on identifying SQL injection attempts through application-level web logging. Suspicious activities and database errors are recorded in log files to support security monitoring and investigation.

## Project Objectives
- Understand SQL injection vulnerabilities in web applications.
- Identify suspicious user inputs and potentially malicious requests.
- Implement application-level logging for security monitoring.
- Analyze web logs to identify SQL injection attempts.
- Perform security testing and document remediation recommendations.

## Technologies Used
- **Node.js** – JavaScript runtime environment.
- **Express.js** – Web application framework.
- **SQLite** – Database management.
- **Morgan** – HTTP request logging.
- **Burp Suite** – Web application security testing.
- **Nmap** – Network scanning.
- **Nikto** – Web server vulnerability scanning.

## Project Implementation

1. Developed a vulnerable web application using Node.js and Express.js.
2. Configured SQLite as the application database.
3. Implemented application logging to record security-related events.
4. Generated test requests to examine SQL injection behavior.
5. Recorded suspicious activities and database errors in web logs.
6. Analyzed the collected logs to identify potential security issues.
7. Documented findings and remediation recommendations.

## Security Logging

The application records different security-related events, including:

- **[LOGIN]** – Login-related activities.
- **[SQLI_ATTEMPT]** – Suspected SQL injection attempts.
- **[SQL_ERROR]** – Database-related errors.

These log entries help identify suspicious application activity and support further investigation.

## Security Testing Tools

The following tools were used for application security assessment:

- **Nmap:** Network and service scanning.
- **Nikto:** Web server security assessment.
- **Burp Suite:** Intercepting and testing HTTP requests and identifying potential web application vulnerabilities.

## Vulnerability Testing

SQL injection testing was performed in a controlled lab environment to understand how malicious inputs can affect database queries.

Testing evidence and relevant findings are documented through screenshots and the project report.

## Remediation Recommendations

- Use parameterized SQL queries and prepared statements.
- Validate and sanitize user inputs.
- Avoid exposing database errors to users.
- Implement secure authentication and access controls.
- Monitor application logs for suspicious activities.
- Follow secure coding practices and conduct regular security testing.

## Project Outcome

This project provided practical experience in web application security testing, SQL injection analysis, application-level logging, security event investigation and vulnerability remediation.

## Disclaimer

This project was developed for educational and cybersecurity learning purposes in a controlled lab environment. Security testing was performed only on the authorized application.

## Author
**Vishnupriya L**

GitHub: [@Ammuvp](https://github.com/Ammuvp)
