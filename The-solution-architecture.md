# What's the Smarthome Phoenix project
The Smarthome Phoenix project is experience that you have for smart home systems like Alexa or Alisa but build from the cheap components for sensors and switches - Atmel microcontrollers, ESP32/8266 WiFi connectivity with the internet, 433Mhz wireless data transfer, high efficiency battery life

# High level architecture
At the high level there are several components:
* User facing web site
* Backend API
* Wi-Fi connected controller
* Sensors and switches getting data and doing some actual work
<img width="761" height="500" alt="image" src="https://github.com/user-attachments/assets/1d61e12a-607c-4238-87f8-a6c52f1b307f" />

# Solution goals
The project solution should be implemented with these goals in mind:
1. Simplicity - keep it simple so less moving part can break something.
1. Extensibility - if needs come the solution should be extendable to support future needs.
1. Testability - should be testable and tests can be trusted.
1. Work - that's given.
1. Cheap - this is a hoppy project, remember.

# Solution constrains
Considering the fact that this is a hoppy project the solution is limited to simplicity and efficiency. Only necessary components will be added. I understand that the project is not a commercial software solution and the architecture clearly reflects that. I'm aware about others architectures - microservices, service oriented.

# Non functional requirements
1. Performance requirement
* up to 5 sensors to 1 controller should be supported with 30-60 seconds update interval 
* up to 5 switches to 1 controller should be supported
* up to 10 controllers should be supported by API
2. Battery requirements
* sensors and switches should work on a battery with variety of voltages - Li-ion (3.0-4.2 V), LiFePo4 (2.8-3.6 V) without stabilization

# Solution implementation
1. Solution will be implemented using C# and .NET as much as possible because I like it and it will be ideal for a hoppy project considering performance requirements.
1. For the Web Site Blazor Hybrid will be used because it won't delute the technology stack.
1. Controllers will be based on ESP32 because they have onboard Wi-Fi and a lot of GPIO.
1. Sensors will use bare Atmel microcontrollers due to their cheapness and independency from additional components. 


