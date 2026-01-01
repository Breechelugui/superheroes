# Superheroes API

A Flask-based REST API for tracking heroes and their superpowers. This application demonstrates a complete backend implementation with database models, validations, and RESTful endpoints.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Setup](#setup)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Database Models](#database-models)
- [Validations](#validations)
- [Technologies Used](#technologies-used)
- [Author](#author)
- [License](#license)

## Features

- **Hero Management**: Create and retrieve superhero information
- **Power Tracking**: Manage superpowers and their descriptions
- **Hero-Power Association**: Associate heroes with powers through strength ratings
- **Data Validation**: Comprehensive validation for data integrity
- **REST API**: Fully RESTful endpoints for all operations
- **Email Support**: Flask-Mail integration for email notifications
- **CORS Support**: Cross-origin resource sharing enabled
- **Database Migrations**: Automatic database migrations with Flask-Migrate

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git

### Clone the Repository

```bash
git clone <repository-url>
cd superheroes
```

### Create Virtual Environment

```bash
# On Linux/Mac
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Setup

### Database Initialization

1. Initialize the database migrations:

```bash
flask db init
```

2. Create the initial migration:

```bash
flask db migrate -m "Initial migration"
```

3. Apply the migrations:

```bash
flask db upgrade
```

4. Seed the database with sample data:

```bash
python seed.py
```

### Environment Configuration (Optional)

For email functionality, create a `.env` file in the root directory:

```
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password
```

Update these values in `app.py` if using Flask-Mail functionality.

## Running the Application

Start the Flask development server:

```bash
python app.py
```

The API will be available at `http://localhost:5000`

## API Endpoints

### Heroes

#### Get All Heroes
```
GET /heroes
```

Returns a list of all heroes with basic information.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Kamala Khan",
    "super_name": "Ms. Marvel"
  }
]
```

#### Get Hero by ID
```
GET /heroes/:id
```

Returns detailed information about a specific hero, including their associated powers.

**Response (Success):**
```json
{
  "id": 1,
  "name": "Kamala Khan",
  "super_name": "Ms. Marvel",
  "hero_powers": [
    {
      "id": 1,
      "hero_id": 1,
      "power_id": 2,
      "strength": "Strong",
      "hero": {
        "id": 1,
        "name": "Kamala Khan",
        "super_name": "Ms. Marvel"
      },
      "power": {
        "id": 2,
        "name": "flight",
        "description": "gives the wielder the ability to fly through the skies at supersonic speed"
      }
    }
  ]
}
```

**Response (Hero Not Found):**
```json
{
  "error": "Hero not found"
}
```

### Powers

#### Get All Powers
```
GET /powers
```

Returns a list of all available superpowers.

**Response:**
```json
[
  {
    "id": 1,
    "name": "super strength",
    "description": "gives the wielder super-human strengths"
  }
]
```

#### Get Power by ID
```
GET /powers/:id
```

Returns detailed information about a specific power.

**Response (Success):**
```json
{
  "id": 1,
  "name": "super strength",
  "description": "gives the wielder super-human strengths"
}
```

**Response (Power Not Found):**
```json
{
  "error": "Power not found"
}
```

#### Update Power
```
PATCH /powers/:id
```

Update the description of an existing power.

**Request Body:**
```json
{
  "description": "Valid Updated Description (at least 20 characters)"
}
```

**Response (Success):**
```json
{
  "id": 1,
  "name": "super strength",
  "description": "Valid Updated Description"
}
```

**Response (Validation Error):**
```json
{
  "errors": ["Description must be at least 20 characters long"]
}
```

### Hero Powers

#### Create Hero Power Association
```
POST /hero_powers
```

Create a new association between a hero and a power with a specific strength rating.

**Request Body:**
```json
{
  "strength": "Average",
  "power_id": 1,
  "hero_id": 3
}
```

**Response (Success):**
```json
{
  "id": 11,
  "hero_id": 3,
  "power_id": 1,
  "strength": "Average",
  "hero": {
    "id": 3,
    "name": "Gwen Stacy",
    "super_name": "Spider-Gwen"
  },
  "power": {
    "id": 1,
    "name": "super strength",
    "description": "gives the wielder super-human strengths"
  }
}
```

**Response (Validation Error):**
```json
{
  "errors": ["Strength must be one of ['Strong', 'Weak', 'Average']"]
}
```

## Database Models

### Hero
- `id` (Integer, Primary Key)
- `name` (String, Required)
- `super_name` (String, Required)
- `hero_powers` (Relationship to HeroPower)

### Power
- `id` (Integer, Primary Key)
- `name` (String, Required)
- `description` (String, Required, min 20 characters)
- `hero_powers` (Relationship to HeroPower)

### HeroPower
- `id` (Integer, Primary Key)
- `hero_id` (Integer, Foreign Key, Required)
- `power_id` (Integer, Foreign Key, Required)
- `strength` (String, Required, one of: 'Strong', 'Weak', 'Average')
- `hero` (Relationship to Hero)
- `power` (Relationship to Power)

## Validations

### Power Model
- `description` must be present and at least 20 characters long

### HeroPower Model
- `strength` must be one of: `'Strong'`, `'Weak'`, or `'Average'`

## Technologies Used

- **Flask** - Web framework
- **SQLAlchemy** - ORM for database operations
- **Flask-SQLAlchemy** - SQLAlchemy integration with Flask
- **Flask-Migrate** - Database migrations
- **Flask-CORS** - Cross-origin resource sharing
- **Flask-Mail** - Email support
- **SQLite** - Database engine

## Sample Data

The application comes with pre-seeded data including:
- 10 superheroes (Ms. Marvel, Squirrel Girl, Spider-Gwen, etc.)
- 4 superpowers (Super Strength, Flight, Super Human Senses, Elasticity)
- Multiple hero-power associations with varying strength levels

## Testing

Import the provided Postman collection (`challenge-2-superheroes.postman_collection.json`) to test all endpoints.

## Troubleshooting

### Database Not Found
- Ensure you've run `python seed.py` to create and populate the database

### Port Already in Use
- The default port is 5000. To use a different port:
```bash
python app.py --port 5001
```

### Email Not Sending
- Verify your email credentials in `app.py`
- If using Gmail, ensure you've generated an app-specific password
- Check that MAIL_SERVER and MAIL_PORT are correctly configured

## Author

Created by: Brenda Chelagat

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, questions, or contributions, please reach out to the project owner or create an issue in the repository.
