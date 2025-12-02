# Motion Detection (HC-SR501 PIR Motion Sensor)

By setting pin PA8 (AKA pin D9 on the physical board) to GPIO input, we can take readings from the PIR on whether or not motion was detected. It is yet to be integrated with the remainder of the project.

https://github.com/user-attachments/assets/2b1f4dc5-a614-4f80-af1d-bc69530c2ee8

# LCD Display (Qapass LCD1602 I2C)

By setting the SDA and SDC pins of the I2C1 interface on the board to PA10 and PA9 respectively (D0 and D1 on the actual board), we can connect the LCD to the board. However, the connection is not direct since additional SDA and SDC pull up resistances are required due to the lack of pull up resistance in the MCU and the LCD. The resistances amount to 2.8 kOhm for SDA and another 2.8 kOhm for SDC.

To properly send the strings to the LCD, we utilize the `liquidcrystal_i2c` library found online to allow for easy LCD initialization and printing.

- `HD44780_Init(2)` initializes the LCD
- `HD44780_Clear()` clears the LCD
- `HD44780_SetCursor(x,y)` sets the cursor at position x in row y
- `HD44780_PrintStr(str)` displays the string `str` starting from the cursor position

# Keypad (Pmod KYPD)

## Pins

- Pin PA1, and pins PA3 to PA5 (A1 to A4 on the board) correspond to columns 4 to 1 on the keypad and are set to `GPIO_INPUT` with the `GPIO_PULLUP` setting.
- Pins PA6, PA7, PB0, and PB1 (A5, A6, D3, and D6 on the board) correspond to rows 4 to 1 on the keypad and are set to `GPIO_OUTPUT_PP`

## Variables

- **`KEYPAD_MAP`:** A 2D array that stores the character on the keypad in the corresponding coordinate
- **`ROW_PORTS`, `ROW_PINS`, `COL_PORTS`, `COL_PINS`:** Arrays of size 4 that mark the port and pin of each row and column

## Operation

- Iterate through every row
- Set the corresponding row to low for each iteration
- Inside the row loop, iterate through each column
- If the column output is low, then a button press is detected and return the character that corresponds to the row-column combination from `KEYPAD_MAP`
- The row is set back to high at the end of the row iteration or before returning in case of a button press
- If no button press is detected, return 0

# Math Problem Generator

## Variables

- **`num1 and num2`:** They are the two numbers, each ranging from 1 to 9 inclusive, that will make up the problem. For instance, in the problem "1+2=?", num1 would be 1 and num2 would be 2.
- **`expected_sum`:** It is the number the MCU compares the user's answer to. If the user's answer and the `expected_sum` match, then the answer is deemed correct. The answer is deemed incorrect otherwise.
- **`op_selector`:** It is an integer selected at random from the range 0 to 4 inclusive to determine which operation will be used in the problem. 0 means addition, 1 means subtraction, 2 means multiplication, and 3 means division.
- **`op_char`:** It is the character chosen as a result of a switch statement on `op_selector`. It can be +. -. *, or / and is displayed on the LCD.
- **`input_buffer`:** A 5 character array that stores the user's answer.
- **`input_index`:** An integer that defines which part of the input buffer the user is on.

## Operation

- The implementation as of now works in an infinite while loop.
- Every iteration, a new question is created
- The operation is chosen randomly by setting `op_selector` to a random value
- For addition, subtraction, and multiplication, `num1` and `num2` are randomly selected while `expected_sum` is calculated using `num1` and `num2`
- For division, `expected_sum` and `num2` are randomly selected while `num1` is the outcome of multiplying `expected_sum` by `num2`
- `input_buffer` is reset and `input_index` is set to 0
- The question is printed on the LCD
- The program keeps scanning for keypad inputs until the answer is submitted
- We only register the numbers 0 to 9 and the letters C and D as inputs
- C clears the buffer and the screen to erase the current answer
- D submits the answer for review
- The user's answer is translated into an integer using the `atoi()` function
- A different message appears depending on whether or not the answer is correct or not