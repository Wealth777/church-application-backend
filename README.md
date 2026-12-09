# RCF University of Ilesa - Transformation Chapel Backend

The REST API and server-side application for **The Redeemed Christian Fellowship (RCF), University of Ilesa Chapter**, also known as **Transformation Chapel**.

This Node.js and Express backend powers the church website and its administrator interface. It manages published church content, administrator accounts, workforce applications and visitor enquiries. It also integrates MongoDB, Cloudinary, Nodemailer and Puppeteer.

## What the project solves

The backend provides the services required to move selected church communication and administrative activities online.

- Stores and serves fellowship news and announcements.
- Stores and serves church programmes and event information.
- Maintains a digital collection of hymns.
- Receives workforce applications and stores applicant information.
- Generates a downloadable PDF copy of each workforce application.
- Stores enquiries submitted through the public website.
- Supports administrator replies to enquiries by email.
- Provides administrator registration, login and profile operations.
- Stores uploaded images through Cloudinary.

## Main capabilities

### 1. Administrator accounts and authentication

The administrator model stores names, email, password hash, serial number and optional profile information such as gender, phone number, passport photograph, induction year and position.

Implemented operations include:

- Administrator registration.
- Administrator login.
- Password hashing with Bcrypt.
- JWT creation during login.
- JWT verification middleware.
- Retrieval of the authenticated administrator profile.
- Administrator profile update.
- Generation of administrator serial numbers.

The JWT verification middleware reads the bearer token from the Authorization header and attaches the decoded administrator ID to the request.

**Important:** JWT verification is currently applied to selected routes only. Several administrator operations are not protected consistently. See the Security notes section before deploying this API.

### 2. News management

Administrators create, update and delete news posts. Public website visitors retrieve published news.

News records include:

- Headline.
- Main body.
- Optional additional paragraphs.
- Image URL.
- Publication date.
- Author.

Uploaded news images are stored through Cloudinary.

### 3. Programme management

Administrators publish and maintain church programmes. Each programme supports:

- Title.
- Theme.
- Main description.
- Optional additional paragraphs.
- Programme image.
- Start date and end date.
- Time.
- Location.

The public website retrieves programme records to display upcoming gatherings and special events.

### 4. Digital hymn collection

Administrators create, edit and delete hymns. Each hymn contains:

- Title.
- Hymn number.
- Stanzas.
- Optional chorus text.

The public frontend retrieves the hymn collection and provides hymn search.

### 5. Workforce applications and PDF generation

The public workforce application form collects personal, contact, academic and ministry-related information, including:

- Full name and gender.
- Phone number and date of birth.
- Campus and home addresses.
- Programme and academic level.
- Salvation information and testimony.
- Water baptism and Holy Spirit baptism information.
- Preferred workforce unit.
- Reason for applying.
- Relationship status and additional details.
- Passport photograph.
- Declaration.

The workforce application endpoint:

1. Receives the submitted form and passport image.
2. Stores the applicant record in MongoDB.
3. Uses Puppeteer to render an A4 PDF application document.
4. Returns the PDF as a downloadable response.

Administrators can retrieve submitted workforce applications and delete an application record.

The current implementation does not include a complete application approval, rejection or interview workflow.

### 6. Visitor enquiries and email replies

The contact form submits a visitor's name, email address and message.

The backend stores each message with seen/replied state and submission timestamps. Administrators can retrieve incoming messages, mark messages as seen and submit replies. The reply operation uses Nodemailer to send an email and records reply information, including email delivery status.

The backend also provides a replied-message listing and deletion endpoint.

## Technology stack

- Node.js
- Express 5
- MongoDB
- Mongoose
- JSON Web Tokens (JWT)
- Bcrypt
- Cloudinary
- Multer
- Multer Storage Cloudinary
- Nodemailer
- Puppeteer
- dotenv
- CORS
- libphonenumber-js
- EJS

## Architecture and project structure

The project uses a route-controller-model structure.

```text
church-application-backend/
├── config/
│   └── cloudinary.js
├── controllers/
│   ├── admin.controller.js
│   ├── delete.controller.js
│   ├── post.controller.js
│   ├── update.controller.js
│   └── users.controller.js
├── middleware/
│   ├── upload.js
│   └── verifyToken.js
├── models/
│   ├── Hyms.model.js
│   ├── admin.model.js
│   ├── adminReply.model.js
│   ├── news.model.js
│   ├── program.model.js
│   ├── serial.model.js
│   ├── usersMessage.model.js
│   └── workersForm.model.js
├── routes/
│   ├── admin.routes.js
│   └── users.routes.js
├── utils/
│   ├── generateSerialNumber.js
│   └── generateWorkerPDF.js
├── index.js
├── package.json
└── package-lock.json
```

### Request lifecycle

1. Express receives an HTTP request.
2. The route selects the relevant middleware and controller.
3. Middleware handles tasks such as JWT verification or multipart image upload where configured.
4. The controller validates and processes the request.
5. Mongoose reads or writes MongoDB documents.
6. Cloudinary handles uploaded images, Nodemailer handles email, or Puppeteer generates a PDF when required.
7. Express returns a JSON response or PDF file to the frontend.

## API reference

All routes are mounted under `/api`.

### Administrator routes

