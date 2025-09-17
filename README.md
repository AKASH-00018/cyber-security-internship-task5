# **5: Vulnerability Scanning with OpenVAS**

This repository contains the deliverables for Task 5 of the BH Cyber Security Internship. The project's main focus was performing a comprehensive vulnerability scan using the **Greenbone Vulnerability Management (GVM)** framework, also known as **OpenVAS**. This exercise demonstrates practical skills in identifying, analyzing, and reporting on system vulnerabilities.

***

### **Objective**

The primary objective was to run a full-system vulnerability scan on a target system to discover vulnerabilities and then generate a professional report of the findings. This task required proficiency in using enterprise-grade tools to assess a system's security posture.

***

### **Tools Used**

* **OpenVAS / Greenbone Vulnerability Management (GVM):** The core open-source vulnerability scanner used to execute the system scan.
* **Kali Linux:** The operating system environment that hosts the GVM framework and other essential tools.
* **`gvm-cli`:** The command-line interface tool used to interact with the GVM daemon and automate tasks like report generation.
* **LaTeX (TeX Live):** The typesetting system used by GVM to format and produce the final PDF report.

***

### **Scan Methodology**

A full and very deep ultimate scan was conducted on the local machine (`127.0.0.1`). The scan identified and logged numerous vulnerabilities and informational findings. The results were then used to create a formal report and a risk assessment summary.

#### **Key Steps and Commands**

1.  **GVM Setup:**
    ```bash
    sudo gvm-setup
    ```
2.  **Start GVM Services:**
    ```bash
    sudo gvm-start
    ```
3.  **Run the Scan:**
    * Initiated a new scan task via the web interface at `https://127.0.0.1:9392`.
    * Targeted the local machine (`127.0.0.1`) with the "Full and very deep ultimate" scan configuration.

4.  **Generate the Report:**
    * The report was generated via the GVM web interface.
    * Alternatively, the report was generated from the command line using the following command after a successful group membership update and LaTeX installation:
    ```bash
    gvm-cli --protocol GMP --gmp-username admin --gmp-password <password> socket --xml "<get_reports report_id='<report_id>' format_id='c402cc3e-b531-11e1-9163-406186ea4fc5'/>" > scan_report.pdf
    ```

***

### **Findings and Risk Assessment Summary**

The scan report identified several vulnerabilities, including a high-severity finding that requires immediate attention.

* **Vulnerability Summary:**
    * **High Severity:** One vulnerability was identified, posing a critical risk.
    * **Medium/Low Severity:** Multiple vulnerabilities were found that could potentially be exploited.
    * **Informational:** Numerous informational findings provide details on the system's configuration.

* **Risk Assessment:**
    * The single high-severity vulnerability represents the most significant threat to the system's integrity and data.
    * It is critical to address this issue immediately to prevent unauthorized access or system compromise.
    * The medium- and low-severity vulnerabilities should also be addressed as part of a comprehensive security hardening process.

***

### **Deliverables**

* **PDF Scan Report:** `scan_report.pdf` - A detailed, formatted report listing all discovered vulnerabilities, their severity, and relevant CVEs.
* **Risk Assessment Summary:** `RISK_ASSESSMENT.md` - This document (or section within the README) provides a high-level analysis of the scan results and actionable recommendations.

---

# Screenshots : 

---


<img width="1919" height="1079" alt="Screenshot 2025-09-17 105600" src="https://github.com/user-attachments/assets/953f9f4c-6d08-4477-b25b-c06ce10e7476" />


---

<img width="1919" height="1079" alt="Screenshot 2025-09-17 112445" src="https://github.com/user-attachments/assets/bbfa4120-15fa-48cb-b85e-0a9ef92e5509" />

---

<img width="1919" height="1079" alt="Screenshot 2025-09-17 160806" src="https://github.com/user-attachments/assets/b1828756-d102-4d12-9a85-287a53254eb4" />

---

<img width="1919" height="1079" alt="Screenshot 2025-09-17 163132" src="https://github.com/user-attachments/assets/0cae0182-d5f7-4a40-a414-aa8f06474eca" />


