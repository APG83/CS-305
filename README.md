## 🧩 CS 305 Module Eight Journal – Project Two: Artemis Financial Practices for Secure Software

**Name:** Adam Gomez
**Course:** CS 305 – Software Security
**Date:** 10/23/2025
**Instructor:** Kevin Matthe Caramancion

---

### 1. Briefly summarize your client and its software requirements.

My client, **Artemis Financial**, is a financial consulting company that develops personalized financial plans and manages sensitive client data. Because of the nature of their services, Artemis required that their **web-based financial application** be secure and compliant with best practices in software security. Their goal for this project was to strengthen their codebase, implement encryption for data in transit, and ensure that their software development practices aligned with industry security standards.

---

### 2. What did you do well when you found your client’s software security vulnerabilities?

In this project, I did well in applying secure coding practices to reduce vulnerabilities and strengthen the application’s defenses. I successfully implemented **HTTPS encryption using a self-signed certificate**, refactored the **Spring Boot** configuration to enforce secure communication, and reviewed the code to remove insecure dependencies.
It’s important to code securely because vulnerabilities can lead to data exposure, financial loss, and reputational damage. Strong software security increases user trust, prevents unauthorized access, and ensures the long-term stability of the organization’s operations.

---

### 3. Which part of the vulnerability assessment was challenging or helpful to you?

The most challenging aspect was **analyzing dependency vulnerabilities** reported by the OWASP Dependency-Check tool and determining which ones posed actual risk. This helped me improve at **evaluating third-party libraries**, understanding how they impact application security, and balancing the need to maintain functionality while applying updates or replacements.

---

### 4. How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

I increased layers of security by enabling **SSL/TLS encryption**, removing unnecessary dependencies, enforcing **input validation**, and following **secure exception handling** practices. I also configured the application to use **strong cipher suites** for data transmission.
In the future, I would continue using **OWASP tools** such as ZAP and Dependency-Check, along with **static code analysis tools** like SonarQube, to identify vulnerabilities early. I would then apply risk-based prioritization to determine the most effective mitigation techniques.

---

### 5. How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I verified that the application remained functional by running it locally and confirming that all endpoints operated correctly under HTTPS. I also re-ran the **vulnerability scan** after refactoring to confirm that previously detected issues were mitigated and that no new vulnerabilities were introduced. Regression testing and repeated scans were key to validating both functionality and security.

---

### 6. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

The main tools and practices I used included:

* **OWASP Dependency-Check** for vulnerability scanning
* **Java Spring Boot security configurations**
* **SSL/TLS certificate generation** for encrypted communication
* **Secure coding principles** such as least privilege, input sanitization, and proper exception handling

These techniques will be useful for future projects involving web applications, API security, and penetration testing.

---

### 7. What might you show future employers from this assignment?

I would show future employers my **Artemis Financial Secure Software Report** and the **refactored code** that demonstrates my ability to apply real-world security principles. These artifacts highlight my skills in **secure software design**, **encryption implementation**, and **vulnerability mitigation**, showing that I can protect sensitive data and maintain secure coding standards in professional software projects.
