<a href="https://ravindu-kuruppuarachchi.github.io">
  <img src="assets/banner.png" width="100%" alt="Ravindu Kuruppuarachchi. Robotics, computer vision and machine learning.">
</a>

<br>

I’m a final year Electronic and Telecommunication Engineering student at the University of Moratuwa, Sri Lanka. I build systems that help robots understand the world around them and act in it.

**[Portfolio](https://ravindu-kuruppuarachchi.github.io)** &nbsp;·&nbsp; **[CV](https://ravindu-kuruppuarachchi.github.io/Ravindu_Kuruppuarachchi_CV.pdf)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/ravindu-rashmika)** &nbsp;·&nbsp; **[Medium](https://medium.com/@ravindukrashmika)** &nbsp;·&nbsp; **[Email](mailto:ravindukrashmika@gmail.com)**

## Current research

### [Scene Graph-Based Navigation with Dynamic Sensing](https://ravindu-kuruppuarachchi.github.io/projects/scene-graph-navigation/)

A four-legged robot builds a 3D graph of the objects around it from a single colour camera, keeps that graph current as the room changes, and uses it to follow plain commands. This is my final year research project, in a team of four.

<a href="https://ravindu-kuruppuarachchi.github.io/projects/scene-graph-navigation/">
  <img src="assets/robot-demo.gif" width="100%" alt="A simulated Unitree Go2 robot follows the command “go to the stool”. Left: the view from its camera. Right: a map with the planned and actual paths.">
</a>

<sub>The command is “go to the stool”. Unitree Go2 in Isaac Sim, sped up.</sub>

`ROS 2` `Isaac Sim` `PyTorch` `DROID-SLAM` `Depth Anything V3` `Mask2Former` &nbsp; [Code](https://github.com/Scene-Graph-Navigation-Dynamic-Sensing/Scene-Graph-Navigation-with-Dynamic-Sensing)

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ravindu-kuruppuarachchi.github.io/projects/autonomous-mobile-robot/"><img src="assets/mobile-robot.jpg" width="100%" alt="A low, angular mobile robot with blue lights underneath"></a>
      <h3>Autonomous Mobile Robot</h3>
      <p>An indoor robot that maps its surroundings with a LiDAR, plans a path and drives itself. In a team of ten, I built the web interface and an ICP scan-alignment implementation.</p>
      <p><sub>C++, React, TypeScript, MQTT, Jetson Nano</sub></p>
      <p><a href="https://ravindu-kuruppuarachchi.github.io/projects/autonomous-mobile-robot/">Details</a> · <a href="https://github.com/Ravindu-Kuruppuarachchi/AMR-ICP_Algorithm">ICP code</a> · <a href="https://github.com/AMR-Vanguard">Team</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://ravindu-kuruppuarachchi.github.io/projects/parameter-efficient-finetuning/"><img src="assets/fine-tuning.jpg" width="100%" alt="Bar chart: tool-calling tasks completed rose from 46% to 88% after LoRA fine-tuning"></a>
      <h3>Parameter-Efficient Fine-Tuning</h3>
      <p>Taught a 0.5B language model to call tools with LoRA, raising completed tasks from 46% to 88%. The joint study also tests whether DoRA’s claims hold for vision-language models.</p>
      <p><sub>PyTorch, Transformers, PEFT, LoRA, DoRA</sub></p>
      <p><a href="https://ravindu-kuruppuarachchi.github.io/projects/parameter-efficient-finetuning/">Details</a> · <a href="https://github.com/Ravindu-Kuruppuarachchi/parameter-efficient-finetuning">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ravindu-kuruppuarachchi.github.io/projects/aircraft-tracking/"><img src="assets/aircraft-tracking.jpg" width="100%" alt="3D plot of an aircraft’s path, the radar measurements and the filter’s estimate"></a>
      <h3>3D Aircraft Tracking</h3>
      <p>An extended Kalman filter that estimates an aircraft’s position and velocity from radar. It cuts position error by 54–78% in simulation and keeps tracking through a radar outage.</p>
      <p><sub>MATLAB, state estimation</sub></p>
      <p><a href="https://ravindu-kuruppuarachchi.github.io/projects/aircraft-tracking/">Details</a> · <a href="https://github.com/Ravindu-Kuruppuarachchi/Three-Dimensional-Aircraft-Tracking-with-EKF">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://ravindu-kuruppuarachchi.github.io/projects/yaskawa-gp7/"><img src="assets/robot-arm.jpg" width="100%" alt="A simulated blue and white robot arm beside a small cube and a red box"></a>
      <h3>Yaskawa GP7 Robot Arm</h3>
      <p>A pick-and-place simulation of an industrial arm, with numerical inverse kinematics and a trapezoidal motion profile. The gripper holds the cube by friction alone.</p>
      <p><sub>ROS 2, Gazebo, Python, Robotics Toolbox</sub></p>
      <p><a href="https://ravindu-kuruppuarachchi.github.io/projects/yaskawa-gp7/">Details</a> · <a href="https://github.com/Ravindu-Kuruppuarachchi/YASKAWA-GP7-Robot-Arm-Implementation">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://ravindu-kuruppuarachchi.github.io/projects/composed-image-retrieval/"><img src="assets/image-retrieval.jpg" width="100%" alt="StyleNStay, a demo web shop showing a row of shirts"></a>
      <h3>Composed Image Retrieval</h3>
      <p>Pick a shirt, type “make it sleeveless”, and get matching products. A zero-shot retrieval model behind a demo web shop.</p>
      <p><sub>PyTorch, BLIP, CLIP, TransAgg, Flask</sub></p>
      <p><a href="https://ravindu-kuruppuarachchi.github.io/projects/composed-image-retrieval/">Details</a> · <a href="https://github.com/Ravindu-Kuruppuarachchi/Zero-shot-CIR-EN3160-project">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://ravindu-kuruppuarachchi.github.io/projects/micromouse/"><img src="assets/micromouse.jpg" width="100%" alt="Render of the green Micromouse circuit board with sensors around its front edge"></a>
      <h3>Micromouse</h3>
      <p>A maze-solving robot on a circuit board I designed, with six infrared sensors to detect walls. It finds the shortest path with flood fill.</p>
      <p><sub>STM32, C, Altium, SolidWorks</sub></p>
      <p><a href="https://ravindu-kuruppuarachchi.github.io/projects/micromouse/">Details</a> · <a href="https://github.com/Ravindu-Kuruppuarachchi/Micromouse">Code</a></p>
    </td>
  </tr>
</table>

**[See all 20 projects on my portfolio →](https://ravindu-kuruppuarachchi.github.io/#projects)**

## Experience

**Software Engineering Intern**, Information Systems Associates (Air Arabia), Colombo<br>
<sub>December 2025 to May 2026</sub>

- Led the development of the AWR Analyzer, a multi-agent system that finds the root cause of Oracle database slowdowns, using LangGraph and an MCP tool server.
- Gave the agents a searchable memory of past diagnoses, and cut token use with prompt caching and routing between models.
- Packaged it with Docker and deployed it to Oracle Kubernetes Engine using Helm.

## Technical skills

| | |
|:--|:--|
| **Languages** | Python, C++, C, C#, Java, SQL, MATLAB, Verilog, JavaScript |
| **Robotics** | ROS 2, Isaac Sim, Gazebo, Webots, DROID-SLAM, ICP, EKF |
| **Vision and learning** | PyTorch, TensorFlow, Hugging Face, OpenCV, YOLO, Mask2Former, SAM, CLIP |
| **Language models** | LangGraph, LangChain, MCP, RAG, Qdrant, Langfuse |
| **Hardware** | STM32, Jetson, Raspberry Pi, LiDAR, Altium, SolidWorks, Proteus |
| **DevOps and cloud** | Docker, Kubernetes, Helm, Jenkins, GitHub Actions, Terraform, Ansible, Oracle Cloud |

## Awards

- **First place**, Algothan’24, SLIIT
- **Fourth place**, Brainstorm, IEEE EMBS, University of Moratuwa
- **Sixth place**, SPARK Challenge, University of Moratuwa
- **Finalist**, IESL RoboGames
- **Finalist**, SLIOT, University of Moratuwa
