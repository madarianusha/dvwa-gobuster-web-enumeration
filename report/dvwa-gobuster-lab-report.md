# Web Directory Enumeration Lab Report

## Objective
To identify hidden directories, files, and misconfigurations in a web application using Gobuster.

## Methodology
Gobuster was used with a common wordlist to brute-force directories and PHP files. HTTP responses were analyzed to determine accessible and restricted resources.

## Results Summary
- `.git/HEAD` exposed (critical misconfiguration)
- `/config` directory accessible
- `/php.ini` readable
- `/setup.php` exposed
- Authentication endpoints discovered

## Security Impact
Exposed configuration files and repositories can lead to source code disclosure, credential leakage, and full application compromise.

## Mitigation Recommendations
- Remove `.git` directories from web root
- Restrict access to configuration files
- Remove setup files after installation
- Implement WAF and rate limiting
- Monitor logs for enumeration activity

## Conclusion
This lab demonstrates how reconnaissance reveals critical weaknesses and highlights the importance of secure web server configuration.
