# Example Endpoints

🟣 `GET /api/user/summary`
* Purpose: Fetch a user’s time tracking summary

* Auth: Bearer token (JWT)

* Response: <pre>{
  "timeframe": "weekly",
  "data": {
    "work": { "current": 32, "previous": 36 },
    "play": { "current": 10, "previous": 8 },
    "study": { "current": 4, "previous": 7 },
    "exercise": { "current": 4, "previous": 5 },
    "social": { "current": 5, "previous": 10 },
    "selfCare": { "current": 2, "previous": 2 }
  }
}</pre>

🟣 `POST /api/user/time-entry`

* Purpose: Add or update a tracked time entry

* Request: <pre> 
{
  "category": "work",
  "hours": 2,
  "date": "2025-06-08"
}
</pre>

* Response: <pre>
{ "message": "Entry saved successfully" }
</pre>