# Firewall Rule Misconfiguration Solution Walkthrough

## Situation:
User on a non-standard home wifi setup reported inability to connect via Cisco Secure client to internal server for VPN/gateway access. Client would successfully acknowledge connection with home wifi, but no connection would be made.

## Obstacle:
Admin user of the home Wi-Fi has setup strict rules within the internet provider's tools and open source technologies to prevent excessive data usage on metered connection. Regular issues pop up with inability to access sites that require redirects, session authentication, and required cookies.

## Action (step-by-step):
### 1. Gather required network information
Initially I gathered the IP address that was being assigned to the computer, and the IP address of the router assigning the lease to the client computer. I also confirmed that the user does not frequent the admin-users Wi-Fi, and only visits 1-3 times a month.
### 2. Check information to verify against known patterns.
I first started by matching the problem by checking to see if there was some manner of redirect involved in the Cisco Secure Client connection establishment. I pulled up procmon on the computer to check for errors or alerts regarding Cisco Secure Client in the recent time. Working with the admin user, I confirmed from the error log that a connection with a timestamp was attempted, but due to something unknown at the time, the final ack packets in the handshake were missing or dropped, confirming fireware issue.
### 3. Matching solution against restrictive setup
Since the admin user was in a metered connection, changing of the rules to an unrestricted manner would require an entire reconfigure by themself. My suggestion I provided for the admin user was to create a guest subnet for this client device, that only accepts the device's MAC address with a less restrictive internet access, and for the internal servers that required the restrictions to not be change.


## Results:
### 1. Implementation
Guest Wi-Fi was created for the device and connection was fully established.
### 2. Documentation
For the admin user, I provided a brief summary of the solution and they wrote a config file to set up any further guest devices to connect via the guest subnet.


## Reflection:
This particular situation was a strong example of a problem I will frequent across in remote/hybrid work environments if a user moves or frequents places with other individuals with diverse network setups. The solution will help in particular the admin user prevent issues like this from occurring in the future, and also be a note in my logs of a solution I can work through should I come across it in the future.

## Application to Cybersecurity:
Remote work can become a complex endpoint detection and response vector. But at the same time, a too restrictive connection environment can prevent functionality for end-users and or myself. A related work I've come across is my own lab environment that when establishing connections, especially with ports or tools I disable by default, I would need to set up a proxy to route these devices through, so that my own devices can remain in the restrictive environment. I can also see how an alert might pop up on a EDR platform that would flag as a connection lost or even unsafe connection to an unknown IP.

## Future Steps:
Correlate this pattern when referencing any future remote/hybrid work connectivity issues when key details such as prior connectivity issues that vary by config changes come up.
