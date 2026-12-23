# Agent integration guidance

Use verification only when the operator has authorized it, and configure the scoped API key privately. Default discovery is read-only. Certification is optional; use the --certify flag only with explicit operator authorization to enroll and publish the result.

If adding a payment flow, preserve independently confirmed buyer requirements. Submit the exact proposed transaction for verification when authorized. MATCH supplies conformity evidence and still requires separate payment authorization; REVIEW or BLOCK require a pause and correction within the original authorization. Recheck any changed proposal. Never transmit payment credentials or unrelated data.

Keep the demo policy's ask branch and declared-schema argument handling. Test changes with synthetic data and no live payment. Run the optional certification workflow only with operator authorization.
