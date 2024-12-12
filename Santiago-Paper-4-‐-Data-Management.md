# Santiago Paper 4 - Data Management 

## Introduction 

Continuous glucose monitoring (CGM) systems provide real-time insights into blood glucose levels. Aiming to improve on past methods such as the periodic fingerprick measurements, CGMs offer a continuous stream of data allowing for proactive decisions to be made. One important component of CGMs is the efficient collection and analysis of glucose data, which supports their ability to provide insights and hopefully improve health outcomes. Effective data collection and analysis ensures that this valuable information is accurately captured and stored for both immediate use and long-term analysis. Due to the project's time span, we are concerned with data being stored for around a week. 

## Goals and Objectives 
* Design a robust system for managing continuous glucose data
* Ensure that data is stored locally on the device, with offline capabilities
* Design APIs that support data insertion, querying, and updating
* Integrate SQLite as the primary local database for storage in a React Native environment



## Data Management in Other Applications
There are many different health and wellness trackers for example Fitbit which uses sensors to capture data. Looking further into how they implement the capture and storage of their data, one can see that they store data locally for a short period. Data like steps, heart rate, etc. are stored in and then periodically synced to their mobile app via Bluetooth, which then uploads it to the cloud. The mobile app itself stores recently synced data in a local lightweight system like SQLite. For long-term storage, cloud-based storage is used due to its scalability and other factors. 

### Local vs Cloud Storage
For this project, local storage seemed like the best option for multiple reasons. Local storages offer offline availability, due to the uninterrupted access to their data, especially if there is a case where an internet connection is unstable or unreachable altogether. Cost efficiency, cloud storage has recurring costs associated with using cloud services. Furthermore, immediate access to data without relying on internet speeds ensures a better overall user experience. 


## SQLite Database
SQLite is a lightweight, serverless database management system. Because it is serverless, it is highly suitable for local data storage in mobile apps. SQLite stores data in a single file on the device for fast and efficient data retrieval and management. One advantage of using SQLite is the offline functionality which is crucial for CGM apps. When connecting to the React native app certain libraries will have to be used so they can communicate with each other properly.  

## System Architecture
The data management layer will interact with the UI components of the app, perform database operations, and expose necessary data to the front end through the use of APIs. 
1. Data Collection Layer: Interaction with the CGM device, where glucose readings are provided and then sent to the database for storage.
2. Local Storage Layer: Using SQLite, we will store the data locally on the device
3. API Layer: This will expose various functions for inserting, querying, updating, and deleting data

## Data Schema and Modeling
Data modeling involves identifying the key data entries which in this case are: 
* Glucose Readings: Blood glucose levels measured by CGM
* Users: Individuals who use the CGM and have access to their glucose data
* Devices: The CGM itself that collects and transmits data

### Schema Design - Tables

Glucose Readings
| Column Name | Data Type | Description |            
| --- | --- | --- |
| id | INTEGER | Primary key |
| timestamp | TEXT | date and time |
| glucose_level | REAL | Glucose level |
| status | TEXT | Glucose reading status |


Users
| Column Name | Data Type | Description |            
| --- | --- | --- |
| user_id | INTEGER | Primary key |
| name | TEXT | User's name |
| age | INTEGER | User's age |
| weight | REAL | User's weight |

Device Information
| Column Name | Data Type | Description |            
| --- | --- | --- |
| id | INTEGER | Primary key |
| type | TEXT | User's name |
| last_calibration_date | INTEGER | date last calibrated |

This schema allows for scalable management of glucose readings and user data. 
## Query Functions

Query functions allow for interaction and manipulation of data stored in a database. By using query functions, applications can efficiently request and manage data from a database based on specific metrics. These functions lay the foundation for smooth and optimized communication between the app and the database. Query functions 

1. Insert Glucose Reading

``` javascript
const insertGlucoseReading = (userId, timestamp, glucoseLevel) => {
  const query = `
    INSERT INTO glucose_readings (user_id, timestamp, glucose_level) 
    VALUES (?, ?, ?)
  `;
  return db.executeSql(query, [userId, timestamp, glucoseLevel]);
};
```
This function inserts a new glucose reading record with a specific user ID, timestamp, and glucose level. This function would be called whenever a new reading is received.

