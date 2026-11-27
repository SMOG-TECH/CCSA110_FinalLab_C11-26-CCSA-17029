# CCSA110 Final Practical Laboratory

## Configure and Validate a Check Point Threat Prevention Policy

**Student:** Odunfa Sanya Samuel  
**Student ID:** C11-26-CCSA-17029  
**Course:** Check Point Certified Security Administrator (CCSA110)  
**Cohort:** ICDFA Cohort 11

## Executive Summary

This report documents the configuration and validation of a Check Point Threat Prevention pilot policy in SmartConsole. The work covered baseline identification, creation of a custom profile, pilot-rule deployment, policy installation, Detect and Prevent configuration, log review, and administrator handover.

The custom profile `CCSA110-TP-C11-26-CCSA-17029` was assigned to `Admin_PC` and installed successfully on `icdfa-r82-cluster`. A controlled Threat Prevention event could not be generated because the instructor-designated protection, benign validation procedure, or paired Detect/Prevent logs were unavailable. This limitation is recorded transparently and does not change the confirmed completion of the configuration and deployment objectives.

## Task 1: Record the Lab Baseline

### Gateway Information

The assigned gateway was `icdfa-r82-cluster`. The gateway object showed these enabled Threat Prevention technologies:

- IPS
- Anti-Bot & Advanced DNS
- Anti-Virus
- Threat Emulation
- Threat Extraction
- Zero Phishing

![Gateway Threat Prevention blades](assets/image1.png)

*Figure 1. Gateway object showing enabled Threat Prevention software blades.*

### Policy Package Identification

The policy package and relevant Threat Prevention and Access Control layers were identified through SmartConsole policy management.

![Policy packages](assets/image2.png)

*Figure 2. Policy packages and enabled policy blades.*

![Threat Prevention layers](assets/image3.png)

*Figure 3. Threat Prevention policy layers.*

![Access Control layers](assets/image4.png)

*Figure 4. Access Control policy layers.*

### Baseline Connectivity

The test client was `Admin_PC`. Baseline internal-service connectivity and management access were operational before the pilot policy was deployed.

## Task 2: Configure and Install the Pilot Policy

### Custom Threat Prevention Profile

The Optimized profile was cloned and renamed `CCSA110-TP-C11-26-CCSA-17029`.

![Cloned profile](assets/image5.png)

*Figure 5. Optimized profile cloned and renamed.*

### Configuration Challenges

A database-operation error and a user-lock condition were encountered while creating the rule. After the shared-environment lock condition was cleared, the pilot rule was created successfully.

![Database error](assets/image6.png)

*Figure 6. Error encountered while creating the rule.*

![User lock](assets/image7.png)

*Figure 7. SmartConsole user-lock indication.*

### Pilot Rule Configuration

| Setting | Value |
|---|---|
| Protected Scope | `Admin_PC` |
| Profile | `CCSA110-TP-C11-26-CCSA-17029` |
| Logging | Enabled |
| Installation Target | `icdfa-r82-cluster` |

![Pilot rule](assets/image8.png)

*Figure 8. Pilot rule using the cloned profile.*

### Policy Installation

Following publication, the Threat Prevention policy was installed successfully on the assigned gateway cluster.

![Policy installation](assets/image9.png)

*Figure 9. Successful Threat Prevention policy installation.*

## Task 3: Validate Detect and Prevent

### Detect Mode

The custom profile was modified so that the Threat Prevention protections operated in Detect mode. The policy was published and installed successfully, and Logs & Events was reviewed for the pilot host.

![Detect mode](assets/image10.png)

*Figure 10. Protection settings configured for Detect mode.*

![Detect installation](assets/image11.png)

*Figure 11. Successful policy installation for Detect mode.*

![Detect logs](assets/image12.png)

*Figure 12. Logs reviewed following Detect-mode deployment.*

### Prevent Mode

The same profile was returned to Prevent mode and reinstalled on the assigned gateway. Logs associated with `Admin_PC` were reviewed after installation.

![Prevent installation](assets/image13.png)

*Figure 13. Successful policy installation for Prevent mode.*

![Prevent logs](assets/image14.png)

*Figure 14. Logs reviewed following Prevent-mode deployment.*

### Detect and Prevent Comparison

| Mode | Expected Result | Observation |
|---|---|---|
| Detect | Generate an event while allowing matching traffic to continue. | Configuration installed and logs reviewed; no instructor-designated test event was available. |
| Prevent | Generate an event and block matching traffic. | Configuration installed and logs reviewed; no comparable test event was available. |

The laboratory instructions referenced an instructor-designated protection, benign validation procedure, or provided Detect/Prevent log pair. None was available in the lab environment, so a controlled event could not be generated for direct comparison.

### Post-Change Connectivity

| Test | Outcome |
|---|---|
| Internal Service Availability | Operational |
| Gateway Accessibility | Operational |
| Management Access | Operational |
| Policy Installation | Successful |

## Task 4: Administrator Handover Note

### Deployment Summary

A Threat Prevention pilot policy was deployed using the custom profile `CCSA110-TP-C11-26-CCSA-17029`. The pilot rule protected `Admin_PC`, logging was enabled, and the policy was installed successfully on `icdfa-r82-cluster`.

### Evidence of Successful Installation

- Successful publication of changes
- Successful Threat Prevention policy installation
- Installation confirmation in SmartConsole
- Custom profile attached to the pilot rule
- Successful deployment on `icdfa-r82-cluster`
- Detect and Prevent log-review activities completed

### Troubleshooting if Normal Traffic Is Interrupted

1. Review Logs & Events for Threat Prevention activity involving `Admin_PC`.
2. Examine IPS, Anti-Bot, Anti-Virus, Threat Emulation, and Threat Extraction events.
3. Confirm the pilot-rule scope and profile assignment.
4. Verify rule ordering and installation target.
5. Confirm the latest policy installed successfully.
6. Review recent policy changes against the incident time.

### Rollback Procedure

1. Open the custom pilot profile.
2. Restore the previous profile configuration or disable the pilot rule if immediate containment is necessary.
3. Publish the rollback changes.
4. Reinstall the Threat Prevention policy on `icdfa-r82-cluster`.
5. Repeat connectivity and management-access tests.
6. Verify normal service functionality and document the final state.

### Recommendation

Keep the pilot scope restricted to `Admin_PC` until a formal validation method is available. The next controlled test should use an instructor-approved benign sample, defined protection, and agreed log-capture window. Wider deployment should occur only after a repeatable Detect/Prevent comparison confirms visibility and enforcement without disrupting normal traffic.

## Conclusion

The Threat Prevention pilot profile was successfully created, assigned, published, and installed on the designated gateway cluster. Configuration evidence, installation evidence, Detect and Prevent deployment, and log review were completed. The only unavailable component was the instructor-designated validation procedure or comparable log pair. The policy-management and pilot-deployment objectives were successfully demonstrated.
