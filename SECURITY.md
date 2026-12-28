
# Security Policy

## 1. Purpose

The DevSpecs-AI organization is committed to developing
secure, maintainable and privacy-conscious software.

This policy defines the principles and procedures for
reporting and managing security vulnerabilities.

## 2. Supported Versions

DevSpec AI is currently under active development.

Security support applies to the current maintained development
version and any releases explicitly identified as supported.

Unsupported versions may not receive security updates.

## 3. Reporting a Vulnerability

Security vulnerabilities should be reported responsibly
and through private communication channels.

Where GitHub private vulnerability reporting is enabled,
use the repository's Security section to submit a report.

Otherwise, request a private reporting channel from the
repository maintainer without disclosing vulnerability details.

Do not publish sensitive vulnerability information
in public issues, discussions or pull requests.

A vulnerability report should include:

- Affected repository and version.
- Description of the vulnerability.
- Relevant reproduction information.
- Potential impact.
- Sanitized supporting evidence.

Never include credentials, API keys, personal information
or other sensitive data in a vulnerability report.

## 4. Vulnerability Management

Reported vulnerabilities will be assessed according to
their technical impact and exploitability.

The management process includes:

1. Initial assessment.
2. Investigation and reproduction where applicable.
3. Impact evaluation.
4. Remediation planning.
5. Implementation and verification.
6. Documentation and responsible disclosure where appropriate.

Resolution timelines will depend on severity,
available resources and technical complexity.

## 5. Secrets Management

The following information must never be committed
to source control:

- API keys.
- Access tokens.
- Passwords.
- Private keys.
- Credentials.
- Sensitive environment configuration.

Secrets must be managed through appropriate environment
variables or secure secret management mechanisms.

If a secret is exposed, it must be revoked or rotated
and the exposure investigated.

## 6. AI Security

AI-generated content and external user input must be
treated as untrusted data.

AI integrations must:

- Validate inputs and outputs.
- Apply appropriate resource limits and timeouts.
- Handle provider errors safely.
- Avoid exposing sensitive information.
- Protect provider credentials.
- Prevent unauthorized execution of generated instructions.
- Require human oversight for relevant decisions.

AI-generated code must be reviewed and verified before integration.

## 7. Data Protection and Privacy

Contributors must minimize the collection and processing
of personal and sensitive information.

Logs, diagnostics, test fixtures and documentation must
not expose confidential data.

The use of external AI providers must consider their
applicable data-processing and retention conditions.

The absence of application-level persistence does not
guarantee that external providers retain no data.

## 8. Dependency Security

Project dependencies should be reviewed for:

- Known vulnerabilities.
- Compatibility.
- Maintenance status.
- Licensing considerations.
- Unnecessary complexity.

Dependency changes must be justified and verified.

## 9. Deployment Security

Public deployments must be assessed before publication.

Relevant controls include:

- Secure transport.
- Protection against abuse.
- Resource and request limits.
- Secure configuration.
- Appropriate error handling.
- Protection of credentials.
- Monitoring of operational costs.

Public deployment must not proceed while critical
security risks remain unresolved.

## 10. Responsible Disclosure

Security findings should be disclosed responsibly
after assessment and remediation where appropriate.

The organization encourages good-faith vulnerability
reporting without unnecessary access to data or
disruption of services.