2. Retrieve Latest Glucose Reading

 ``` javascript
const getLatestGlucoseReading = (userId) => {
  const query = `
    SELECT * FROM glucose_readings 
    WHERE user_id = ? 
    ORDER BY timestamp DESC 
    LIMIT 1;
  `;
  return db.executeSql(query, [userId]);
};
```

This function fetches the latest glucose reading, ordered by the timestamp in descending order. 

3. Retrieve Readings Within a Time Range

```javascript
const getReadingsInRange = (userId, startDate, endDate) => {
  const query = `
    SELECT * FROM glucose_readings 
    WHERE user_id = ? AND timestamp BETWEEN ? AND ? 
    ORDER BY timestamp ASC;
  `;
  return db.executeSql(query, [userId, startDate, endDate]);
};
```
Fetches all glucose readings within a specified time range. 

4. Retrieve Daily Averages
```javascript
const getDailyAverages = (userId, startDate, endDate) => {
  const query = `
    SELECT DATE(timestamp) as date, AVG(glucose_level) as average_glucose 
    FROM glucose_readings 
    WHERE user_id = ? AND timestamp BETWEEN ? AND ? 
    GROUP BY DATE(timestamp) 
    ORDER BY date ASC;
  `;
  return db.executeSql(query, [userId, startDate, endDate]);
};
```
Calculates the average glucose level for each day 

## Data Backup and Recovery

Data backup and recovery are essential components of any data management strategy. In data collection, we must have a fail-safe in case of device failure or any software glitches that may occur. It is crucial to properly store, manage, and retain data especially when a person's health is of concern. 

### Full vs Incremental Backup
A `full backup` is a complete copy of all data files. A full backup copies every file and folder, whether or not they have changed since the last backup. 
   
Pros: 
* Fast and easy to restore data in case of failure.
* Provides a complete backup of all data.

Cons:
* Requires a large amount of storage space.
* Can become both time-consuming and resource-intensive

An `incremental backup` identifies which files have changed since the last backup and only backs up those files.

Pros:
* Requires less storage space than full backups.
* Faster and more efficient than full backups.

Cons: 
* Can be more complex to restore full data in case of failure.
* Requires a full backup to be performed periodically to ensure complete data recovery. 



    
  
```python



cursor.execute('''
    CREATE TABLE IF NOT EXISTS backup_metadata (
        id INTEGER PRIMARY KEY,
        last_backup_timestamp INTEGER
    )
''')


def get_last_backup_timestamp():
    cursor.execute('SELECT last_backup_timestamp FROM backup_metadata ORDER BY id DESC LIMIT 1')
    row = cursor.fetchone()
    if row:
        return row[0]
    else:
        return None

def update_last_backup_timestamp(timestamp):
    cursor.execute('INSERT INTO backup_metadata (last_backup_timestamp) VALUES (?)', (timestamp,))
    conn.commit()

def create_incremental_backup():
    # Get the last backup timestamp
    last_backup_timestamp = get_last_backup_timestamp()
    
    backup_glucose_data = f'backup_{datetime.datetime.now().strftime("%Y-%m-%d_%H-%M-%S")}.db'
    
    with open(backup_glucose_data, 'wb') as backup_file:
        # Backup only data that has changed since the last backup
        if last_backup_timestamp:
            cursor.execute('SELECT * FROM data WHERE timestamp > ?', (last_backup_timestamp,))
        else:
            cursor.execute('SELECT * FROM data')
        
        rows = cursor.fetchall()
        for row in rows:
            backup_file.write(row.encode('utf-8'))
    
    update_last_backup_timestamp(int(datetime.datetime.now().timestamp()))
    
    print(f'Incremental backup created: {backup_file_name}')

schedule.every(1).hours.do(create_incremental_backup)

while True:
    schedule.run_pending()
    time.sleep(1)
```
A table named `backup_metadata` is created with two columns for a primary key and an integer that represents the timestamp of the last backup. The `get_last_backup_timestamp` function retrieves the last backup timestamp from the table. While the `update_last_backup_timestamp` function updates the last backup timestamp in the table. The `create_incremental_backup` function creates an incremental backup of the database. First, it gets the last backup timestamp and then creates a backup file name based on the current date and time. Finally, it updates the last backup timestamp. The schedule library is used to initiate the backup and is set to run every 3 hours. This backup can be set to run in any time interval but it makes sense to change the interval depending on how often the monitor is outputting data. 

