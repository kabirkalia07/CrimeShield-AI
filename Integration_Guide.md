# CrimeShield AI — CrewAI & Server Integration Guide

This guide provides a step-by-step breakdown of how the CrimeShield AI dashboard integrates with a backend Python server and the CrewAI agent framework.

## Architecture Overview
To move from a pure frontend mockup to a fully functional live system, you need three components:
1. **The CrewAI Python Script**: Runs the 5 AI agents (Profiling, Spatial, Temporal, etc.) and processes the data.
2. **The Flask Server (Backend)**: Acts as a bridge. It receives the outputs from the CrewAI agents and broadcasts them to the dashboard.
3. **The HTML Dashboard (Frontend)**: Listens to the Flask server via Server-Sent Events (SSE) or WebSockets and updates the UI live.

---

## Step 1: Set Up the Backend Server (Flask)

You need a lightweight server to handle communication.

1. **Install Dependencies:**
   ```bash
   pip install flask flask-cors
   ```

2. **Create `server.py`:**
   This server will have an endpoint `/api/event` where the CrewAI agent sends updates, and an SSE endpoint `/stream` where the HTML dashboard listens.
   
   ```python
   from flask import Flask, request, Response, jsonify
   from flask_cors import CORS
   import queue

   app = Flask(__name__)
   CORS(app)

   # Queue to hold events sent by CrewAI
   event_queue = queue.Queue()

   @app.route('/api/event', methods=['POST'])
   def receive_event():
       """CrewAI agents send HTTP POST requests here when they finish a task."""
       data = request.json
       event_queue.put(data)
       return jsonify({"status": "received"}), 200

   @app.route('/stream')
   def stream():
       """The HTML dashboard connects here to listen for live updates."""
       def event_stream():
           while True:
               event = event_queue.get()
               # Yield the event formatted for Server-Sent Events (SSE)
               import json
               yield f"data: {json.dumps(event)}\n\n"
       return Response(event_stream(), mimetype="text/event-stream")

   if __name__ == '__main__':
       app.run(port=5050, debug=True)
   ```

---

## Step 2: Implement the CrewAI Agents

Now, create the Python script that runs the agents. Every time an agent completes a task, it sends an HTTP POST request to the Flask server.

1. **Install CrewAI:**
   ```bash
   pip install crewai langchain-openai requests
   ```

2. **Create `crew_agent.py`:**
   ```python
   import requests
   from crewai import Agent, Task, Crew, Process
   from langchain_openai import ChatOpenAI

   DASHBOARD_URL = "http://localhost:5050/api/event"
   llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0.2)

   def push_to_dashboard(event_type, message, payload=None):
       """Sends real-time updates to the Flask server."""
       requests.post(DASHBOARD_URL, json={
           "type": event_type, 
           "message": message,
           "data": payload or {}
       })

   # Define your Agents
   spatial_analyst = Agent(
       role="Spatial Analyst",
       goal="Identify geographic clusters",
       backstory="Expert GIS specialist.",
       llm=llm
   )

   predictive_analyst = Agent(
       role="Predictive Intelligence Analyst",
       goal="Forecast where the next crime will occur.",
       backstory="Senior analyst at Predictive Policing Unit.",
       llm=llm
   )

   # Define your Tasks
   task_spatial = Task(
       description="Analyze Sector 18 and Dwarka Sector 7 coordinates.",
       expected_output="High risk overlap locations.",
       agent=spatial_analyst
   )

   task_predictive = Task(
       description="Generate alert for Sector 18 Vehicle Theft.",
       expected_output="JSON alert object with coordinates and confidence.",
       agent=predictive_analyst
   )

   # Run the Pipeline
   print("Starting Pipeline...")
   push_to_dashboard("system", "Starting CrimeShield Crew execution...")

   # Stage 1 Execution
   push_to_dashboard("agent", "▶ Agent: Spatial Analyst")
   mini_crew_1 = Crew(agents=[spatial_analyst], tasks=[task_spatial])
   result_1 = mini_crew_1.kickoff()
   push_to_dashboard("task", "  [Result] High overlap detected in Sector 18.")

   # Stage 2 Execution (Alert Dispatch)
   push_to_dashboard("agent", "▶ Agent: Predictive Intelligence Analyst")
   mini_crew_2 = Crew(agents=[predictive_analyst], tasks=[task_predictive])
   result_2 = mini_crew_2.kickoff()
   
   # Trigger the UI Alert
   alert_payload = {
       "sector": "Sector 18",
       "type": "Vehicle Theft",
       "confidence": 91
   }
   push_to_dashboard("alert", "▶ PREDICTIVE ALERTS DISPATCHED!", alert_payload)
   ```

---

## Step 3: Connect the HTML Dashboard

Modify your HTML file to stop using `setTimeout()` and instead listen to the Flask server using an `EventSource`.

In your HTML file's `<script>` section, update the `runCrewAI` logic:

```javascript
// Connect to the Flask server's SSE endpoint
const eventSource = new EventSource("http://localhost:5050/stream");

eventSource.onmessage = function(event) {
    const data = JSON.parse(event.data);
    
    // 1. Log to the terminal
    appendLog(data.type, data.message);
    
    // 2. Update the Pipeline progress bar
    if (data.type === "agent") {
        updatePipelineStep(data.step_id); // e.g., 'p1', 'p2'
    }

    // 3. Trigger Map Alerts
    if (data.type === "alert") {
        if (data.data.sector === "Sector 18") {
            triggerIncident1(); // Shows red dot and opens WhatsApp modal
        }
    }
};

function runCrewAI() {
    // Instead of faking the timer, tell the backend to start the python script
    fetch("http://localhost:5050/api/start-agents", { method: "POST" });
    appendLog("system", "$ python crew_agent.py");
}
```

## Summary of the Flow:
1. User clicks **"Initialize CrewAI Pipeline"** on the dashboard.
2. Dashboard tells the **Flask Server** to start.
3. Flask server runs `crew_agent.py`.
4. As **CrewAI** agents finish their specific tasks (Profiling, Anomaly detection, etc.), they send POST requests back to Flask.
5. Flask streams those updates to the Dashboard via `EventSource`.
6. Dashboard prints the live terminal logs and eventually triggers the Map/WhatsApp alerts.
