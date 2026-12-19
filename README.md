# Exercise 11: API Integration and Data Processing

## Aim
To call a REST API (Weather API), parse the JSON response, and write the extracted data to a database/CSV file using UiPath.

## Algorithm
1. Start the workflow.
2. Send a GET request to the Weather REST API using `HTTP Request`.
3. Parse the JSON response using `Deserialize JSON`.
4. Extract `temperature` and `windspeed` values.
5. Build a DataTable and insert the row into the database table.
6. Stop.

## Procedure
1. Create project `Ex11_APIIntegration`.
2. Install **UiPath.WebAPI.Activities** and **UiPath.Database.Activities**.
3. Add **HTTP Request**:
   - Endpoint: `"https://api.open-meteo.com/v1/forecast?latitude=13.08&longitude=80.27&current_weather=true"`
   - Method: `GET` | Response content: `jsonResponse`
4. Add **Deserialize JSON**: `jsonResponse` → `jObj`.
5. Extract fields using **Assign**.
6. Use **Build Data Table** + **Add Data Row**, then insert into `WeatherData` using **Insert** (Database activity).
7. Run the workflow.

## Expressions / Code
```vb
temp = jObj("current_weather")("temperature").ToString
windSpeed = jObj("current_weather")("windspeed").ToString
```

## Output
```text
Temperature: 29.5°C, WindSpeed: 12.3 km/h
Data inserted into WeatherData table successfully.
```

## Result
Thus, REST API integration, JSON parsing, and database insertion were successfully automated in UiPath.
