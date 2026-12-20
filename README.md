# FoodLoop – Smart Food Redistribution Platform

FoodLoop is a full-stack food redistribution platform that connects restaurants and event organisers with NGOs so surplus food can be collected and distributed to people who need it.

The goal is to reduce avoidable food waste through coordinated donations, transparent request management, and pickup/delivery tracking.

> **Project level:** Intermediate  
> **Project status:** In development

## Key Features

- **Role-based accounts:** Separate workflows for food donors, NGOs, and administrators.
- **Food listings:** Donors can publish surplus food with quantity, category, preparation time, safe collection deadline, storage details, and pickup location.
- **NGO requests:** NGOs can browse available listings, filter them, and request donations.
- **Request management:** Donors can review, approve, or reject requests.
- **Pickup and delivery tracking:** Follow each approved donation from pickup scheduling through delivery confirmation.
- **Dashboards and analytics:** View listings, requests, completed deliveries, and estimated redistribution impact.
- **Demand and wastage insights (planned):** Use historical listing and donation data to estimate demand and potential surplus.
- **Location-based discovery (planned):** Help NGOs find suitable donations nearby.

## User Roles

| Role | Responsibilities |
|---|---|
| Food Donor | Create and manage food listings, review NGO requests, and monitor donations. |
| NGO | Browse available food, request donations, and confirm collection and delivery. |
| Admin | Verify accounts, manage users, monitor platform activity, and handle reports. |

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Backend | Java, Spring Boot |
| Security | Spring Security, JWT |
| Database | MySQL |
| Persistence | Spring Data JPA, Hibernate |
| API testing | Postman |
| Charts | Recharts |
| Maps | Leaflet, OpenStreetMap |
| Version control | Git, GitHub |

*Some technologies and advanced features may be introduced as development progresses.*

## Core Workflow

1. A donor registers and creates a surplus food listing.
2. An NGO browses available listings and submits a request.
3. The donor approves or rejects the request.
4. For an approved request, pickup details are coordinated.
5. The pickup and delivery statuses are updated.
6. The donation is marked completed after delivery confirmation.

## Planned Modules

1. Authentication and role-based authorization
2. Food donation listing management
3. NGO donation request management
4. Pickup and delivery tracking
5. Admin dashboard and verification
6. Analytics and demand/wastage insights

## Initial Database Design

The initial data model is expected to include:

- `users` – account details and role
- `ngo_profiles` – NGO organisation and verification details
- `food_listings` – donor, food details, quantity, deadlines, and listing status
- `donation_requests` – NGO requests and donor decisions
- `deliveries` – pickup and delivery details and status
- `predictions` – demand and potential-wastage estimates

The schema may evolve as the application is implemented.

## Getting Started

### Prerequisites

- Java (compatible version to be finalised with the Spring Boot project)
- Node.js and npm
- MySQL
- Git
- Maven (or the Maven Wrapper included with the backend)

### Clone the repository

```bash
git clone https://github.com/raghvendra-io/foodloop.git
cd foodloop
```

### Run the backend

1. Create a MySQL database:

```sql
CREATE DATABASE foodloop;
```

2. Configure the database URL, username, and password in the backend application's local configuration.
3. Start the Spring Boot application using the Maven Wrapper:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

### Run the frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite in your terminal.

> The `backend` and `frontend` paths above are the intended project layout. Update these commands if your folders or configuration differ. Do not commit database passwords, JWT secrets, or other credentials.

## Suggested Repository Structure

```text
foodloop/
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       ├── hooks/
│       └── assets/
├── backend/
│   └── src/
│       └── main/
│           ├── java/
│           └── resources/
├── docs/
└── README.md
```

## Food Safety and Responsible Use

FoodLoop is intended to support responsible redistribution, not to certify food as safe. Donors should provide accurate preparation and storage information, allergen details, and a suitable collection deadline. NGOs should follow applicable local food-safety requirements and their own acceptance procedures. Listings should be rejected when safety information is missing or the food is unsuitable for distribution.

## Roadmap

- [ ] Set up React frontend and Spring Boot backend
- [ ] Design MySQL schema and JPA entities
- [ ] Implement registration, login, and role-based access
- [ ] Build donor food-listing workflows
- [ ] Build NGO browsing and request workflows
- [ ] Implement request approval and rejection
- [ ] Add pickup and delivery status tracking
- [ ] Create admin and analytics dashboards
- [ ] Add location-based discovery
- [ ] Explore demand and potential-wastage prediction
- [ ] Test and deploy the application

## Contributing

Contributions and suggestions are welcome. For significant changes, open an issue first to discuss what you would like to change. Keep pull requests focused and include relevant testing details.

## License

A license has not been selected yet. Add a `LICENSE` file before presenting this project as open source.
