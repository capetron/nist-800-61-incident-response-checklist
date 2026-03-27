# NIST SP 800-61 Rev. 2: Incident Response Compliance Checklist

Use this checklist to build and maintain your incident response program. Each item maps to guidance in NIST SP 800-61 Rev. 2 and the IR control family in NIST SP 800-53 Rev. 5. Mark items as complete when documented, implemented, and tested.

**Source:** [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final)

---

## Phase 1: Preparation

### Policy and Planning
- [ ] Develop and publish a formal incident response policy (IR-1)
- [ ] Create an incident response plan covering all four lifecycle phases (IR-8)
- [ ] Define incident severity levels (Critical, High, Medium, Low) with classification criteria
- [ ] Establish escalation procedures with defined triggers for each severity level
- [ ] Document communication procedures (internal stakeholders, external parties, media)
- [ ] Define criteria for engaging law enforcement
- [ ] Define criteria for engaging external incident response support
- [ ] Establish relationships with ISACs relevant to your industry
- [ ] Establish relationships with local FBI and Secret Service field offices
- [ ] Document regulatory breach notification requirements and timelines

### Team Structure
- [ ] Define the CSIRT organizational model (centralized, distributed, coordinated, hybrid)
- [ ] Assign Incident Manager role
- [ ] Assign Incident Handler role(s)
- [ ] Assign Triage Analyst role(s)
- [ ] Assign Forensic Analyst role (internal or contracted)
- [ ] Assign Communications/Public Relations Lead
- [ ] Assign Legal Counsel liaison
- [ ] Document on-call rotation schedule and contact information
- [ ] Establish backup personnel for all critical roles
- [ ] Define authority levels for containment decisions (who can isolate systems, disable accounts)

### Tools and Infrastructure
- [ ] Deploy and configure intrusion detection/prevention systems (IDS/IPS)
- [ ] Implement centralized log management (SIEM)
- [ ] Configure endpoint detection and response (EDR) on all endpoints
- [ ] Prepare forensic workstations with validated imaging and analysis tools
- [ ] Maintain forensic tool validation documentation
- [ ] Establish write-blocking capabilities for evidence acquisition
- [ ] Configure network traffic capture capabilities
- [ ] Set up secure, out-of-band communication channels for the response team
- [ ] Prepare incident response "jump bags" (portable tools, documentation, contact lists)
- [ ] Maintain current network diagrams and asset inventory
- [ ] Ensure access to current baseline configurations for critical systems

### Training and Exercises
- [ ] Conduct incident response training for all CSIRT members (IR-2)
- [ ] Provide security awareness training to all employees on incident reporting
- [ ] Conduct tabletop exercises at least quarterly
- [ ] Conduct functional/full-scale exercises at least annually (IR-3)
- [ ] Test communication procedures during exercises
- [ ] Test evidence handling procedures during exercises
- [ ] Document exercise findings and update the IR plan accordingly
- [ ] Train on forensic evidence preservation and chain-of-custody procedures

## Phase 2: Detection and Analysis

### Detection Capabilities
- [ ] Configure alert thresholds on IDS/IPS, SIEM, and EDR
- [ ] Implement log correlation rules for common attack patterns
- [ ] Subscribe to threat intelligence feeds relevant to your industry
- [ ] Establish baseline network behavior for anomaly detection
- [ ] Configure email security gateway alerts (phishing, malware)
- [ ] Monitor dark web and open-source intelligence for organizational exposure
- [ ] Enable file integrity monitoring on critical systems
- [ ] Configure database activity monitoring for sensitive data stores

### Analysis Procedures
- [ ] Document triage procedures for incoming alerts and reports
- [ ] Define criteria for declaring an event as a confirmed incident
- [ ] Establish procedures for correlating events across multiple data sources
- [ ] Document procedures for determining incident scope and impact
- [ ] Create analysis playbooks for common incident types:
  - [ ] Malware infection
  - [ ] Ransomware
  - [ ] Unauthorized access/compromised credentials
  - [ ] Data exfiltration/breach
  - [ ] Denial of service
  - [ ] Insider threat
  - [ ] Web application attack
  - [ ] Supply chain compromise
  - [ ] Business email compromise

