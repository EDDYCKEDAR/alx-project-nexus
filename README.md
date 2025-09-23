🚀 ALX Project Nexus

A full-stack web application built as part of the ALX Software Engineering Program.
This project demonstrates modern development practices using Next.js, React, and Node.js, with a focus on responsive UI, API integration, and scalable architecture.

📌 Features

🔐 User Authentication – secure sign-up/login.

🛒 Product Management – add, update, and view products.

🧑‍🤝‍🧑 User Context – global state management using React Context API.

📱 Responsive Design – works seamlessly on desktop and mobile.

⚡ API Routes – server-side logic with Next.js API endpoints.

📂 Clean Project Structure – reusable components and modular codebase.

🛠️ Tech Stack

Frontend: Next.js, React, Tailwind CSS

Backend: Node.js, Next.js API Routes

Database: MongoDB (via Mongoose models)

State Management: React Context API

Version Control: Git & GitHub

📂 Project Structure
alx-project-nexus/
├── app/                # Next.js app directory
│   ├── api/            # API routes (product, user, etc.)
│   └── ...             # UI pages and components
├── components/         # Reusable UI components (Header, Footer, etc.)
├── context/            # Global state management (AppContext)
├── models/             # Mongoose models (e.g., user.js)
├── public/             # Static assets
├── .gitignore
├── package.json
└── README.md

⚙️ Installation & Setup

Follow these steps to run the project locally:

Clone the repository

git clone https://github.com/EDDYCKEDAR/alx-project-nexus.git
cd alx-project-nexus


Install dependencies

npm install


Set up environment variables
Create a .env file in the root directory and add:

MONGODB_URI=your_mongodb_connection_string
NEXTAUTH_SECRET=your_secret_key


Run the development server

npm run dev


Open http://localhost:3000
 to view it in the browser.

🧪 Testing

Run unit tests:

npm test


Check API routes with Postman
 or curl.

📈 Future Improvements

✅ Add user roles (admin, customer).

✅ Implement product search & filtering.

✅ Integrate payment gateway (e.g., Stripe).

✅ Add Docker support for easier deployment.

🤝 Contributing

Pull requests are welcome!
For major changes, please open an issue first to discuss what you’d like to change.

📜 License

This project is licensed under the MIT License.

👤 Author

TUYISENGE EDDY KEDAR

GitHub: @EDDYCKEDAR
