There are many things to consider when designing the front end of an application. In order to understand the Continuous Glucose Monitor (CGM) application, it is necessary to understand the flow, classes, modules, and any libraries used. This will also walk through the User Interface (UI) of the application thus far. 

## Flow of Application
The user will start on a profile screen that displays basic information, including their name, email, and any other important information. They will click on the button to navigate to a screen in which a formula can be entered to convert frequency from the device. The user can skip this part for now or enter a formula. They will be taken to the next screen in which they will be prompted to connect to a device. They can click on the device to connect and be taken to the main screen. The main screen will have a frequency reading displayed at the top, a graph below representing data from within a certain amount of time, and an option on the bottom to disconnect from the device. Once the user disconnects from the device they will stay on the screen that prompts them to connect to a device. There is also a three bar menu option at the top left hand corner where the user can navigate to other screens, once they are connected to the device.
The overall flow:
* Login system
* Page to enter user information
* Optional conversion screen
* Bluetooth connection
* Home screen - with data, graph, and device battery level

![](https://github.com/katiebergstrom/Senior_design/blob/Katie-branch/Blank%20diagram.png)

### Main Page Layout
Since the page the user will be on the most in this application is the main page, it is important to detail what they will see on that page, and how it will be set up. In the top left hand corner there will be a 3 bar menu option where the user can navigate to other screens. On the other side of that the battery percentage of the connected device is displayed. This will be updated as every reading is sent from the device, since the device will send battery level. Below this will be the current glucose level, again updated every 3 minutes. Next to the glucose level there will be an arrow indicating the amount of change since the last reading. If it stays within a certain range an arrow pointing right is shown, if it increases by a certain amount a diagonal arrow pointing upwards is displayed, and if it decreases by a certain amount a diagonal arrow pointing downwards is displayed. Below this the user will see a dropdown menu option to display graphs of different time periods (last 3 hours of data, last 6 hours of data, last 12 hours of data, and last 24 hours of data). Then the chosen graph will be displayed and there is a button at the bottom of the screen to disconnect from the bluetooth device.

![](https://github.com/katiebergstrom/Senior_design/blob/Katie-branch/Blank%20diagram%20(1).png) 

### Graph Functionality
Before describing specific aspects of the graph, it is important to understand the overall page and functions that need to be supported. The graph should be able to read time from the device to display on the x axis. The interval will need to be adjusted based on the time period selected by the user, and time will need to be updated on the graph. The graph needs to be updated continuously as each new reading is taken, with both time and glucose level. It also needs to display different colored areas that represent low, good, and high areas for glucose levels to be in. The y axis representing glucose level should be a fixed interval. Below is a picture of an example graph with randomized data. Since this data is randomized, it is likely a lot more spread out than it would be for a human reading. For now the time is hardcoded starting at 12pm using a function to convert it to a label for the x axis, but this will change to just be the time read from the board. 

![](https://github.com/katiebergstrom/Senior_design/blob/Katie-branch/IMG_4796.jpg)

## React Native Graph Libraries
For the project a big part is displaying different types of graphs. The most important will be the graph that displays the past two hours worth of glucose readings from the device. In order to ensure this graph has all the necessary functionality, it was important to research different react-native graph libraries. The graph will need to be a line chart with x axis as time and y axis as glucose level. The chart needs to be able to change as time moves, since glucose readings will be taken every 3 minutes. It also needs to display different colored areas that represent low, good, and high areas for glucose levels to be in. There are many different graph libraries in react-native. It is necessary to discuss the details of multiple before deciding on what is best suited for our application. 

### React Native Chart Kit
One simple chart library is react-native-chart-kit. This library works with expo and bare React Native apps. It is easy to use but only offers very simple capabilities. It would not be able to display the different colored areas we need to in the future. Since this library is best for apps needing quick, simple chart visualizations without complex customizations, it will not be the best to use for this project. 

### React Native Gifted Charts
Another graph library in React Native I considered was react-native-gifted-charts. This library also seemed well suited for the project requirements. It allows creation of a line plot. This library allows touch interactivity for users, but that does not seem like something needed in our application. This library is “easy-to-use” and offers customization of colors, labels, etc. However, gifted charts has limited flexibility for highly customized charts. It is supposed to be extremely beginner friendly. This library is best suited for visually appealing charts with only basic to moderate customization abilities.

### Victory Native
The original library I used for the basic hardcoded graph was victory-native. This library seems best for apps needing a high level of customization and responsiveness for visualizing data. It offers a line chart format as well which we need. There is a <VictoryArea> component of the victory library that would allow different colored area backgrounds for the chart. There are many customizations that can be added to the line chart as well. It seems this library will be best suitable for the project and offer the necessary capabilities. Upon creating the graph and testing, I also found that it will continuously update as new data points are read from the device, which is exactly what we need. It is able to create a scatter plot connected by a line, so the user can see each data point being read and the recent trend, using `<VictoryScatter>` and `<VictoryLine>`.

## Graph Design
Using Victory Native, there are different components that were used to design the graph to appear as it does above. There is a function `generateRandomData()` which simply generates 40 random data points within a certain range to display on the chart. I won't include the code for that since it is already replaced with reading the data from the board, and will eventually pull it from the database. I will just walk through the different components of Victory Native Library, and how they are used in the graph. There are more components not currently being used but could be considered in the future based on need. 

### VictoryChart
VictoryChart is the main container for rendering a chart. It acts as the parent component for other chart components like axes, lines, and scatter points. In the code it is currently only used to set the domain for the x axis of the chart. This is hardcoded for now, but it may need to change depending on how the data looks from the board. 
```tsx
<VictoryChart domain={{ y: [50, 200] }}>
```

### VictoryLine
VictoryLine is used to draw a continuous line that represents the dataset on the chart. In the code, this is currently used to draw the line connecting the data points. You can simply set the data to be the list of all glucoseData. Depending on how exactly the ranges will be set for high, even, and low glucose levels, I will potentially use this component as well to display the different colored areas. 
```tsx
<VictoryLine
   style={{ data: { stroke: "#c43a31" } }} 
   data={glucoseData}
/>
```

### VictoryScatter
VictoryScatter allows you to plot individual points on the chart. Each point will correspond to a data item from the dataset. In the above chart, these are the points displayed on the line. The points help to visually emphasize each glucose reading, and they can be set the same way as in VictoryLine. The size property controls the point size, and the style property gives the points the same red color as the line.
```tsx
<VictoryScatter
      data={glucoseData}
      size={3}
      style={{ data: { fill: "#c43a31" } }} 
/>
```

### VictoryAxis
VictoryAxis is used to add both an x axis and a y axis in the chart. Then the axes can be used to display tick marks, labels, and custom formats. Since the y axis should represent the glucose rate, this can be set up using VictoryAxis. This component of Victory Native allows you to set the label for the axis, ticks, label for the ticks, and other design components we will need. Then the set up of the x axis is done in a similar way, but instead displays time in the format HH:MM. For now this is done using a function to convert time to the label, but this is hardcoded and will be changed to update with the time read from the board. 
```tsx
<VictoryAxis
    dependentAxis
    label="Glucose Rate (mg/dL)"
    style={{
        axisLabel: { padding: 35 },
        ticks: { stroke: "grey", size: 5 },
        tickLabels: { fontSize: 10 }
     }}
/>
<VictoryAxis
    tickFormat={(x: number) => convertToTimeLabel(x)} 
    label="Time"
    style={{
        axisLabel: { padding: 25 },
        tickLabels: { fontSize: 10 },
    }}
/>
````

## Screen Navigation
This application requires navigation between screens. This is done in React Native by using `@react-navigation`, which provides a straightforward navigation solution. It is able to present navigation patterns for both Android and iOS platforms. In order to understand how the app functions, it is important to understand the setup of navigation in code. 

### App.tsx
`App.tsx` is the main file used in the React Native app setup. It is the entry point of the application, and sets up the navigation structure. App.tsx manages navigation by using the react navigation library. It uses a combination of stack and drawer navigators. The `Drawer.Navigator` creates a side menu that will allow the users to switch between the main screens of the app. Then `Stack.Navigator` is used within each `Drawer.Screen` to manage navigation within the screens. A custom header is used to display a menu icon for opening the drawer and the app name. All navigators are wrapped in a NavigationContainer, which provides context to manage navigation throughout the app. 
Snippet of example: 

```tsx
<NavigationContainer>
  <Drawer.Navigator initialRouteName="Profile">
    <Drawer.Screen name="Profile" component={() => StackWithCustomHeader("Profile", ProfileScreen)} />
    <Drawer.Screen name="Formula" component={() => StackWithCustomHeader("Formula", FormulaScreen)} />
    ... more here
  </Drawer.Navigator>
</NavigationContainer>
```

Here we can see a navigation container is created around a `Drawer.Navigator` which originally routes the code to the Profile screen. Later this will be changed to route to the login screen first. Then we can see all the screens as `Drawer.Screen`, which makes it very easy to add new screens and incorporate into the project. This code continues to include all the screens we want the user to be able to navigate between. 

### Purpose of types.ts
In TypeScript-based React Native projects, the `types.ts` file plays a crucial role in maintaining type safety and consistency throughout the application. It serves as a central location to define shared TypeScript types, interfaces, and type aliases that are used across various components and modules. By putting this information into a single file, types will be consistently applied throughout the app. In this project, the file is used for ensuring data integrity passed between screens. 
Types.ts is set up like this so far: 

```tsx
export type RootStackParamList = {
   Profile: undefined;
   Graph: { heartRateHistory: number[] };
   Bluetooth: undefined;
   CGM: undefined;
   UpdatedGraph: { heartRateHistory: number[] };
   Formula: undefined;
 };
```

The purpose of using `RootStackParamList` being created in types.ts is to define the shape of the navigation parameters for all screens in the app. If it is undefined, then no parameters are required for the screen. If you try to navigate to a screen with incorrect parameters, TypeScript will throw an error. For example, the main screen expects the formula as a String that the user would have previously entered in the Formula screen. Then when you navigate to the main screen, it would be like ``navigation.navigate(CGM, { formula: “y=5x+2” });`` for a simple example. In the future if any other screens need certain data from other screens it can be added to this file. With this RootStackParamList defined, Runtime issues are prevented because if the wrong type is provided to a screen, TypeScript will throw an error. 

### Benefits of this Setup
* Type safety: RootStackParamList ensures all navigation-related operations are strongly typed
* Scalability: Easily add more screens or features without breaking the existing navigation structure (all screens are in the “screens” folder)
* Reusable code: The customHeader creates a consistent user interface and allows for code to easily be reused. The setup of app.tsx also makes it very easy to reuse code with new screens
* Modularity: Each screen/component is self-contained, and navigation responsibilities are well-separated

## Displaying Data Read from Device in Chart - Graph Component
Currently the graph works by taking the 40 most recent readings from the connected device and locally stores them to be displayed. In the future, this should be taking the data from a database with a query, but for now it is important to understand the current functionality. A variable is created to store a list of the data, and a graph component is added to the code to be displayed beneath the read value on the home screen.

### Set up Variable glucoseHistory
In the `useBLE.tsx` file, we need to add the following line in `interface BluetoothLowEnergyApi`:
```tsx
glucoseHistory: { x: number; y: number }[];
```
which is an array of objects where each object has:
* x: Represents the time of the reading (minutes now, but will be actual time later)
* y: Represents the glucose rate reading
This makes it easy to display the data in the graph component. Then
```tsx
const [glucoseHistory, setGlucoseHistory] = useState<{ x: number; y: number }[]>([]);
```
is used in the useBLE.tsx class function to initialize `glucoseHistory` as a state variable, a variable that stores data that can change over time, which we need as more glucose readings come in. Then `setGlucoseHistory` is the setter function that will update glucoseHistory state (this is explained below). At the end of the class glucoseHistory is returned with the rest of the necessary variables. Since the useBLE.tsx file will pull up the CGM.tsx screen, a few lines of code are added in to pass this glucoseHistory list to the graph to use: 
```tsx
{connectedDevice && (
       <View style={styles.graphContainer}>
         <GraphComponent data={glucoseHistory} />
       </View>
     )}
```
### setGlucoseHistory Function
In the `onGlucoseUpdate` function, a function is added:
```tsx
setGlucoseHistory((prev) => {
     const interval = 3; // Assuming a 3-minute interval
     const nextX = prev.length > 0 ? prev[prev.length - 1].x + interval : 0;
      const newDataPoint = { x: nextX, y: +rawData };
      // Ensure always 40 points, shifting x values back if necessary
     const updatedHistory = [...prev, newDataPoint].map((point, index, array) => {
       const offset = array.length > 40 ? array[array.length - 40].x : 0;
       return { ...point, x: point.x - offset };
     });
      return updatedHistory.slice(-40); // Keep only the latest 40 points
   });
```
which updates the glucoseHistory state using its previous value (prev). It sets a time interval between readings to 3 minutes for now, which can be changed or updated as needed. The board is not currently sending data every three minutes, so it is simulated to be so, and keeps 40 points to represent two hours worth of data. Overall this function will add every value read to glucoseHistory, and if it has over 40 points, it will remove the first one. The data point is created by using +rawData as the glucose reading (y-value), and the next time point (x-value). Since this function is a part of `onglucoseRateUpdate` it will be continuously called as each data point is being streamed.

### Graph Component
Inside the “components” folder of the project there is a GraphComponent.tsx file which is used to display the data. It takes in glucoseHistory as data and plots it as a victory native chart. In the future a dropdown menu will be added to display graphs of different time periods, which will be easy to just add more GraphComponents this same way. In the component the following lines are added: 
```tsx
interface GlucoseGraphProps {
 data: { x: number; y: number }[];
}
```
to use the data that was passed in from CGM.tsx. Then to plot it:
```tsx
<VictoryScatter
         style={{ data: { fill: "#c43a31" } }} // Color for the points
         size={4} // Size of each point
         data={data}
       />
```
This is not the entire code for the component but it highlights the key lines. A point is added for each data pair passed through glucoseHistory. Also in the future it may be necessary to display graphs for much longer periods of history, but this code can be reused for the most part with only a few modifications. 

## Additional App Modifications
In the future more additions need to be added to our mobile application. Before I am able to add them, I need to do some research on React-Native and how to include different components.

### Style
In the future the app will need to have better style to each of the pages. Currently the style of each different view is created at the bottom of each screen. StyleSheet.create creates a styles object that holds all the style definitions for each screen. The styles are defined as JavaScript objects where each key corresponds to a class-like name, and the value is an object containing style properties. An advantage of creating style in this way is that centralized styles make the codebase easier to maintain and refactor. A container is created for each object that you can customize and design to display in the best way. For example, you could create a style for a button and a container in which you would define how the button should look. Even though every design is simple for now, it will be easy to change this look in the future without having to change much of the code. I will be able to just go into each style container and modify it that way. React native offers different visual libraries that can be used to keep the app looking similar throughout different screens. 

### Display Different Graphs
For example, a dropdown menu will need to be added to the main screen to display graphs of different time periods. To create a dropdown menu in React-Native, the react-native-picker-select library needs to be installed. This library allows for a customizable dropdown menu in which I can give the option for different time periods. Once a different one is selected, I will be able to display the corresponding graph component. An advantage of this is that I will easily be able to add different time periods as needs change throughout the duration of this project

### Sources
1. https://reactnative.dev/docs/navigation
2. https://commerce.nearform.com/open-source/victory-native/
3. https://gifted-charts.web.app/linechart/#minimal
4. https://www.npmjs.com/package/react-native-chart-kit
