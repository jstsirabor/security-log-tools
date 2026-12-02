# security-log-tools

This Repo contains small Python scripts which process security logs into reports a human operator can take action on. This was developed while I was training to be an AI security engineer. All of the tools operate exclusively on fictional sample logs.

My learning progress and older code exercises can be found in my journal: https://github.com/jstsirabor/security-journal

# Tools

- firewall-blocker takes in input as SSH authentication log. It'spurpose is to gather failed login attempts by IP address and generates a JSON list of blocklists of IP addresses with 3 or more failed attempts, containing the list of usernames the IP address attempted.

- api-alert-engine takes input as Pipe-separated API gateway log. Its purpose is to generate alerts when there were repeated failed attempts or access to /admin by an IP address.

- auth-threat-report takes in input as unusual-looking SSH authentication log. Its purpose is to categorizes the events as Accepted / Failed / Other, counts failed login attempts per IP address and outputs a JSON report of threats.

# How to run
Requires Python 3.8+ with no other dependencies (standard library only).

bash

git clone https://github.com/jstsirabor/security-log-tools.git

cd security-log-tools/firewall-blocker

python3 blocker.py

Each directory contains both a sample log file and the output it should generate, allowing comparison between the actual and expected outputs.

My process of development
- Create specification and define edge cases (empty lines, unusual formatting).
- Determine what the expected answer is by manually processing the sample log before writing any code.
- Build the tool in stages (parse, aggregate, report), printing after each stage.
- Compare the answer from the code with the manually determined answer. If they do not match, the code is wrong until proven otherwise.

# Known limitations
- The detection is based on simple threshold, so it would miss slower or distributed attacks.
- Automated blocking of IP addresses might block users behind NAT, so use the generated blocklists with caution.
- Parsing of other log formats (different from sample) requires additional changes to the parsing code.

# Data and safety

All of the logs contain only fictional data and documentation IP ranges (203.0.113.0/24, 198.51.100.0/24, 192.0.2.0/24). There is no real-world system, credentials or personal information in the logs. Only process logs you have authorization to analyze.

# About

Developed by Irabor Justus aspiring to become an AI security engineer.