### Documentation
- [ ] Implement an incident tracking system with unique incident identifiers
- [ ] Define required fields for incident records
- [ ] Document procedures for maintaining incident timelines
- [ ] Establish templates for incident documentation
- [ ] Define incident status categories (New, Investigating, Contained, Eradicated, Recovered, Closed)

## Phase 3: Containment, Eradication, and Recovery

### Containment
- [ ] Define short-term containment strategies for each incident type
- [ ] Define long-term containment strategies for each incident type
- [ ] Document criteria for system isolation decisions
- [ ] Establish procedures for preserving evidence before containment actions
- [ ] Define network segmentation procedures for containment
- [ ] Document account disabling/credential reset procedures
- [ ] Establish procedures for blocking malicious IP addresses, domains, and URLs
- [ ] Define criteria for taking systems offline vs. monitoring in place

### Evidence Preservation
- [ ] Document order-of-volatility collection procedures
- [ ] Establish forensic imaging procedures with hash verification (SHA-256)
- [ ] Create chain-of-custody forms and procedures
- [ ] Define secure evidence storage requirements (physical and digital)
- [ ] Document write-blocker usage procedures
- [ ] Establish procedures for capturing volatile data (memory, network connections, running processes)
- [ ] Define evidence labeling and cataloging standards
- [ ] Document evidence retention periods by incident type and regulatory requirement

### Eradication
- [ ] Document procedures for identifying all attacker artifacts
- [ ] Establish malware analysis and removal procedures
- [ ] Define credential reset scope and procedures
- [ ] Document vulnerability remediation and patching procedures
- [ ] Establish procedures for verifying complete eradication

### Recovery
- [ ] Document system restoration procedures (rebuild vs. restore from backup)
- [ ] Define system integrity verification procedures before return to production
- [ ] Establish enhanced monitoring procedures for recovered systems
- [ ] Document graduated service restoration procedures
- [ ] Define criteria for confirming successful recovery
- [ ] Establish procedures for returning to normal monitoring levels

## Phase 4: Post-Incident Activity

### Lessons Learned
- [ ] Conduct lessons-learned meeting within two weeks of incident closure
- [ ] Document the complete incident timeline (attack timeline and response timeline)
- [ ] Identify what worked well in the response
- [ ] Identify what needs improvement
- [ ] Document specific, actionable recommendations
- [ ] Assign owners and deadlines for each recommendation
- [ ] Update the incident response plan based on findings
- [ ] Update detection rules and monitoring based on findings
- [ ] Share sanitized findings with relevant stakeholders

### Metrics and Reporting
- [ ] Track mean time to detect (MTTD) for each incident
- [ ] Track mean time to respond (MTTR) for each incident
- [ ] Track mean time to contain (MTTC) for each incident
- [ ] Track total incidents by type and severity (monthly/quarterly)
- [ ] Track percentage of incidents detected internally vs. externally reported
- [ ] Report incident trends and metrics to senior management quarterly
- [ ] Use metrics to identify areas for program improvement
- [ ] Benchmark metrics against industry standards

### Evidence Retention
- [ ] Archive incident evidence per retention policy
- [ ] Verify evidence integrity (hash validation)
- [ ] Update evidence inventory and chain-of-custody records
- [ ] Ensure legal hold requirements are met for relevant incidents
- [ ] Schedule evidence disposition per retention schedule

---

**Need help building your incident response program?** Contact Petronella Technology Group at 919-348-4912 or visit [https://petronellatech.com/compliance/nist-800-61-incident-response/](https://petronellatech.com/compliance/nist-800-61-incident-response/) for expert guidance.
