## Introduction

## How Other Apps Collect and Store Data

## Simulating Glucose Data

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