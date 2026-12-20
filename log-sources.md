# Which log source would catch that

| Behaviour | Where it shows up first |
| --- | --- |
| Password spraying | authentication logs at the identity provider: many accounts, a few attempts each |
| Login from a new country | VPN or identity provider auth log with geo data |
| Malware calling home | DNS query logs and proxy logs, where the domain shows up rather than the payload |
| Data leaving | proxy or firewall egress logs, cloud storage access logs |
| New local admin account | Windows security event log on the endpoint, plus the directory audit log |
| Cloud key used from a strange place | cloud audit logs: who called which API, from where |
| Ransomware on a share | file server audit logs for mass rename or delete, plus EDR on the endpoint |
| Insider reading files they never touch | file share access logs, and DLP if it exists |
| USB device plugged in | endpoint device install events |
| Firewall rule changed | firewall config change logs, which are easy to forget to collect |

## The point of the table

Every row is a different source, which is the whole argument for a SIEM. No single log has the full story, and the story is usually two sources joined on a user, a host or a time.

And if the log is not collected, the behaviour is invisible no matter how good the rule is.
