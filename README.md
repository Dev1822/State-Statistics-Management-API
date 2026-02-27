# State Statistics Management API

## Objective

Build a REST API using Express.js that manages statistical records of Indian states stored in an in-memory JSON array.

---

## Features

- Manages state records (ID, Name, Population, Literacy Rate, Annual Budget, GDP).
- 13 routes implemented (GET, POST, PUT, PATCH, DELETE).
- CORS enabled.
- Proper error handling for non-existent states.
- Separate routes for updating population, budget, literacy rate, and GDP.
- Partial and full update support (PUT vs PATCH).
- Delete using ID, Name, and Literacy Rate condition.

---

## Implemented Routes

### GET Routes

GET /states - Returns all states.

GET /states/:id - Returns state details by ID (Dynamic).

GET /states/highest-gdp - Returns state with highest GDP.

---

### POST Route

POST /states - Creates a new state.

---

### PUT Routes

PUT /states/:id - Replaces a state completely by ID.

PUT /states/:id/budget - Updates annual budget of a specific state.

PUT /states/:id/population - Updates population of a specific state.

---

### PATCH Routes

PATCH /states/:id/literacy - Updates literacy rate of a specific state.

PATCH /states/:id/gdp - Updates GDP of a specific state.

PATCH /states/:id - Partially updates any state fields.

---

### DELETE Routes

DELETE /states/:id - Deletes state by ID.

DELETE /states/name/:stateName - Deletes state by Name.

DELETE /states/low-literacy/:percentage - Deletes states below given literacy rate.

---

## Sample API URLs

List all states:

/states

Find state by ID:

/states/7

Find state with highest GDP:

/states/highest-gdp

Create state:

/states

Replace state:

/states/7

Update Budget:

/states/7/budget

Update Population:

/states/7/population

Update Literacy:

/states/7/literacy

Update GDP:

/states/7/gdp

Delete by ID:

/states/7

Delete by Name:

/states/name/Gujarat

Delete by Literacy:

/states/low-literacy/70

---

Render Deployment Link : https://state-statistics-management-api.onrender.com/
