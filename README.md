from pathlib import Path

readme = V² Digital Agency

**Your Digital Problems. Solved.**  
A responsive digital services platform that brings service discovery, package selection, customer inquiries, and payment-related interactions into one website.

## About the Project

V² Digital Agency is an academic Front End Web Development project developed as part of the MCA programme at **KIET Deemed to be University**. The platform gives visitors one place to explore digital services, compare monthly plans, ask questions through the V² Assist chatbot, and contact the agency.

The project uses a frontend built with HTML, CSS, and JavaScript, supported by a Node.js and Express server.

## Features

- **Responsive website:** Home, Services, Packages, About, and Contact sections.
- **Service catalogue:** Six digital service categories with descriptions and starting prices.
- **Pricing plans:** Starter, Growth, and Complete monthly packages.
- **V² Assist chatbot:** A rule-based assistant that responds to common keywords and can suggest services or plans.
- **Contact form:** Sends name, email, selected service, and message to the backend `/contact` endpoint.
- **Client login interface:** A login modal and a separate dashboard interface.
- **Dashboard preview:** Overview, Browse Services, My Orders, Tasks, and Messages sections.
- **Razorpay-related backend:** Express endpoints for order creation and payment signature verification.

## Services

| Service | Starting price |
|---|---:|
| Instagram Reels Management | ₹2,999 |
| WhatsApp Management | ₹1,999 |
| Website Development | ₹4,999 |
| YouTube Shorts | ₹3,999 |
| Job Search & Matching | From ₹2,999 |
| Digital Solutions | ₹5,999 |

## Monthly Packages

| Package | Price |
|---|---:|
| Starter | ₹4,999/month |
| Growth | ₹12,999/month |
| Complete | ₹24,999/month |

## Technology Stack

### Frontend
- HTML5
- CSS3
- JavaScript (ES6+)

### Backend
- Node.js
- Express.js

### Payment
- Razorpay Node.js SDK

### Development and Design Tools
- Visual Studio Code
- Git and GitHub
- Postman
- Figma

## Project Structure

The project report describes the repository structure as follows:

```text
VSquare-main/
│
├── package.json
├── server.js
│
└── Public/
    ├── index.html
    ├── style.css
    ├── script.js
    ├── dashboard.html
    ├── dashboard.css
    │
    └── assets/
        ├── V² logo
        └── team profile images
```

> Keep the folder and file names consistent with your actual project. In this project, the public folder is named `Public` with a capital P.

## Getting Started

### 1. Install Node.js

Install Node.js on your computer if it is not already installed.

Check that Node.js and npm are available:

```bash
node -v
npm -v
```

### 2. Open the project in VS Code

Open the project folder in Visual Studio Code.

### 3. Install dependencies

Open the VS Code terminal in the project root folder and run:

```bash
npm install
```

### 4. Configure environment variables

The backend expects Razorpay credentials to be provided through environment variables.

Create a `.env` file in the project root:

```env
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
PORT=3000
```

Replace the example values with your own Razorpay test credentials. Do not share your secret key or upload the `.env` file to GitHub.

### 5. Start the application

Run:

```bash
npm start
```

The Express server listens on the port configured by `PORT`, or port `3000` if no port is configured.

### 6. Open the website

Visit this address in your browser:

```text
http://localhost:3000
```

## Backend Routes

| Method | Route | Purpose |
|---|---|---|
| POST | `/contact` | Validates and receives contact form submissions. |
| POST | `/create-order` | Creates a Razorpay order for a selected plan. |
| POST | `/verify-payment` | Verifies the Razorpay payment signature using HMAC-SHA256. |

## How V² Assist Works

V² Assist is implemented in client-side JavaScript. It checks the user's message for keywords such as:

- Lead, customer, and sales
- Reels and Instagram
- WhatsApp
- Website
- Price, pricing, and plan
- Service, contact, help, and talk

Based on the matching keyword, it returns a predefined response and may show a suggested offer card.

**Note:** The current chatbot is rule-based. It is not connected to an external AI model or LLM API.

## Current Implementation Status

The following points describe the implementation documented in the project report:

- The public website, service catalogue, pricing cards, chatbot interface, and contact form are present.
- The contact form sends data to `POST /contact`. The server validates required fields and logs valid submissions.
- The client login interface currently displays a backend-readiness message. It does not authenticate users or create a session.
- The dashboard contains demonstration data. A persistent database and authentication service are not included in the supplied implementation.
- Razorpay order-creation and payment-verification endpoints exist on the server. However, the current frontend checkout flow does not call these endpoints to complete server-side verification.
- Pending order information is held in an in-memory JavaScript `Map`, so it is lost when the server restarts.
- Automated tests are not configured in the supplied project.

These limitations should be addressed before using the website for real customers or real payments.

## Future Improvements

- Integrate a database such as PostgreSQL or MongoDB.
- Implement secure registration, login, password hashing, sessions, and authorization.
- Connect the frontend checkout flow to server-side Razorpay order creation and payment verification.
- Store customer, order, and payment records persistently.
- Add an admin panel and customer relationship management features.
- Add service bundles and dynamic package pricing.
- Improve V² Assist with an evaluated AI or recommendation service.
- Add automated, accessibility, responsive, and performance testing.
- Configure production hosting, HTTPS, and deployment monitoring.

## Project Team

| Name | Roll Number |
|---|---|
| Vinay Kumar Sain | 2610151611610315 |
| Sonali Vishwakarma | 2610151611610293 |
| Vidit Jain | 2610151611610312 |

**Course:** Front End Web Development (26CA205PCB)  
**Programme:** Master of Computer Applications (MCA)  
**Academic Session:** 2026–27  
**Institution:** KIET Deemed to be University, Delhi-NCR, Ghaziabad  
**Project Supervisor:** Dr. Shashank Bhardwaj, Associate Professor

## Acknowledgement

We sincerely thank our project supervisor, faculty members, and the Department of Computer Applications at KIET Deemed to be University for their guidance and support throughout the development of this project.

---

**V² Digital Agency | 0 Digital Stress**
'''

path = Path("/mnt/data/README.md")
path.write_text(readme, encoding="utf-8")
print(f"Created: {path} ({path.stat().st_size} bytes)")

