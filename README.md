# Accuracy – CS 104 Robotics Triathlon, Sprint 2

**Course:** CS 104 01 – Introduction to Problem Solving, Monmouth University  
**Robot:** Sphero BOLT (BP-BA5E)  
**Software:** Sphero Edu app (block code)

## The Event

Our robot has to go around the figure eight path 5 times without leaving the path. It starts in a square and has to finish in that same square. When it finishes, it says "I am the winner" and flashes multicolored lights for 5 seconds.

## Our Group (4 Guys 1 Computer)

| Name | Role |
|---|---|
| Asher Burgess | Documentation (design document, GitHub) |
| Matthew Cavihas | Programmer |
| Emmanuel Ime | Tester |
| Kevin Rodriguez | Tester |

## How the Code Works

Four slow rolls at different angles make one lap of the figure eight. A loop block repeats the lap 5 times.

| Step | Block | What it does |
|---|---|---|
| 1 | loop 5 times | Repeats the lap 5 times |
| 2 | roll 10° at 25 speed for 1.7s | Lap part 1 |
| 3 | roll 342° at 30 speed for 2.8s | Lap part 2 |
| 4 | roll 326° at 25 speed for 1.5s | Lap part 3 |
| 5 | roll 26° at 25 speed for 3.4s | Lap part 4, back to the start |
| 6 | stop | Stops in the start square |
| 7 | speak "I am the winner" | Finish |
| 8 | main LED colors for 5 seconds | Finish lights |

## How to Run It

Place the robot in the start square, tap **Aim** in Sphero Edu and point the blue tail light toward you so 0° points along the start of the path, then tap **Start**.

## Files

| File | Description |
|---|---|
| Sprint2_Accuracy_Design_Document.docx | System Design Document |
| Accuracy_Flowchart.drawio / .png | Flowchart made in draw.io |
| Accuracy_Gantt.png | Gantt chart |
