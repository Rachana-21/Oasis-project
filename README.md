# Oasis - Lake Monitoring System

A web-based application that monitors lake areas using satellite imagery and sends email alerts when lake areas fall below a threshold. The system uses Sentinel-2 satellite data to fetch real-time lake images, performs image segmentation to calculate lake area, and sends automated email notifications.

## Features

- **User Authentication**: Sign up and login system for secure access
- **Satellite Image Fetching**: Retrieves real-time satellite images of lakes using Sentinel Hub API
- **Lake Segmentation**: Uses K-means clustering to segment and identify lake boundaries
- **Area Calculation**: Automatically calculates lake area in square meters
- **Email Alerts**: Sends email notifications when lake area falls below the threshold
- **Modern UI**: Clean and responsive web interface

## About the Project

### What is Oasis?

Oasis is a comprehensive lake monitoring system designed to track and analyze lake areas using satellite imagery. It addresses the critical issue of lake encroachment and environmental degradation, particularly relevant to urban lakes in cities like Bengaluru, India. The system enables users to:

- Monitor lake areas in real-time using satellite data
- Detect significant changes in lake size that may indicate encroachment
- Receive automated alerts when lake areas fall below safety thresholds
- Visualize lake boundaries through advanced image processing

### Project Purpose

The project was created to help environmentalists, urban planners, and concerned citizens monitor lake health. With rapid urbanization leading to lake encroachment, pollution, and shrinking water bodies, Oasis provides a technical solution to track these changes and trigger timely alerts.

### Technology Stack

**Backend:**
- **Flask**: Python web framework for building the REST API and serving web pages
- **SQLAlchemy**: Database ORM for managing user accounts
- **OpenCV**: Computer vision library for image processing and segmentation
- **NumPy**: Numerical computing for pixel calculations and area computation
- **Pillow (PIL)**: Image manipulation and enhancement
- **Geopy**: Geocoding library to convert lake names to geographical coordinates
- **Sentinel Hub API**: Access to Sentinel-2 satellite imagery data
- **SMTP**: Email service for sending alerts

**Frontend:**
- **HTML5**: Structure of web pages
- **CSS3**: Styling and layout
- **JavaScript**: Client-side interactivity
- **Jinja2 Templates**: Server-side templating (Flask default)

**Database:**
- **SQLite**: Lightweight database for storing user credentials

### Project Components

#### 1. Backend Module (`Backend/`)

**`app.py`** - Main Flask Application
- Handles all HTTP routes (home, signup, login, logout, process)
- Manages user sessions and authentication
- Coordinates between different modules (segmentation, image fetching, email)
- Serves HTML templates and static files
- Main entry point of the application

**`database.py`** - Database Models
- Defines the `User` model with email and password fields
- Initializes SQLAlchemy database instance
- Handles database schema and relationships

**`lake_segmentation.py`** - Image Processing Engine
- Implements K-means clustering algorithm for lake segmentation
- Converts images to LAB color space for better segmentation
- Applies morphological operations to reduce noise
- Calculates lake area in square meters using pixel-to-meter conversion
- Returns binary mask and area measurements

**`fetch_lake_image.py`** - Satellite Image Integration
- Connects to Sentinel Hub API to fetch satellite imagery
- Uses Geopy to convert lake names to latitude/longitude coordinates
- Downloads Sentinel-2 satellite images (10m resolution)
- Processes RGB bands (B04, B03, B02) for natural color visualization
- Handles bounding box calculations for region of interest

**`send_email_alert.py`** - Notification System
- Sends email alerts via Gmail SMTP
- Compares lake area against threshold (default: 50,000 m²)
- Generates alert messages based on area status
- Handles email formatting and delivery

**`config.json`** - Configuration File
- Stores Sentinel Hub API credentials (Instance ID, Client ID, Client Secret)
- Allows easy configuration updates without modifying code

#### 2. Frontend Module (`Frontend/`)

**`app.js`** - Client-Side JavaScript
- Handles form submissions for signup and login
- Makes AJAX requests to Flask backend
- Manages client-side navigation and user feedback
- Provides interactive user experience

