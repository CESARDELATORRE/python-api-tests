[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/MicrosoftDocs/mslearn-advanced-copilot)

# Apply advanced GitHub Copilot techniques
Discover new ways to leverage advanced GitHub Copilot techniques within a Python repository to implement an interactive HTML form and an Application Programming Interface (API) endpoint. 
Gain more practical experience by using this repository that contains a Python Web Application that hosts a Travel Weather API.


## Requirements

1. Enable your [GitHub Copilot service](https://github.com/github-copilot/signup)
1. Open [this repository with Codespaces](https://codespaces.new/MicrosoftDocs/mslearn-copilot-codespaces-python)

## 💪🏽 Exercise
The current API is not exposing country/{country} which needs to be implemented to list cities. The route should allow only GET HTTP requests with a JSON response providing information from the historical high and low for that country, city, and given month.

As with any implementation, this addition should include at least one test function to work with the pytest runner and test framework. 

### 🛠 Step 1: Add a new route 
On our first exercise we will create a new route in our API. Go to the main.py file, and by using the inline chat with the following command `ctrl` + `i` (on Windows) or  `cmd` + `i`(on Mac) ask GitHub Copilot to help you create a new API that shows you the cities of a country. 

`> Create a new route that exposes the cities of a country.`


This prompt should give you something similar like this:


```python
# Create a new route that exposes the cities of a country:
@app.get('/countries/{country}')
def cities(country: str):
    return list(data[country].keys())

```
Note: Try your new route and refine your prompt until the result is as desired.

### 🔎 Step 2: Create a test
Now that you have created a new route, let's create a test with Copilot Chat for this route that uses Spain as the country. Remember to select your code and ask Copilot Chat to help you with this specific API that we just have created.

`> /tests help me to create a new test for this route that uses Spain as the country.`

![Copilot Chat image example](./images/ideascopilot.png)


Once Copilot has helped you to create your test, try it. If this is not functioning as expected, feel free to share those details with Copilot in the chat. For example:

`> This test is not quite right, it is not including cities that doesn't exist. Only Seville is part of the API.`


It should give you another solution. Keep trying until you achieve the desired result.

### 🐍 Step 3: Use an agent to write the project
During this step we will be using an agent (workspace) to write the project documentation on how to run this project. In the GitHub Copilot Chat, we will try the following prompt:

`> @workspace help me to use an agent to write the project documentation on how to run it .`

Finally, verify the new endpoint is working by trying it out by going to the `/docs` endpoint and confirming that the endpoint shows up.


🚀 Congratulations, through the exercise, you haven't only used copilot to generate code but also done it in an interactive and fun way! You can use GitHub Copilot to not only generate code, but write documentation, test your applications and more.

---

# 🚀 Quick Start Guide

## 📋 Prerequisites

- **Python 3.10+** (recommended)
- **Git** (for cloning the repository)
- **GitHub Copilot** (optional, for development assistance)

## 🛠️ Installation & Setup

### Option 1: GitHub Codespaces (Recommended)
1. Click the "Open in GitHub Codespaces" badge at the top of this README
2. Wait for the environment to set up automatically
3. The application will start automatically on port 8000

### Option 2: Local Development

#### 1. Clone the Repository
```bash
git clone https://github.com/MicrosoftDocs/mslearn-advanced-copilot.git
cd mslearn-advanced-copilot
```

#### 2. Create Virtual Environment
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

#### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

## ▶️ Running the Application

### Development Server
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at:
- **Application**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs
- **Alternative Docs**: http://localhost:8000/redoc

### Production Server
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

## 🧪 Testing

### Run All Tests
```bash
# Using pytest
python -m pytest test_main.py -v

# Or using Python's unittest
python -m unittest test_main.py -v
```

### Run Specific Tests
```bash
python -m pytest test_main.py::test_countries -v
```

## 📡 API Endpoints

| Method | Endpoint | Description | Example |
|--------|----------|-------------|---------|
| `GET` | `/` | Redirects to API documentation | `/` |
| `GET` | `/countries` | List all available countries | `/countries` |
| `GET` | `/countries/{country}` | List cities in a country | `/countries/Spain` |
| `GET` | `/countries/{country}/{city}/{month}` | Get weather data for specific location and month | `/countries/Spain/Seville/January` |
| `GET` | `/requirements` | View project dependencies | `/requirements` |

### Example API Calls

#### Get all countries:
```bash
curl http://localhost:8000/countries
```
Response: `["England", "France", "Germany", "Italy", "Peru", "Portugal", "Spain"]`

#### Get cities in Spain:
```bash
curl http://localhost:8000/countries/Spain
```
Response: `["Seville"]`

#### Get weather data for Seville in January:
```bash
curl http://localhost:8000/countries/Spain/Seville/January
```
Response: `{"high": 61, "low": 41}`

## 🐳 Docker Deployment

### Build and Run with Docker
```bash
# Build the Docker image
docker build -f Dockerfile.prod -t weather-api .

# Run the container
docker run -p 8000:8000 weather-api
```

### Using Docker Compose (optional)
Create a `docker-compose.yml`:
```yaml
version: '3.8'
services:
  weather-api:
    build:
      context: .
      dockerfile: Dockerfile.prod
    ports:
      - "8000:8000"
    restart: unless-stopped
```

Then run:
```bash
docker-compose up -d
```

## 📊 Project Structure

```
mslearn-advanced-copilot/
├── main.py                 # FastAPI application
├── weather.json           # Weather data
├── test_main.py           # Test suite
├── requirements.txt       # Python dependencies
├── Dockerfile.prod        # Production Docker configuration
├── .dockerignore         # Docker ignore file
├── .devcontainer/        # VS Code dev container config
├── static/               # Static files
└── .well-known/          # OpenAPI schema
```

## 🔧 Development

### Adding New Features
1. Modify `main.py` to add new endpoints
2. Update `test_main.py` with corresponding tests
3. Run tests to ensure everything works
4. Update documentation as needed

### Code Quality
- Follow PEP 8 style guidelines
- Add docstrings to functions
- Write tests for new features
- Use type hints where appropriate

## 🐛 Troubleshooting

### Common Issues

**Port already in use:**
```bash
# Find process using port 8000
lsof -i :8000
# Kill the process
kill -9 <PID>
```

**Dependencies not installing:**
```bash
# Upgrade pip
pip install --upgrade pip
# Install with verbose output
pip install -r requirements.txt -v
```

**Tests failing:**
```bash
# Ensure all dependencies are installed
pip install -r requirements.txt
# Run tests with more verbose output
python -m pytest test_main.py -v -s
```

## 🔗 Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Codespaces](https://docs.github.com/en/codespaces)

---

# Legal Notices

Microsoft and any contributors grant you a license to the Microsoft documentation and other content
in this repository under the [Creative Commons Attribution 4.0 International Public License](https://creativecommons.org/licenses/by/4.0/legalcode),
see the [LICENSE](LICENSE) file, and grant you a license to any code in the repository under the [MIT License](https://opensource.org/licenses/MIT), see the
[LICENSE-CODE](LICENSE-CODE) file.

Microsoft, Windows, Microsoft Azure and/or other Microsoft products and services referenced in the documentation
may be either trademarks or registered trademarks of Microsoft in the United States and/or other countries.
The licenses for this project do not grant you rights to use any Microsoft names, logos, or trademarks.
Microsoft's general trademark guidelines can be found at http://go.microsoft.com/fwlink/?LinkID=254653.

Privacy information can be found at https://privacy.microsoft.com/en-us/

Microsoft and any contributors reserve all other rights, whether under their respective copyrights, patents,
or trademarks, whether by implication, estoppel or otherwise.
