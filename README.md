# AI-Powered Waste Segregation

**DTAI Group Project – Group 1**  
**JK Lakshmipat University**

[![Live Dashboard](https://img.shields.io/badge/Live-Dashboard-brightgreen)](https://rishindiwan.github.io/Dtai-Waste-segregation/)

## 1. Project Overview

AI-Powered Waste Segregation is a proposed smart waste management system designed to automatically classify waste into two categories: wet waste and dry waste.

The proposed system combines camera-based AI image classification, a moisture sensor, a servo-operated sorting mechanism and ultrasonic sensors for bin fill-level monitoring.

The project aims to reduce manual waste segregation and encourage better waste management practices.

## 2. Problem Statement

Mixing wet and dry waste at the point of disposal can contaminate recyclable materials and increase the need for manual sorting.

Our project explores an automated solution that identifies waste, directs it to the appropriate bin and monitors bin capacity.

## 3. Project Objectives

- Classify waste into wet and dry categories.
- Use a moisture sensor to cross-check AI predictions.
- Explore deployment using affordable ESP32-CAM hardware.
- Monitor bin fill levels remotely.
- Generate alerts when bins approach capacity.
- Follow a privacy-conscious approach that avoids retaining waste images.

## 4. Proposed System Architecture

The proposed system follows this workflow:

1. **Image Capture:** ESP32-CAM captures an image of the waste item.
2. **AI Classification:** A MobileNet-based CNN predicts whether the waste is wet or dry.
3. **Moisture Detection:** A moisture sensor provides a secondary check.
4. **Decision Engine:** The AI and moisture readings are combined.
5. **Automatic Sorting:** A servo motor moves the sorting tray towards the selected bin.
6. **Fill-Level Monitoring:** Ultrasonic sensors estimate the fill level of both bins.
7. **Dashboard Monitoring:** Sensor readings are intended to be transmitted over Wi-Fi for remote monitoring.

## 5. AI Classification Logic

The proposed model uses transfer learning with a pretrained MobileNet-family model.

The system follows these decision rules:

- If AI and moisture readings agree, use their shared result.
- If they disagree and AI confidence is at least 80%, use the AI prediction.
- If they disagree and AI confidence is below 80%, use the moisture-sensor result.

An earlier MobileNetV2 computer trial is reported to have achieved 92% wet/dry classification accuracy. This is not verified accuracy for the smaller ESP32-CAM implementation.

## 6. Hardware Requirements

| Component | Estimated Cost |
|---|---:|
| ESP32-CAM + programmer | ₹850 |
| IR obstacle sensor | ₹60 |
| Moisture sensor | ₹100 |
| Servo motor | ₹250 |
| Two ultrasonic sensors | ₹150 |
| 5V 2A power supply | ₹300 |
| Wires and breadboard | ₹150 |
| Bins / frame | ₹600 |
| Extras / spares | ₹340 |
| **Estimated Total** | **₹2,800** |

*Costs are estimates from the project presentation and should be verified against actual purchase receipts.*

## 7. Dashboard Prototype

The project includes an interactive browser-based dashboard.

### Dashboard Features

- Wet and dry bin fill-level monitoring.
- Interactive waste classification demonstration.
- AI confidence controls.
- Moisture sensor simulation.
- Servo sorting simulation.
- Ultrasonic fill-level controls.
- Alerts when bin capacity reaches 80%.
- Simulated Wi-Fi connectivity.
- Waste sorting activity history.

### Live Dashboard

**[Open the AI Waste Segregation Dashboard](https://rishindiwan.github.io/Dtai-Waste-segregation/)**

> Note: The current dashboard is a front-end simulation. It is not connected to physical ESP32 hardware, sensors, motors or a live cloud service.

## 8. Technologies and Components

**Planned technologies:**
- Artificial Intelligence
- Convolutional Neural Networks (CNN)
- MobileNet / MobileNetV2
- ESP32-CAM
- HTML
- CSS
- JavaScript
- Wi-Fi-based monitoring

**Hardware components:**
- Camera module
- Moisture sensor
- Ultrasonic sensors
- Servo motor
- IR obstacle sensor

## 9. Project Documentation

The following documents are included in this repository:

- [Project Report](AI_Waste_Segregation_Report_updated.pdf)
- [Project Synopsis](AI_Waste_Segregation_Synopsis_DTAI.pdf)
- [Prior Art Analysis](Waste_Segregation_Prior_Art_Analysis.pdf)
- [Project Presentation](project-presentation.pptx)

## 10. Current Development Status

The browser-based dashboard prototype is available for demonstration.

The smaller ESP32-CAM model and complete physical prototype are still in progress.

Further testing is required for:
- ESP32-CAM classification accuracy.
- Correct-bin sorting rate.
- Sorting time.
- Performance under different lighting conditions.
- Dirty or partially covered waste items.
- Mechanical jams and false triggers.
- End-to-end dashboard alerts.

## 11. Limitations

- Current classification scope is limited to wet and dry waste.
- ESP32-CAM model accuracy has not yet been verified.
- Lighting and dirty or occluded items may affect classification.
- Moisture sensing provides only a limited physical measurement.
- The proposed monitoring system depends on power and Wi-Fi.
- Dashboard values are currently simulated.

## 12. Future Scope

- Collect a larger campus-specific waste image dataset.
- Optimize and validate a lightweight AI model for ESP32-CAM.
- Introduce additional waste categories.
- Integrate physical sensors and sorting mechanisms.
- Connect live sensor readings to a cloud dashboard.
- Implement mobile notifications.
- Improve power resilience.
- Conduct campus-level testing and evaluation.

## 13. Team Information

**Project:** AI-Powered Waste Segregation  
**Group:** DTAI Group 1  
**Institution:** JK Lakshmipat University

Team member names and individual contributions can be added here.

## 14. Conclusion

The AI-Powered Waste Segregation project presents a proposed low-cost smart bin combining image classification, moisture sensing, automatic sorting and bin fill-level monitoring.

The current dashboard prototype demonstrates the intended system workflow and decision logic. The next major milestone is integrating and validating the physical prototype.

---

**Repository:** [Dtai-Waste-segregation](https://github.com/rishindiwan/Dtai-Waste-segregation)  
**Live Project:** [Open Dashboard](https://rishindiwan.github.io/Dtai-Waste-segregation/)

## Project Team

**DTAI Group Project – Group 1**  
**JK Lakshmipat University**

| S. No. | Name |
|---|---|
| 1 | Rishin Diwan |
| 2 | Tanish Khandelwal |
| 3 | Paridhi Gupta |
| 4 | Bhavishya Gupta |

**Faculty Mentor:** Devika Arunadevi Tiwari

**Contribution:** All team members contributed collaboratively to project research, planning, development, documentation and presentation.

For detailed team information, see [TEAM.md](TEAM.md).
