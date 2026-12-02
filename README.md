# SafeStay — CrisisGuard AI for Hospitality Safety

SafeStay is a hospitality safety and emergency-response project. The repository contains product requirements, API documentation and a larger CrisisGuard AI implementation workspace under `crisisguard-ai/`.

The product direction is to help guests report emergencies quickly and help hotel staff coordinate response through a central command dashboard.

## Key goals

- Make emergency reporting simple for hotel guests
- Give staff a clear view of active incidents and their status
- Coordinate responders and administrators
- Support AI-assisted incident analysis and safety guidance
- Provide evacuation and notification workflows
- Design for accessibility and high-stress situations

## Repository contents

- `CrisisGuard_AI_PRD_v3 (1).docx` — product requirements document
- `crisisguard_apis.pdf` — API reference document
- `task (1).md` — project task/implementation notes
- `crisisguard-ai/` — application workspace with dashboard, backend services and Docker Compose configuration

For the implementation setup, architecture, service descriptions and local run instructions, see the [CrisisGuard AI README](crisisguard-ai/README.md).

## Technology direction

The implementation documentation describes a multi-service architecture using technologies including:

- Next.js for the administrator dashboard
- Express and TypeScript for API services
- FastAPI for selected AI and alert services
- Firebase for application data and authentication
- Google Gemini for AI-assisted workflows
- Socket.IO for real-time communication
- Docker Compose for local service orchestration

Refer to the nested implementation README and service-specific files for exact dependencies and configuration.

## Security and configuration

Create local environment files from the documented examples and supply your own credentials. Never commit API keys, Firebase service-account credentials, database passwords or production secrets. Restrict network origins and service permissions before deployment.

## Safety disclaimer

This is a software project and must not be treated as a certified emergency-response system. Real-world use requires independent reliability, security, accessibility and operational validation. Always contact official emergency services for emergencies.

## Contributing

Keep product requirements, API contracts and implementation documentation synchronized. Include setup steps and test evidence when changing service behavior.
