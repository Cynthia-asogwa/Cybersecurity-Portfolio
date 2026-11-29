# Policy as Code – OPA and Rego

**Project Category:** Governance, Risk and Compliance (GRC)  
**Project Focus:** Security Control Automation, Policy Engineering and Compliance Testing

## 1. Project Overview

I worked on translating assigned security control requirements into machine-testable policy decisions using Open Policy Agent (OPA) and Rego.

The project focused on demonstrating how security and compliance requirements can be expressed as automated rules, tested against structured input data and used to identify policy violations.

## 2. Activities Performed

### Security Requirement Analysis

I reviewed assigned security control outcomes and identified how they could be translated into testable policy requirements.

I considered the relationship between control objectives, expected evidence, policy conditions and compliance decisions.

### Structured Data and Policy Design

I worked with structured JSON input and schemas covering areas such as:

- Identity and access management.
- Endpoint security.
- Data storage.
- Security logging.
- Resource management.
- Exceptions and exception expiry.

### Policy Implementation

I implemented policy rules using Rego and evaluated policy decisions with OPA.

My work focused on producing consistent, traceable decisions and identifying violations where supplied inputs did not satisfy the defined requirements.

### Automated Policy Testing

I developed test cases covering:

- Positive scenarios where policy requirements were satisfied.
- Negative scenarios where requirements were violated.
- Malformed or incomplete input.
- Exceptions and expired exceptions.

I applied fail-closed logic for incomplete or expired exceptions to avoid treating insufficient information as an acceptable security condition.

### Traceability and Documentation

I worked on maintaining traceability between:

- Control mappings.
- Policy requirements.
- Rego rules.
- Test fixtures.
- Decision logs.
- Generated compliance outputs.

## 3. Key Outcomes

The project gave me practical experience translating governance and security requirements into automated policy checks.

I developed an understanding of how policy automation can support:

- Consistent security control enforcement.
- Repeatable compliance checks.
- Early identification of policy violations.
- Evidence-based decision-making.
- Improved traceability between requirements and technical controls.

## 4. Tools and Technologies

- Open Policy Agent (OPA).
- Rego.
- Python.
- JSON.
- pytest.
- Visual Studio Code.

## 5. Professional Reflection

This project helped me understand the connection between GRC requirements and technical enforcement.

I learned that policies become more useful when their requirements can be translated into clear, testable conditions. I also recognised the importance of handling incomplete inputs and exceptions carefully so that automated decisions do not create false assurances.

**Project Scope:** This was a policy engineering assignment completed in a simulated learning environment. The documentation describes the work performed and does not claim production deployment or independently verified final acceptance results.
