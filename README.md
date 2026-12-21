# Accuracy – CS 104 Robotics Triathlon, Sprint 2

**Course:** CS 104 01 – Introduction to Problem Solving, Monmouth University  
**Robot:** Sphero BOLT (BP-BA5E)  
**Software:** Sphero Edu app (block code)

## The Event

Our robot has to drive through a maze made of blue tape on the floor. It starts on the yellow square facing the way the arrow points, and it has to get to the X at the end without crossing any of the tape lines.

## Our Group (4 Guys 1 Computer)

| Name | Role |
|---|---|
| Asher Burgess | Documentation (design document, GitHub) |
| Matthew Cavihas | Programmer |
| Emmanuel Ime | Tester |
| Kevin Rodriguez | Tester |

## How the Code Works

Four slow rolls at different angles follow the lanes of the maze to the X. The low speeds (25 and 30) keep the robot in the narrow lanes.

| Step | Block | What it does |
|---|---|---|
| 1 | roll 10° at 25 speed for 1.7s | First lane, a little right |
| 2 | roll 342° at 30 speed for 2.8s | Angle left through the narrow part |
| 3 | roll 326° at 25 speed for 1.5s | Keep going left |
| 4 | roll 26° at 25 speed for 3.4s | Angle right to the X |

## How to Run It

Place the robot on the yellow start square, tap **Aim** in Sphero Edu and point the blue tail light toward you so 0° points the way the tape arrow points, then tap **Start**.

## Test Run (12/21/26)

Stayed inside the maze the whole run and ended near the X. Video: `Accuracy_Run_Video.mp4`. Sensor data: `Accuracy_Sensor_Data.png`.

## Files

| File | Description |
|---|---|
| Sprint2_Accuracy_Design_Document.docx | System Design Document |
| Accuracy_Flowchart.drawio / .png | Flowchart made in draw.io |
| Accuracy_Gantt.png | Gantt chart |
| Accuracy_Sensor_Data.png | Live Sensor Data from our test run |
| Accuracy_Run_Video.mp4 | Video of our test run |