Base path: `/api/admin`

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/reg` | Register an administrator |
| POST | `/login` | Authenticate an administrator |
| GET | `/profile/me` | Retrieve the authenticated administrator profile |
| PUT | `/update/admin/:id` | Update administrator profile |
| POST | `/post/news` | Publish news |
| GET | `/published/news` | Retrieve news |
| PUT | `/update/news/:id` | Update news |
| DELETE | `/delete/news/:id` | Delete news |
| POST | `/post/program` | Publish a programme |
| GET | `/published/programmes` | Retrieve programmes |
| PUT | `/update/program/:id` | Update a programme |
| DELETE | `/delete/program/:id` | Delete a programme |
| POST | `/post/hymn` | Publish a hymn |
| GET | `/published/hymns` | Retrieve hymns |
| PUT | `/update/hymn/:id` | Update a hymn |
| DELETE | `/delete/hymn/:id` | Delete a hymn |
| DELETE | `/delete/appliedWorker/:id` | Delete a workforce application |

### Visitor and communication routes

Base path: `/api/user`

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/apply/workforce` | Submit a workforce application and receive its PDF |
| GET | `/apply/workforce/getdetails` | Retrieve workforce applications |
| POST | `/message` | Submit a visitor enquiry |
| GET | `/get/message` | Retrieve unreplied messages |
| POST | `/admin/reply` | Send an administrator reply by email |
| PUT | `/message/seen/:id` | Mark a message as seen |
| GET | `/get/message/replied` | Retrieve replied messages |
| DELETE | `/get/message/replied/delete/:id` | Delete a replied message |

The route table reflects the current Express route definitions. It does not imply that every endpoint is adequately protected.

## Environment variables

Create a `.env` file in the backend root directory.

The current source reads the following environment variable names:

| Variable | Purpose |
| --- | --- |
| `PORT` | Port used by the Express server |
| `mongo_URI` | MongoDB connection string |
| `frontend_URL` | Allowed frontend origin for CORS |
| `JWT_KEY` | Secret used to sign and verify JWTs |
| `cloud_name` | Cloudinary cloud name |
| `cloud_API_Key` | Cloudinary API key |
| `cloud_Secret_Key` | Cloudinary API secret |
| `church_Email` | Gmail account used for outgoing church email |
| `pass` | Gmail app password or configured SMTP credential |

Example structure:

```env
PORT=9000
mongo_URI=your_mongodb_connection_string
frontend_URL=http://localhost:5173
JWT_KEY=replace_with_a_long_random_secret

cloud_name=your_cloudinary_cloud_name
cloud_API_Key=your_cloudinary_api_key
cloud_Secret_Key=your_cloudinary_api_secret

church_Email=your_church_email
pass=your_email_app_password
```

Use your own credentials. Do not commit the `.env` file or expose private keys in source control.

## Getting started

### Requirements

- Node.js
- npm
- MongoDB database
- Cloudinary account for image uploads
- Gmail account configured for application email, or a compatible email setup

Puppeteer also needs a compatible Chromium runtime and its required system libraries in the deployment environment.

### Installation

```bash
git clone https://github.com/Wealth777/church-application-backend.git
cd church-application-backend
npm install
```

### Configure environment

Create the `.env` file in the project root and provide the variables listed above.

### Start the backend

The current `package.json` does not define a start or development script. Start the application directly:

```bash
node index.js
```

For development with the installed Nodemon dependency:

```bash
npx nodemon index.js
```

The server connects to MongoDB and listens on the configured `PORT`.

## Connected frontend

This backend is designed to serve:

**[church-application](https://github.com/Wealth777/church-application)**

The frontend currently sends requests to `http://localhost:9000/api`. Keep the frontend API origin and the backend `frontend_URL` CORS setting aligned for local development. Update both appropriately for production.

## Data models

| Model | Responsibility |
| --- | --- |
| Admin | Administrator identity, credentials and profile |
| News | Fellowship news and announcements |
| Program | Church programme information |
| Hymns | Digital hymn content |
| WorkersForm | Submitted workforce applications |
| usersMessage | Visitor enquiries and message status |
| adminReply | Administrator replies and email status |
| Serial | Serial-number generation state |

## Security and production readiness

The current codebase is a functional starting point, but it needs additional security and operational work before production use.

- **Route protection:** JWT verification is attached to the administrator profile route and replied-message listing, but many administrator create, update and delete routes remain unprotected.
- **Administrator registration:** The registration endpoint is public. Production deployments should use a controlled invitation or provisioning process.
- **Authorization:** Add role and permission checks, and derive administrator identity from the verified token instead of trusting client-supplied IDs.
- **Input validation:** Add server-side validation for all request bodies, query parameters and uploaded files.
- **PDF safety:** Escape user-submitted values before inserting them into the HTML template used by Puppeteer.
- **File handling:** Review upload configuration, file size/type restrictions and Cloudinary upload flow.
- **Error handling:** Add consistent error responses and structured server-side logging.
- **Testing:** Add automated tests for authentication, content management, workforce submissions and email replies.
- **Configuration:** Add a documented production configuration and avoid hard-coded development URLs in the frontend.
- **Operational scripts:** Add explicit start and development scripts to `package.json`.

The current package test script is a placeholder that exits with an error. No automated test suite is configured yet.

## Current scope and limitations

The inspected backend currently provides content publishing, administrator account operations, workforce application submission and retrieval, PDF generation, and visitor enquiry handling.

The current source does not provide a complete member account system, church attendance tracking, donation processing, event registration, sermon streaming, push notifications, or workforce application approval workflow.

These are potential future extensions, not existing features.

## Repository

- Frontend: https://github.com/Wealth777/church-application
- Backend: https://github.com/Wealth777/church-application-backend
