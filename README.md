# CS305-Software-Security

CS 305 Portfolio: Artemis Financial Security Assessment

Client Summary and Requirements
The client for this project was Artemis Financial, a consulting company that creates individualized financial plans for savings, retirement, and investments. The company wanted to modernize their software operations to ensure the highest level of security for their clients. specifically, they needed to address vulnerabilities in their web application by adding a file verification step (checksums) to ensure data integrity and securing external communications using the HTTPS protocol to protect data in transit.

Reflections on Security and Value
During this project, I did well in identifying the specific areas where the application was vulnerable to interception and tampering. I successfully refactored the code to implement industry-standard encryption without breaking the application's core functionality. Coding securely is critical because it protects an organization from data breaches, financial loss, and reputational damage. By implementing robust security measures, we add value to the company's overall well-being by ensuring business continuity and maintaining client trust.

Challenges and Learnings
The most challenging part of the vulnerability assessment was dealing with the configuration of the OWASP Dependency-Check tool. Specifically, troubleshooting the connectivity issues with the National Vulnerability Database (NVD) API required patience and a deeper understanding of how static analysis tools interact with external data sources. However, this was also the most helpful part, as it taught me how to interpret build logs and manually verify security artifacts when automated tools encounter environmental errors.

Layers of Security
I increased the layers of security by implementing a "Defense in Depth" strategy.

Data Integrity: I implemented SHA-256 hashing to ensure that data has not been altered.

Transport Security: I generated a self-signed certificate and configured the server to use HTTPS (TLS/SSL), ensuring that data is encrypted while moving across the network. In the future, I would continue to use the Vulnerability Assessment Process Flow diagram to systematically identify risks and use tools like OWASP ZAP or Dependency-Check to decide which mitigation techniques are necessary.

Verification and Testing
To ensure the software was functional and secure, I performed both manual and automated testing.

Functional Testing: I manually ran the server and accessed the web application via a browser to verify that the SHA-256 hash was generated correctly and that the site loaded over port 8443 (HTTPS).

Security Verification: After refactoring the code, I re-ran the Maven Dependency-Check plugin. This static analysis step ensured that the new libraries and code changes I introduced did not bring in any new known vulnerabilities (CVEs).

Tools and Practices
The resources that will be most helpful in future assignments include:

Java Keytool: For generating cryptographic keys and certificates.

Maven Dependency-Check: For automating the detection of vulnerable third-party libraries.

Secure Coding Libraries: specifically java.security.MessageDigest for implementing hashing algorithms.

Showcase for Employers
From this assignment, I would show future employers the refactored SslServerApplication.java code and the Practices for Secure Software Report. These items demonstrate my ability to take a functional requirement (secure data transfer) and technically implement it using modern encryption standards (SHA-256/TLS) while documenting the security verification process professionally.
