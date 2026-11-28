
# Platform and Cloud Comparison for WOC

**Owner:** Kallie Northrop — Solution Designer  
**Project:** Wasatch Outfitters Collective (WOC)

## 1. Purpose

The purpose of this comparison is to evaluate technology options for WOC's proposed marketing information system. The goal is to identify an approach that allows marketing managers to view campaign performance, compare advertising channels, and monitor customer acquisition costs (CAC).

The proposed solution includes a mobile application for users and cloud infrastructure to support the storage and processing of marketing information.

## 2. Technology Options

### Option 1: Thunkable

Thunkable is a no-code platform used to build mobile applications. It was used to create the WOC campaign performance prototype.

**Advantages:**
- Allows applications to be built without extensive programming.
- Provides a user-friendly mobile interface.
- Can connect to external data sources and web APIs.
- Makes it easier to demonstrate how marketing managers would interact with the proposed system.

**Limitations:**
- The prototype currently uses simulated information.
- A production system would require a connection to reliable marketing and sales data.
- It is primarily the user-facing application, not a complete backend data management solution.

**Fit for WOC:** Thunkable is a good fit for the user-facing portion of the proposed system because it allows marketing managers to access campaign information through a simple mobile interface.

### Option 2: Google Cloud Virtual Machine

Google Cloud Compute Engine provides virtual machines that businesses can use to host applications and services. In Lab 5, I created a virtual machine and deployed an NGINX web server.

**Advantages:**
- Provides control over the server environment.
- Can host web applications and backend services.
- Allows businesses to select computing resources based on their needs.
- Can be expanded as system requirements increase.

**Limitations:**
- Requires server configuration and maintenance.
- Costs depend on computing resources, storage, and network usage.
- WOC would need to manage updates, access controls, and server security.

**Fit for WOC:** A virtual machine could provide infrastructure for WOC's backend services. However, it would require more technical management than a fully managed cloud service.

### Option 3: Managed Cloud Backend

A managed backend service, such as Firebase, provides cloud-based tools for storing information and running backend functions without requiring a business to manage its own virtual machine.

**Advantages:**
- Reduces the need to maintain physical or virtual servers.
- Can scale computing resources based on demand.
- Provides services that can support application data and backend operations.
- Can connect with applications through APIs.

**Limitations:**
- Costs can increase as usage grows.
- Requires proper configuration and access controls.
- Creates some dependence on the selected cloud provider.

**Fit for WOC:** A managed backend could be a practical option for WOC because it would reduce server maintenance while supporting the data needs of the proposed marketing system.

## 3. Comparison

| Evaluation Factor | Thunkable | Google Cloud VM | Managed Cloud Backend |
|---|---|---|---|
| Main purpose | Mobile application interface | Server infrastructure | Data storage and backend services |
| Cost | Depends on platform plan | Depends on VM resources and usage | Depends on service and usage |
| Business fit | Strong for a simple mobile interface | Useful when server control is needed | Strong for reducing maintenance |
| Scalability | Depends on platform capabilities and plan | Resources can be increased as needed | Managed services can scale with demand |
| Security | Requires secure app and data connections | Requires server maintenance and security controls | Requires proper access rules and configuration |

These technologies serve different purposes and could work together rather than being used as direct replacements for one another.

## 4. Recommended Approach

I recommend that WOC use Thunkable for its mobile application interface and consider a managed cloud backend for storing and processing marketing information.

This combination would allow marketing managers to view campaign performance through a simple application while reducing the amount of server maintenance required.

Google Cloud virtual machines remain a possible alternative if WOC eventually needs greater control over its backend environment.

## 5. Trade-Offs and Assumptions

The recommended approach prioritizes ease of use, flexibility, and reduced technical maintenance.

However, WOC would still need to consider:
- Ongoing platform and cloud service costs.
- Data security and employee access permissions.
- Integration with advertising, customer, and sales data.
- Future increases in users and marketing activity.
- Dependence on third-party technology providers.

This recommendation assumes WOC is beginning with a relatively small system and wants to expand as its marketing information needs grow.

## 6. Implementation Limitations

The Thunkable prototype and Google Cloud VM were completed as separate lab activities. The prototype currently displays simulated marketing information, and the Google Cloud VM hosts an NGINX welcome page.

The two systems have not been connected. The proposed backend integration is a future recommendation rather than a completed feature.

## 7. Sources

- Thunkable Documentation — Data Sources: https://docs.thunkable.com/getting-started/data-sources
- Thunkable Documentation — Web APIs: https://docs.thunkable.com/blocks/advanced-app-features/web-api
- Google Cloud — Compute Engine: https://cloud.google.com/products/compute
- Firebase — Cloud Functions: https://firebase.google.com/products/functions
