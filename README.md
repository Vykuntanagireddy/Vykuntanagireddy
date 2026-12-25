<!-- Header Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,40:1E1B4B,75:4C1D95,100:0284C7&height=200&section=header&text=Sandireddy%20Vykunta%20Nagireddy&fontSize=34&fontColor=F8FAFC&animation=fadeIn&fontAlignY=38&desc=Embedded%20Systems%20%7C%20c/(c++)%20programming%20%7C%20Firmware&descAlignY=58&descSize=16" width="100%" />
</p>

<!-- Typing SVG -->
<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=18&pause=1000&color=38BDF8&center=true&vCenter=true&width=600&lines=Embedded+Systems+%26+Firmware+Engineer;ARM7+LPC2129+%7C+STM32+%7C+ESP32+%7C+KiCad;Open+to+Embedded+Engineer+Roles" alt="Typing SVG" />
</p>

<!-- Profile Badges -->
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Vykuntanagireddy&color=6366F1&style=for-the-badge" alt="Profile Views" />
  <img src="https://img.shields.io/badge/Chennai%2C%20Tamil%20Nadu-India-8B5CF6?style=for-the-badge" alt="Location" />
  <img src="https://img.shields.io/badge/Open%20To-Embedded%20Roles-0EA5E9?style=for-the-badge" alt="Status" />
</p>

---

## 👨‍💻 About Me

```c
#include <stdio.h>

struct Engineer {
    const char *name;
    const char *degree;
    const char *focus[3];
    const char *goal;
};

int main(void) {
    struct Engineer nagi = {
        .name   = "Sandireddy Vykunta Nagireddy",
        .degree = "B.E. ECE, Sathyabama Institute of Science and Technology (CGPA 7.2/10)",
        .focus  = {"Embedded Systems", "PCB Design", "Hardware Prototyping"},
        .goal   = "Embedded Engineer role"
    };

    printf("Hello, I'm %s!\n", nagi.name);
    return 0;
}
```

Final-year Electronics and Communication Engineering student with hands-on experience in Embedded Systems, PCB design, and hardware prototyping. Seeking an **Embedded Engineer** role where I can contribute to firmware development and embedded solutions while enhancing my technical skills.

---

## 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/Embedded%20C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="Embedded C" />
  <img src="https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" alt="STM32" />
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32" />
  <img src="https://img.shields.io/badge/Nordic%20nRF5340-00A9CE?style=for-the-badge&logo=nordicsemiconductor&logoColor=white" alt="Nordic nRF5340" />
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino" />
  <img src="https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/QNX%20RTOS-000000?style=for-the-badge&logo=blackberry&logoColor=white" alt="QNX" />
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code" />
</p>

| Area | Skills |
| :--- | :--- |
| **Programming Languages** | Embedded C, C |
| **RTOS & OS** | FreeRTOS, QNX, Linux, Windows |
| **Microcontrollers & Protocols** | Nordic nRF5340, STM32, ESP32, Arduino Uno, I2C, SPI, UART |
| **Tools & Technologies** | KiCad, Cadence, STM32CubeIDE, VS Code, Arduino IDE |

---

## 🚀 Projects

<table>
<tr>
<td width="50%" valign="top">

### ☀️ Dual-Axis Solar Energy Harvester
LDR-feedback solar tracker built on **STM32** in C to continuously align solar panels with peak sunlight.
- Reads dual-axis light intensity via LDR sensors
- Drives servo motors for real-time panel alignment
- Improves energy yield over static panel mounting

`STM32` `C` `LDR Sensors` `Servo Motors`

</td>
<td width="50%" valign="top">

### 🌬️ Clima Fan — Temperature-Controlled Fan
Automatic **PWM** fan speed controller built on **Arduino** in C for hands-free thermal regulation.
- Interfaces **DHT11** and **LM35** temperature sensors
- Continuously adjusts motor speed via PWM output
- Eliminates manual fan speed adjustments

`Arduino` `C` `PWM` `DHT11` `LM35`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 👃 INOSE — Electronic Nose (VIP Program)
Real-time VOC gas detection system built on **ESP32** using a **FreeRTOS** multi-task architecture.

```mermaid
graph LR
    A[MQ-Series & VOC Sensors] --> B[ESP32 Sampling Task]
    B -->|FreeRTOS Queue| C[Data Logging Task]
    C --> D[Real-Time VOC Analysis]
```

- Uses a dedicated sensor sampling task and data logging task communicating via FreeRTOS queues
- Integrates MQ-series and VOC gas sensors over **I2C** and **SPI**

`ESP32` `Embedded C` `FreeRTOS` `MQ-Series` `I2C` `SPI`

</td>
</tr>
</table>

---

## 💼 Experience & Internships

```mermaid
timeline
    title Experience & Leadership Journey
    Mar 2025 - Oct 2025 : Member & Executive Council Member
                        : ISTE Student Chapter Sathyabama
                        : Member (Mar - Jul 2025) & Executive Council Member (Jul - Oct 2025)
    Jul 2025 - Oct 2025 : Embedded Intern
                        : H.E.A.R Pvt. Ltd.
                        : KiCad schematics, PCB footprints & embedded devices
    Aug 2025 - Apr 2026 : Embedded Member
                        : Vertically Integrated Projects, Sathyabama University
                        : KiCad hardware design & interdisciplinary research
    Jun 2026 - Present  : Embedded Systems Intern (On-site)
                        : Vector India Pvt. Ltd.
                        : C programming & Linux
    Jun 2026 - Present  : STX Team Lead & Embedded Engineer
                        : V2V Tech (Vision To Value Technologies)
                        : R&D firmware & hardware architecture for CLX Smart Dustbin (Jun - Dec 2026)
```

---

## 🎓 Education

| Qualification | Institution | Score |
| :--- | :--- | :--- |
| B.E. Electronics & Communication Engineering (Expected March 2027) | Sathyabama Institute of Science and Technology, Chennai | CGPA 7.2/10 |
| 12th Class (MPC), BIEAP (April 2023) | Sri Chaitanya Junior College, Guntur, Andhra Pradesh | 76.0% |
| 10th Class (SSC), BSEAP (March 2021) | ZPHS Komerapudi, Andhra Pradesh | 88.0% |

---

## 📜 Certifications & Hackathons

- 🥇 **Embedded Programming for Advanced Hearing Aid** — H.E.A.R Research Pvt. Ltd. (2025)
- 🥇 **Microsensors & Nanosensors** — NPTEL, IIT Guwahati (2025)
- 🥇 **Embedded Systems for Beginners** — NIELIT Calicut (2025)
- 🥇 **2025 Spring SDR Hackathon Participant** — LUT University, Finland

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Vykuntanagireddy&show_icons=true&theme=tokyonight" height="165" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Vykuntanagireddy&layout=compact&theme=tokyonight" height="165" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Vykuntanagireddy&theme=tokyonight" alt="GitHub streak" />
</p>

---

## 🐍 Contribution Snake

<p align="center">
  <img src="https://raw.githubusercontent.com/Vykuntanagireddy/Vykuntanagireddy/output/github-contribution-grid-snake.svg" alt="snake animation" />
</p>

---

## 📫 Let's Connect

<p align="center">
  <a href="mailto:svykuntanagireddy@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/vykunta-nagireddy-sandireddy-98b84b21a/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=15&pause=1000&color=38BDF8&center=true&vCenter=true&width=500&lines=Thanks+for+visiting+my+profile!;Let's+build+something+awesome+together!" alt="footer typing" />
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284C7,25:4C1D95,60:1E1B4B,100:0D1117&height=110&section=footer" width="100%" alt="footer" />
</p>
