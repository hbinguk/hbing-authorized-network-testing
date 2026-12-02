<div align="center">

<img src="https://hbing.uk/api/public/site-image/mu8znl0k-0ov2mzo2.png" alt="HBING.uk logo" width="220">

# HBING.uk Network Testing

**Controlled network validation for authorized environments.**

Research notes and service information for engineers planning approved routing and source-address validation tests.

[Dedicated servers](https://hbing.uk/dedicated-servers) · [Contact sales](mailto:sales@hbing.uk)

</div>

---

## What this project covers

| Area | Focus |
| --- | --- |
| **Source validation** | Controlled checks of how a test network handles source addresses |
| **Routing research** | BGP and packet-handling behavior in isolated or approved environments |
| **Test practice** | Scoping, measurement, monitoring, and responsible reporting |

## Dedicated environments for testing

Need a dedicated server for a controlled validation exercise? Contact [HBING.uk Sales](mailto:sales@hbing.uk) to discuss your requirements, available configurations, and whether an environment could fit your test plan. Questions about source-address validation and controlled spoofing research are welcome.

Any test involving source-address behavior must stay within its explicitly authorized scope. Before testing, confirm the permitted source and destination ranges, traffic limits, test window, and relevant network policies with the operators responsible for the environment. Do not assume that a given server or network permits a particular source address or traffic pattern.

## Safe testing checklist

Before a test, make sure that you:

- Own the systems and networks involved, or have written authorization for them.
- Record approved source addresses, destinations, traffic limits, and the test window.
- Isolate the test, coordinate with network operators, and monitor traffic.
- Stop immediately if activity leaves the approved scope.

Do not use this project for denial-of-service, reflection or amplification, evasion, or unsolicited traffic to third-party networks. Do not disable safeguards on shared or public infrastructure.

## Capacity and network policies

Performance, BGP features, source-address handling, and filtering vary by server and network. Check current specifications on the [dedicated servers page](https://hbing.uk/dedicated-servers). Confirm capabilities and testing permissions for the specific environment before use. This README makes no claim of default public source spoofing or blanket upstream authorization.

## About

Project notes associated with **HBING.uk**. All testing must remain within the written authorization for the specific environment and scope.
