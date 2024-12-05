## Introduction

Our project focuses on creating a mobile application that integrates with a Continuous Glucose Monitor (CGM). The CGM tracks glucose levels in real time, providing insights for patients managing diabetes type 1. Due to hardware constraints, I implemented a simulation to mimic real-time data collection and processing.

The key goals of this project, more specifically working with data and databases, include:

Simulating glucose data with Python.
Using Flask APIs to connect the back end and front end.
Visualizing glucose trends with a React Native application.

My contribution to the project so far is built on technologies that simulate, process, and visualize glucose data:

* Python: Computes the simulated data and back-end logic.
* SQLite: Serves as the database, where it is stored locally on a file-base system.
* Flask: Provides RESTful APIs to expose data to the front end.
* React Native: Powers the mobile application for real-time data visualization.
* Matplotlib: Used during development to test and visualize simulated data.

Although the current implementation uses simulated data, this project serves as a proof of concept for a fully integrated system. It demonstrates the potential for building a scalable, real-time application that can improve quality of life for individuals relying on continuous glucose monitoring.

## How Other Apps Collect and Store Data

## Simulating Glucose Data
To simulate real-time glucose readings, I developed a Python script that generates and inserts new glucose data into an SQLite database every 3 minutes. This approach mimics how a real Continuous Glucose Monitor (CGM) device would send data to an application.

The simulated data includes:

* Timestamp: The current time when the data is generated.
* Glucose Level: A randomly generated value between 70 and 180 mg/dL, representing typical glucose readings.
* Device ID: A static identifier representing the glucose monitor (e.g., "CGM123").

```
init_db()

def generate_fake_data():
    """Simulate inserting new glucose data every 5 seconds."""
    device_id = "CGM123" 

    while True:
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        glucose_level = round(random.uniform(70, 180), 2)
        
        store_data(timestamp, glucose_level, device_id)
        print(f"Inserted: Timestamp={timestamp}, Glucose Level={glucose_level}, Device ID={device_id}")
        
        time.sleep(180) # 180 seconds aka 3 minutes for actual monitor

if __name__ == "__main__":
    print("Starting data generation...")
    generate_fake_data()
```

## Setting up a Local Database

## Technical Stack

## 