**`static/styles.css`** - Frontend Styling
- Custom CSS for frontend components
- Ensures consistent styling across pages

#### 3. Templates (`Backend/templates/`)

**`index.html`** - Home Page
- Landing page with information about lake encroachment issues
- Displays statistics and facts about Bengaluru lakes
- Contains the lake monitoring form (for logged-in users)
- Navigation bar with login/signup options

**`signup.html`** - Registration Page
- User registration form
- Collects email and password for new accounts
- Redirects to login after successful signup

**`login.html`** - Authentication Page
- User login form
- Validates credentials against database
- Creates session upon successful login

**`result.html`** - Results Display Page
- Shows processed lake analysis results
- Displays lake name, calculated area, and enhanced satellite image
- Provides navigation back to home or logout

#### 4. Static Assets (`Backend/static/`)

**CSS Files:**
- `index.css` - Home page styling
- `signup.css` - Signup page styling
- `result.css` - Results page styling
- `1.css` - Additional styling

**Images:**
- `enhanced_lake_image.jpg` - Latest processed lake image
- `images/` - Sample lake images and statistics
- `imagess/` - Background and theme images

#### 5. Database (`Backend/instance/`)

**`users.db`** - SQLite Database
- Stores user account information
- Automatically created on first run
- Contains email and password (currently stored in plain text - not recommended for production)

### How It Works

#### Workflow Diagram

```
1. User enters lake name
   ↓
2. System geocodes lake name → Gets coordinates
   ↓
3. Fetches satellite image from Sentinel Hub
   ↓
4. Processes image using K-means clustering
   ↓
5. Segments lake boundaries
   ↓
6. Calculates lake area in square meters
   ↓
7. Compares with threshold (50,000 m²)
   ↓
8. Sends email alert if below threshold
   ↓
9. Displays results to user
```

#### Detailed Process Flow

1. **User Input**: User logs in and enters a lake name (e.g., "Bellandur Lake")

2. **Geocoding**: `fetch_lake_image.py` uses Geopy to find the lake's coordinates
   - Example: "Bellandur Lake" → 12.9352°N, 77.6778°E

3. **Satellite Image Fetching**: 
   - Creates bounding box around coordinates (±0.05 degrees)
   - Requests Sentinel-2 image from Sentinel Hub API
   - Downloads RGB composite image

4. **Image Processing**:
   - Saves image temporarily
   - `lake_segmentation.py` reads the image
   - Converts to LAB color space for better color-based segmentation
   - Applies K-means clustering (default: 3 clusters)
   - Identifies lake cluster (usually the largest cluster)
   - Creates binary mask of lake area

5. **Area Calculation**:
   - Counts white pixels in mask (lake pixels)
   - Multiplies by pixel-to-meter ratio squared (default: 10m per pixel)
   - Result: Area in square meters

6. **Alert System**:
   - Compares calculated area with threshold
   - If < 50,000 m²: Sends alert email
   - Email includes lake name and calculated area

7. **Result Display**:
   - Shows lake name, area, and enhanced satellite image
   - User can view the processed results

### Key Algorithms

#### K-Means Clustering for Lake Segmentation

The system uses unsupervised machine learning (K-means) to identify lake pixels:

1. **Color Space Conversion**: RGB → LAB (better for color-based segmentation)
2. **Pixel Vectorization**: Reshapes image into array of pixel color vectors
3. **Clustering**: Groups pixels into K clusters based on color similarity
4. **Lake Identification**: Selects largest cluster as lake (heuristic)
5. **Noise Reduction**: Applies morphological closing to remove small gaps
6. **Area Calculation**: Counts pixels and converts to real-world units

#### Geocoding Process

- Takes lake name as string input
- Uses Nominatim geocoding service (OpenStreetMap)
- Returns latitude and longitude coordinates
- Handles multiple locations with same name (returns first match)

### Data Sources

- **Satellite Imagery**: Sentinel-2 (European Space Agency)
  - Resolution: 10 meters per pixel
  - Bands used: B04 (Red), B03 (Green), B02 (Blue)
  - Temporal coverage: Near real-time to historical

