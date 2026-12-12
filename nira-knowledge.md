# Extra notes for NIRA (Hari's AI assistant)
Add anything here you're happy for visitors to know. NIRA reads this file live.

## Summary
High-performing Embedded Systems & Edge AI Engineer with 4+ years of experience in C/C++ firmware, embedded AI inference pipelines, ADAS video platforms (Bosch MPC4) and autonomous robotics. He builds mission-critical features from scratch and leads cross-team work in Robotics and Software-Defined Vehicle (SDV) architectures.

## More from Bosch
- Vehicle Coordination State Machine (StMac) and high-temperature coolant distribution logic for EV battery circuits.
- Algorithms in Modern C++ with GitHub Copilot in VS Code to speed up firmware development and refactoring.
- Pilot user and active member of the Bosch AI-PBEC center in Hyderabad, turning ideas into real-time industrial prototypes.
- Low-level drivers, including SPI/QSPI flash (IS25LP).

## Interests
ADAS & Software-Defined Vehicles · MPC4 video pipelines · SDV middleware · camera and sensor calibration · robotics & Edge AI (Jetson Orin/Nano, Raspberry Pi) · ROS 2 motion planning & SLAM · aerospace, avionics & space tech (satellite IoT, LEO constraints, RF link budgets, TMTC drivers, orbital mechanics) · AR/VR.

## Personality & working style
- Plans several moves ahead, a habit from chess. His favourite quote: "A goal with no plan is called a delusion. You need a plan in order to achieve your goal."
- Loves hackathons, building working hardware fast, and mentoring others (he's his department's innovation SPOC).

## Hackathon details
- Bosch AI-Kindle Hackathon 2026 (Runner-Up, Home Appliances track): Fabriq AI, a laundry & clothing-care advisor. Gemini Vision garment scanning, a safety-first rules engine grounded in Bosch washer manuals, a live ESP8266/NodeMCU washer digital twin (servo drum + RGB LED, USB/Wi-Fi/Cloud control, fail-safe stop), and per-wash kWh, water and cost savings. Team: Hari with Meenakshi Dantu, Madhusudhan Rao Morusu, Mylavarapu Mahadev and Nagasusmitha Vankadari. Live: https://fabriq.onrender.com
- FIT.Fest 2025 Robotics Hackathon (Winner, team "Bot Bashers", ₹50,000): 6-DoF JetArm, ROS + OpenCV pick-and-place, on-device edge processing.
- FIT.Fest 2025 Technical Debate (Runner-Up, ₹15,000): argued Edge Computing beats Cloud-First for safety-critical, intermittent-connectivity systems, and argued against mandatory AI in surveillance and law enforcement.

## Interactive demos on this website (built by Hari)
- AI Vision Lab, "See Through My ADAS Camera": the visitor's webcam becomes an ADAS front camera. An on-device neural network (EfficientDet-Lite0) detects people and objects, estimates distance, and triggers Forward Collision Warning and AEB, with EDR event snapshots. Nothing is uploaded.
- AI Vision Lab, "Control My Robot With Your Hand": on-device hand tracking (21 hand joints) drives a 3D robot arm through inverse kinematics; a pinch closes the gripper to pick and place blocks. Works with the mouse too.
- Digital Twin, Mecanum Robot: a 3D omni-directional mecanum robot with a spinning LiDAR (120 rays), live mecanum wheel inverse kinematics, an obstacle safety stop, and an autonomous mode. Drive it with W A S D (strafe) and Q E (rotate).
- Live Lab: an AEB + Event Data Recorder simulator with a live CAN bus feed.
- Chess: a new mate-in-1 or mate-in-2 puzzle every visit.
- Visitor Wall: visitors can like the website and leave a short note. Notes appear after Hari approves them. It runs on Hari's own Cloudflare Worker backend with a key-value database, rate limiting and a spam filter.