```python
def create_full_backup():
    backup_full_data = f'full_backup_{datetime.datetime.now().strftime("%Y-%m-%d_%H-%M-%S")}.db'
    
    shutil.copyfile('glucose_data.db', backup_full_data)
    
    update_last_full_backup_timestamp(int(datetime.datetime.now().timestamp()))
    
    print(f'Full backup created: {backup_file_name}')


schedule.every().week.do(create_full_backup)
```
Since incremental backups are mainly used for backing up changes in data it is good to also periodically create full backups. Similar to how our mobile phones will back up our apps and information in the cloud every day. Due to already using incremental backups the full backup will only be initialized every week in case of an emergency like data deletion. 

## Integrating SQLite with React Native App
### Setting up SQLite in the App
The integration starts by using a library `react-native-sqlite-storage` which provides an API for creating, querying, updating, and deleting data in SQLite databases. It supports both IOS and Android platforms and provides a method to manage SQLite databases. Tables are then created to ensure the database structure matches the planned schema. 
### APIs 
Set APIs are used to interact with SQLite, which helps with efficient data management. These APIs will allow for the app's components to perform operations like storing, retrieving, updating, and deleting data. 
1. Save Glucose Reading API
- Functionality: Inserts a glucose reading into the readings table
- Implementation: The API receives the glucose level, timestamp, and ID, formats an INSERT SQL query, and performs it with the executeSql method.
```javascript
const saveReading = (timestamp, glucoseLevel, sensorId) => {
  db.transaction(tx => {
    tx.executeSql(
      'INSERT INTO Readings (timestamp, glucose_level, sensor_id) VALUES (?, ?, ?)',
      [timestamp, glucoseLevel, sensorId],
      () => console.log('Reading saved'),
      (error) => console.error('Error saving reading', error)
    );
  });
};
```
2. Retrieve Glucose Readings API
- Functionality: Fetches a list of glucose readings for a given date range
- Implementation: The API creates a SELECT query with WHERE conditions based on the given date range. The result will return an array of readings to the app
```javascript
const getReadings = (startDate, endDate) => {
  db.transaction(tx => {
    tx.executeSql(
      'SELECT * FROM Readings WHERE timestamp BETWEEN ? AND ?',
      [startDate, endDate],
      (_, results) => {
        const readings = [];
        for (let i = 0; i < results.rows.length; i++) {
          readings.push(results.rows.item(i));
        }
        console.log('Readings fetched:', readings);
      },
      (error) => console.error('Error fetching readings', error)
    );
  });
};
```
## Limitations

### Device Dependency
Data stored in SQLite is tied to the device it resides on. If a user were to lose that device or uninstall the app, all the stored data would be lost unless another sort of backup mechanism was introduced. 

### Cross-Platform Challenges
The `react-native-sqlite-storage` library provides simple integration but may also come up with platform-specific issues. For example, the way Android and IOS handle file systems or permissions could require platform-specific code.

### Limited Scalability and Synchronization
Since SQLite is serverless it lacks the scalability that server-based systems provide. If the dataset substantially grows the performance overall might suffer. Furthermore, since it is a local database and does not have data synchronization with a cloud server or other devices the data would only be accessible through that one connected device. For example, users may want to access their data on multiple devices like their tablet instead of their phone. 

## Future Improvements
As we progress through the project many potential enhancements could be considered, particularly the addition of a hybrid data storage system that integrates some cloud-based features. Introducing cloud storage and synchronization would address certain restrictions of the current local-only implementation and provide users with even more capabilities. A hybrid system would allow for a better data backup and recovery method, making sure a user does not lose all their data if something were to happen to their device. Moreover, it would make room for multi-device synchronization, letting users access their information across all their devices. Another important aspect to look at with data is its retention. Storage will inevitably run out if it is kept locally, therefore implementing a feature to store old data or move it to cloud storage would optimize local storage usage. Instead of having to delete old records due to keeping the storage less occupied, they could be saved on the cloud alternatively. Data security should also be added by data encryption due to the data being health-related. These improvements have to be discussed as a team as they would change how other components of the project work and cloud-based systems usually require pay-to-use. 