- **Geocoding**: OpenStreetMap via Geopy/Nominatim
  - Free and open-source geocoding service
  - Worldwide coverage of named locations

### Security Considerations

⚠️ **Note**: The current implementation stores passwords in plain text. For production use:
- Implement password hashing (bcrypt, argon2)
- Use HTTPS for all connections
- Add rate limiting for API endpoints
- Validate and sanitize all user inputs
- Use environment variables for sensitive credentials

### Use Cases

1. **Environmental Monitoring**: Track lake health over time
2. **Urban Planning**: Detect unauthorized encroachments
3. **Research**: Analyze lake shrinkage patterns
4. **Public Awareness**: Visualize environmental degradation
5. **Regulatory Compliance**: Monitor lakes under protection

### Limitations

- Depends on cloud-free satellite imagery
- K-means clustering may not work well for all lake types
- Geocoding accuracy depends on lake name recognition
- Email service requires internet connectivity
- Single-threaded processing (may be slow for multiple requests)

## Prerequisites

Before running this application, ensure you have the following installed:

- **Python 3.8 or higher** ([Download Python](https://www.python.org/downloads/))
- **pip** (Python package installer - usually comes with Python)
- **Git** (optional, for cloning the repository)

### Verify Python Installation

Open your terminal/command prompt and run:
```bash
python --version
```
or
```bash
python3 --version
```

You should see Python 3.8 or higher.

## Installation Instructions

### Step 1: Navigate to the Project Directory

Open your terminal/command prompt and navigate to the project folder:

**Windows (PowerShell):**
```powershell
cd C:\Users\racha\Downloads\Oasis_final\Oasis_final
```

**Windows (Command Prompt):**
```cmd
cd C:\Users\racha\Downloads\Oasis_final\Oasis_final
```

**Linux/Mac:**
```bash
cd /path/to/Oasis_final
```

### Step 2: Create a Virtual Environment (Recommended)

Creating a virtual environment isolates the project dependencies from your system Python. This is highly recommended.

**Windows:**
```powershell
python -m venv venv
```

**Linux/Mac:**
```bash
python3 -m venv venv
```

### Step 3: Activate the Virtual Environment

**Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

**Linux/Mac:**
```bash
source venv/bin/activate
```

You should see `(venv)` appear at the beginning of your terminal prompt, indicating the virtual environment is active.

### Step 4: Install Dependencies

With the virtual environment activated, install all required packages:

```bash
pip install -r requirements.txt
```

This will install:
- Flask (Web framework)
- Flask-SQLAlchemy (Database ORM)
- opencv-python (Image processing)
- Pillow (Image manipulation)
- numpy (Numerical operations)
- matplotlib (Plotting and visualization)
- geopy (Geocoding for lake coordinates)
- sentinelhub (Satellite image API)

**Note:** The installation may take a few minutes depending on your internet speed.

## Configuration

### Sentinel Hub API Credentials

The application uses Sentinel Hub API to fetch satellite images. The credentials are already configured in the `Backend/fetch_lake_image.py` file. If you need to use your own credentials:

1. Sign up at [Sentinel Hub](https://www.sentinel-hub.com/)
2. Get your Instance ID, Client ID, and Client Secret
3. Update the values in `Backend/fetch_lake_image.py`:
   - `INSTANCE_ID`
   - `CLIENT_ID`
   - `CLIENT_SECRET`

### Email Configuration

Email alerts are sent using Gmail SMTP. The email credentials are in `Backend/send_email_alert.py`. 

**⚠️ Important:** If you want to use your own email:
1. Update `sender_email` and `sender_password` in `Backend/send_email_alert.py`
2. For Gmail, you'll need to generate an "App Password" from your Google Account settings

## Running the Application

### Step 1: Navigate to the Backend Directory

```bash
cd Backend
```

### Step 2: Run the Flask Application

```bash
python app.py
```

**Linux/Mac:**
```bash
python3 app.py
```

You should see output similar to:
```
 * Running on http://127.0.0.1:5000
 * Debug mode: on
```

### Step 3: Access the Application

Open your web browser and navigate to:
```
http://127.0.0.1:5000
```
or
```
http://localhost:5000
```

## Usage Guide

### 1. Sign Up
- Click on "Sign Up" or navigate to the signup page
- Enter your email address and password
- Submit the form to create your account
- You'll be redirected to the login page

### 2. Login
- Enter your registered email and password
- Click "Login" to access the dashboard

### 3. Monitor a Lake
- On the home page, enter a lake name (e.g., "Bellandur Lake", "Dal Lake", "Lake Tahoe")
- Click "Process" or "Monitor Lake"
- The system will:
  1. Fetch the lake's coordinates using geocoding
  2. Retrieve satellite imagery from Sentinel-2
  3. Process the image to segment the lake
  4. Calculate the lake area
  5. Send an email alert if the area is below the threshold (50,000 m²)

### 4. View Results
- After processing, you'll see:
  - The lake name
  - Calculated lake area in square meters
  - Enhanced satellite image of the lake

### 5. Logout
- Click "Logout" to end your session

## Project Structure

Complete file and directory structure of the Oasis project:

```
Oasis_final/
│
├── Backend/                          # Backend application directory
│   │
│   ├── app.py                       # Main Flask application entry point
│   │                                 # - Routes: /, /signup, /login, /logout, /process
│   │                                 # - Session management
│   │                                 # - Coordinates image processing workflow
│   │
│   ├── database.py                   # Database configuration and models
│   │                                 # - SQLAlchemy initialization
│   │                                 # - User model definition (email, password)
│   │
│   ├── lake_segmentation.py         # Core image processing module
│   │                                 # - K-means clustering implementation
│   │                                 # - LAB color space conversion
│   │                                 # - Morphological operations
│   │                                 # - Area calculation function
│   │
│   ├── fetch_lake_image.py          # Satellite image acquisition module
│   │                                 # - Geocoding lake names to coordinates
│   │                                 # - Sentinel Hub API integration
│   │                                 # - Image fetching and processing
│   │                                 # - Image enhancement functions
│   │
│   ├── send_email_alert.py          # Email notification module
│   │                                 # - SMTP email sending
│   │                                 # - Threshold comparison logic
│   │                                 # - Alert message generation
│   │
│   ├── config.json                  # API credentials storage
│   │                                 # - Sentinel Hub credentials
│   │                                 # - Instance ID, Client ID, Client Secret
│   │
│   ├── enhanced_lake_image.jpg      # Latest processed lake image (temporary)
│   │
│   ├── templates/                   # HTML template files (Jinja2)
│   │   ├── index.html              # Home page with lake monitoring form
│   │   │                            # - Lake encroachment information
│   │   │                            # - User authentication status
│   │   │                            # - Lake name input form
│   │   │
│   │   ├── login.html              # User login page
│   │   │                            # - Login form
│   │   │                            # - Credential validation
│   │   │
│   │   ├── signup.html             # User registration page
│   │   │                            # - Signup form
│   │   │                            # - New user creation
│   │   │
│   │   └── result.html             # Results display page
│   │                                # - Lake name and area display
│   │                                # - Enhanced satellite image view
│   │                                # - Navigation links
│   │
│   ├── static/                      # Static assets directory
│   │   ├── index.css               # Home page stylesheet
│   │   ├── signup.css              # Signup page stylesheet
│   │   ├── result.css              # Results page stylesheet
│   │   ├── 1.css                   # Additional CSS styling
│   │   ├── enhanced_lake_image.jpg # Enhanced lake image (served to frontend)
│   │   │
│   │   ├── images/                 # Image assets directory
│   │   │   ├── Bellandur_Lake_Bengaluru_enhanced.jpg
│   │   │   ├── Dal_Lake_enhanced.jpg
│   │   │   └── stats.jpg           # Statistics visualization
│   │   │
│   │   └── imagess/                # Additional images
│   │       ├── bg.jpg              # Background images
│   │       └── light.jpg           # Theme images
│   │
│   └── instance/                    # Database instance directory
│       └── users.db                # SQLite database file
│                                    # - User accounts storage
│                                    # - Auto-created on first run
│                                    # - Stores email and password
│
├── Frontend/                        # Frontend module (alternative/separate frontend)
│   ├── app.js                      # Client-side JavaScript
│   │                                 # - Form submission handling
│   │                                 # - AJAX requests to backend
│   │                                 # - Client-side navigation
│   │
│   └── static/
│       └── styles.css              # Frontend-specific styles
│
├── requirements.txt                 # Python package dependencies
│                                    # - All required libraries with versions
│                                    # - Install using: pip install -r requirements.txt
│
└── README.md                        # Project documentation (this file)
                                      # - Installation instructions
                                      # - Usage guide
                                      # - Project overview
                                      # - Troubleshooting
```

### File Responsibilities

**Core Backend Files:**
- **`app.py`**: Orchestrates the entire application flow, handles HTTP requests
- **`database.py`**: Manages data persistence and user accounts
- **`lake_segmentation.py`**: Performs computer vision tasks (the "brain" of image analysis)
- **`fetch_lake_image.py`**: Handles external API communication and geocoding
- **`send_email_alert.py`**: Manages notification delivery

**Configuration & Data:**
- **`config.json`**: External configuration for API keys
- **`instance/users.db`**: User data persistence (SQLite database)
- **`requirements.txt`**: Dependency specification for easy setup

**User Interface:**
- **Templates**: Server-side rendered HTML pages
- **Static Files**: Client-side assets (CSS, images) served directly
- **Frontend JS**: Client-side interactivity enhancements

## Troubleshooting

### Issue: "Module not found" error

**Solution:** Make sure you've activated your virtual environment and installed all dependencies:
```bash
pip install -r requirements.txt
```

### Issue: "Port 5000 already in use"

**Solution:** Either:
1. Close the other application using port 5000, or
2. Change the port in `app.py`:
   ```python
   app.run(debug=True, port=5001)
   ```

### Issue: "Failed to fetch satellite image"

**Solution:**
1. Check your internet connection
2. Verify Sentinel Hub API credentials are correct
3. Make sure the lake name is recognizable (try well-known lakes first)

### Issue: "Email not sending"

**Solution:**
1. Verify email credentials in `send_email_alert.py`
2. Check if your email provider requires "App Passwords" (Gmail does)
3. Ensure you're connected to the internet

### Issue: Database errors

**Solution:** Delete the database file and let Flask recreate it:
```bash
# Navigate to Backend/instance/
# Delete users.db
# Restart the application
```

## Technical Details

### Lake Segmentation Algorithm
- Uses K-means clustering on LAB color space
- Identifies the lake cluster based on pixel count
- Applies morphological operations to reduce noise
- Calculates area using pixel-to-meter ratio conversion

### API Endpoints
- `GET /` - Home page
- `GET/POST /signup` - User registration
- `GET/POST /login` - User authentication
- `GET /logout` - User logout
- `POST /process` - Process lake monitoring request

## Dependencies Explained

- **Flask**: Lightweight web framework for Python
- **Flask-SQLAlchemy**: Database toolkit and ORM for Flask
- **opencv-python**: Computer vision library for image processing
- **Pillow**: Python Imaging Library for image manipulation
- **numpy**: Fundamental package for numerical computing
- **matplotlib**: Plotting library (currently commented out but available)
- **geopy**: Geocoding library to convert lake names to coordinates
- **sentinelhub**: Python client for Sentinel Hub services

## Development

### Running in Debug Mode
The application runs in debug mode by default. For production, set `debug=False` in `app.py`:
```python
app.run(debug=False)
```

### Database
The application uses SQLite database stored in `Backend/instance/users.db`. This is automatically created on first run.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available for educational purposes.

## Support

For issues or questions:
1. Check the Troubleshooting section above
2. Review the code comments in each Python file
3. Check Flask and other library documentation

## Future Enhancements

Potential improvements:
- Real-time monitoring dashboard
- Historical lake area tracking
- Multiple lake comparison
- Mobile app version
- Advanced machine learning models
- Integration with weather APIs

---

**Happy Monitoring! 🏞️**

