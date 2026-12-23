# BrainCompass — Platform & Technology

## Talent insights in your working environment

BrainCompass provides a cloud-based Talent Potential Platform for assessments, context-specific Compasses and talent development. The software is available as SaaS: participants and authorized professionals use the platform through their browser, without having to manage their own BrainCompass installation.

Our technology makes insights into people actionable in recruitment, onboarding, development and collaboration. You can start with one application and, where appropriate and permitted, build on earlier insights.

## High-level architecture

```mermaid
flowchart TD
    A["Participants, HR, managers and Navigators"] --> B["BrainCompass web platform"]
    B --> C["Assessment and context"]
    C --> D["BrainCompass measurement and interpretation framework"]
    D --> E["Compasses and reports"]
    E --> F["Authorized users"]
    I["Integrations: Workforce, ATS, Embedded and Ask"] <--> B
    B --- G["Cloud infrastructure and data management"]
```

This is a functional overview, not a network topology or description of all data flows. Assessment, reporting, integration and access depend on the chosen application.

The platform has a web interface, application layer, APIs and data storage. The application is managed using containers. Production and acceptance environments are separate, allowing changes to be prepared in a controlled manner.

## Hosting and data management

The BrainCompass platform is hosted by DigitalOcean, with a managed production database in Amsterdam, the Netherlands.

BrainCompass manages the application and service configuration. Cloud and other service providers support specific components. For customer implementations, we agree relevant data exchange, access rights, supplier conditions and any additional hosting or location requirements.

## Information security and continuity

The information security management system of BrainCompass B.V. is certified to ISO/IEC 27001:2022 by ProCertify (certificate 27001 06122026.1).

Our approach includes secure connections, authentication and role-based access, controlled change management, monitoring, and backup and recovery provisions. These areas are managed within the information security management system.

We discuss appropriate arrangements with customers for specific availability, recovery, hosting or data protection requirements. Certification applies to the management system within the certified scope and is not a separate product certification or availability guarantee.

## AI: from insight to practical application

BrainCompass distinguishes three functions in its product architecture:

1. **Measurement:** assessment instruments explore relevant human drivers.
2. **Interpretation:** BrainCompass's own framework connects this information with relevant role and organizational context, supplemented by other information where applicable.
3. **Communication and access:** reports and, where used, generative AI help make insights understandable and actionable for the intended user.

The guiding principle is that AI supports human judgment, does not independently establish new assessment scores or selection criteria, and does not make autonomous employment decisions. Users evaluate outputs and determine the next step.

Information requirements and conditions for AI processing are assessed for each application. BrainCompass applies data minimization and purpose limitation as guiding principles.

## Integrations

BrainCompass connects with existing workflows through four types of integration:

- **Workforce:** connect employee data with BrainCompass, for example through Nmbrs.
- **ATS:** use assessments within recruitment workflows, for example through Tellent Recruitee.
- **Embedded:** incorporate assessment functionality into your own digital product through the API.
- **BrainCompass Ask:** ask questions about permitted BrainCompass insights from your own AI assistant through MCP, within existing personal access rights.

Connections, data exchange and access are agreed per implementation. BrainCompass does not replace HR or recruitment systems; it makes talent insights usable within those environments.

## Procurement and technical assessment

Would you like to assess BrainCompass as a supplier or explore how the platform fits your IT landscape? We are happy to discuss relevant technical, privacy and security questions. Additional architecture information, the formal Statement of Applicability and contractual arrangements are available on request where appropriate.

Contact: support@braincompass.com · https://www.braincompass.com
