# High-Availability Web Infrastructure with HAProxy and Isolation Forest

**Author:** Nguyen Le The Anh  
**Publication type:** Independent technical report  
**Publication date:** 29 November 2026

[Read the five-page technical report (PDF)](HAProxy_Failover_Anomaly_Detection_Technical_Report.pdf)

This report documents an academic VM lab using HAProxy, Keepalived, Windows Server IIS, and Python. It explains virtual-IP failover, latency-based backend weights, and a prototype that links request-count anomaly detection to HAProxy runtime controls.

Three original screenshots from the author's academic report illustrate:

- VIP ownership on the backup load balancer while the primary VM is suspended.
- Configured backend weights of 70 and 30 in the HAProxy statistics interface.
- An anomaly alert alongside a client-side HTTP 403 response.

The report distinguishes those observations from performance measurements. It also records implementation limitations and the work needed for reproducible evaluation. The lab was not rerun for this edition.

This is a self-published project report, not a peer-reviewed paper or an institutional publication. It was edited with AI assistance from the author's existing report and screenshots. Original configuration notes, credentials, and private source documents are not included.

## References

- [HAProxy 2.8 Management Guide](https://docs.haproxy.org/2.8/management.html)
- [scikit-learn IsolationForest API](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)

Copyright 2026 Nguyen Le The Anh. All rights reserved.
