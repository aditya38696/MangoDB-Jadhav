# Notes Application

A full-stack web application for managing personal notes with MongoDB integration. This application provides a complete CRUD (Create, Read, Update, Delete) interface for notes management with both web-based and MongoDB shell operations.

## Features

- Create, read, update, and delete notes through a web interface
- RESTful API backend built with Node.js and Express
- MongoDB database integration for persistent storage
- Direct MongoDB shell scripts for database operations
- Responsive and user-friendly frontend design

## Project Structure

```
notes-app/
├── backend/
│   ├── config/
│   │   └── db.js              # Database connection
│   ├── controllers/
│   │   └── notesController.js # Note operations
│   ├── models/
│   │   └── Note.js            # Note data model
│   ├── routes/
│   │   └── notes.js           # API routes
│   ├── mongo-scripts/         # MongoDB shell scripts
│   │   ├── insert-note.js
│   │   ├── update-note.js
│   │   ├── delete-note.js
│   │   ├── find-notes.js
│   │   └── README.md
│   ├── .env                   # Environment variables
│   ├── package.json           # Dependencies
│   └── server.js              # Main server file
└── frontend/
    ├── index.html             # Main HTML file
    ├── styles.css             # Styling
    └── script.js              # Frontend logic
```

## Prerequisites

Before you begin, ensure you have installed:

1. **Node.js** (version 14 or higher) - [Download here](https://nodejs.org/)
2. **MongoDB** (version 4.0 or higher) - [Download here](https://www.mongodb.com/try/download/community)
3. **Git** (optional, for version control) - [Download here](https://git-scm.com/)

## Installation

### 1. Clone or Download the Repository

If you have Git installed:
```bash
git clone <repository-url>
```

Or download the project files to:
```
C:\Users\Nandini\OneDrive\Desktop\aditya dasharath\notes-app
```

### 2. Start MongoDB

MongoDB needs to be running for the application to work:

1. Open a new terminal/command prompt
2. Run MongoDB with the command:
   ```bash
   mongod
   ```
   
   If MongoDB is installed as a service, it might already be running. If you get an error, try:
   ```bash
   # On Windows
   net start MongoDB
   ```

### 3. Set up the Backend

1. Open a new terminal/command prompt
2. Navigate to the backend directory:
   ```bash
   cd "C:\Users\Nandini\OneDrive\Desktop\aditya dasharath\notes-app\backend"
   ```

3. Install the required dependencies:
   ```bash
   npm install
   ```

### 4. Configure Environment Variables

The application uses environment variables stored in the `.env` file:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/notesdb
```

You can modify these values if needed:
- `PORT`: The port the backend server will run on
- `MONGODB_URI`: The MongoDB connection string

## Running the Application

### Start the Backend Server

From the backend directory:
```bash
npm run dev
```

This will start the development server with auto-reloading. You should see:
```
Server is running on port 5000
Connected to MongoDB
MongoDB connected successfully
```

### Access the Frontend Interface

You have two options to access the frontend:

#### Option 1: Direct File Access
1. Open your file explorer
2. Navigate to:
   ```
   C:\Users\Nandini\OneDrive\Desktop\aditya dasharath\notes-app\frontend\
   ```
3. Double-click on `index.html` to open it in your default browser

#### Option 2: Serve with a Local Server
1. Open a new terminal/command prompt
2. Navigate to the frontend directory:
   ```bash
   cd "C:\Users\Nandini\OneDrive\Desktop\aditya dasharath\notes-app\frontend"
   ```
3. Serve the frontend:
   ```bash
   npx serve
   ```
4. Visit `http://localhost:3000` in your browser

## Using the Web Interface

1. **Create a Note**:
   - Enter a title in the "Title" field
   - Enter content in the "Content" field
   - Click "Add Note"

2. **View Notes**: 
   - All notes will appear below the form

3. **Edit a Note**: 
   - Click the "Edit" button on any note
   - Modify the title/content
   - Click "Save Changes"

4. **Delete a Note**: 
   - Click the "Delete" button on any note
   - Confirm the deletion

## MongoDB Shell Operations

The application includes scripts for direct MongoDB operations. These are located in:
```
backend/mongo-scripts/
```

### Available Scripts

1. **Insert a Note**:
   ```bash
   mongo notesdb mongo-scripts/insert-note.js
   ```

2. **Find All Notes**:
   ```bash
   mongo notesdb mongo-scripts/find-notes.js
   ```

3. **Update a Note**:
   - First, edit `update-note.js` to replace `"NOTE_ID_HERE"` with an actual note ID
   ```bash
   mongo notesdb mongo-scripts/update-note.js
   ```

4. **Delete a Note**:
   - First, edit `delete-note.js` to replace `"NOTE_ID_HERE"` with an actual note ID
   ```bash
   mongo notesdb mongo-scripts/delete-note.js
   ```

### Manual MongoDB Shell Commands

You can also perform operations manually in the MongoDB shell:

1. **Start MongoDB Shell**:
   ```bash
   mongo
   ```

2. **Connect to the Database**:
   ```javascript
   use notesdb
   ```

3. **Insert a Note**:
   ```javascript
   db.notes.insertOne({
     title: "Manual Note",
     content: "This note was created manually in MongoDB shell.",
     createdAt: new Date(),
     updatedAt: new Date()
   })
   ```

4. **Find Notes**:
   ```javascript
   db.notes.find().pretty()
   ```

5. **Update a Note**:
   ```javascript
   db.notes.updateOne(
     { _id: ObjectId("YOUR_NOTE_ID") },
     { 
       $set: { 
         title: "Updated Title",
         content: "Updated content.",
         updatedAt: new Date()
       }
     }
   )
   ```

6. **Delete a Note**:
   ```javascript
   db.notes.deleteOne({ _id: ObjectId("YOUR_NOTE_ID") })
   ```

## API Endpoints

The backend provides the following RESTful API endpoints:

- `GET /api/notes` - Retrieve all notes
- `GET /api/notes/:id` - Retrieve a specific note
- `POST /api/notes` - Create a new note
- `PUT /api/notes/:id` - Update an existing note
- `DELETE /api/notes/:id` - Delete a note

## Troubleshooting

### Common Issues

1. **Port Already in Use**:
   - Change the PORT value in `.env` file
   - Or stop the process using the port

2. **MongoDB Connection Failed**:
   - Ensure MongoDB is running (`mongod`)
   - Check the MONGODB_URI in `.env` file

3. **Frontend Not Loading**:
   - Try using a local server: `npx serve`
   - Check browser console for errors

4. **Dependencies Not Installing**:
   - Clear npm cache: `npm cache clean --force`
   - Delete `node_modules` folder and `package-lock.json`
   - Run `npm install` again

### Getting Note IDs

To get the ObjectId of a note for MongoDB shell operations:

1. In MongoDB shell:
   ```javascript
   use notesdb
   db.notes.find({}, {_id: 1}).pretty()
   ```

2. Through the web interface:
   - Open browser developer tools (F12)
   - Check network requests when loading notes
   - Or check the response from GET /api/notes

## Technologies Used

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Database Driver**: mongodb (npm package)
- **Other Libraries**: cors, dotenv

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Generated for Aditya Dasharath