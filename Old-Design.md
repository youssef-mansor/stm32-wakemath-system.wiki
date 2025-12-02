# Philosophy

The Project initially began as a computer vision project with the intent of exploiting the Raspberry Pi 4's processing power and the Raspberry Pi Camera V2 to run Google's **ModelPipe** model for [iris](https://chuoling.github.io/mediapipe/solutions/iris.html) and [face](https://github.com/google-ai-edge/mediapipe/blob/master/docs/solutions/face_mesh.md) detection where the iris detector only ran when a face was detected first.

# Initial HW Block Diagram

<img width="781" height="341" alt="HW Block Diagram-Page-1 drawio" src="https://github.com/user-attachments/assets/970818bc-5d5f-4268-a350-0312f65de3ff" />

# Proposed Components

## Raspberry Pi 4 (8 GB)

![330px-Raspberry_Pi_4_Model_B_-_Side-3973103933](https://github.com/user-attachments/assets/0c7991a4-42fe-4877-953c-e3fbe2b25c32)

The Raspberry Pi's processing power was attractive and the abundance of documentation made it an attractive option.

## Rapberry Pi Camera V2

<img width="400" height="400" alt="official-raspberry-pi-camera-v2-400x400-2848151205" src="https://github.com/user-attachments/assets/94d6e42e-48d9-4aeb-8752-00b8a251f910" />

The official Pi Camera V2 (8MP) can deliver 20+ FPS at 1024×768 resolution (above what is needed). Higher resolutions or framerates may strain the system.

## Keypad (Pmod KYPD)

![2335471-3684496124](https://github.com/user-attachments/assets/1beb4414-a359-4276-96d9-bc8c1954c445)

Its availability combined with ease of use makes it perfect for the portion of our application that requires solving the math problems.

## LCD Screen (LCD1602 I2C)

![i2c-serial-lcd-1602-module-1581311608](https://github.com/user-attachments/assets/4dba0878-850a-46b8-8c8a-e8ee5a72424c)

The use of the I2C version was necessary to conserve pins on the board and the LCD is meant to display the math problems on screen as well as the user's answer as they are writing it.

## Buzzer

(Not exact photo)

![D_NQ_NP_932322-MLM46724371667_072021-V-1363314137](https://github.com/user-attachments/assets/d4792b26-2e6b-4997-a09c-969fad83c41c)

It turns on when the alarm signal is activated and only turned off when the math problem is solved.

# Primary Issue

The hardware is too excessive compared to the target application. Replace the Raspberry Pi and the camera with less expensive components.
