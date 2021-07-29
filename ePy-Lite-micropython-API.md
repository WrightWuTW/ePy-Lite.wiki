# ePy Lite 指令 Micropython

## 通用輸入/輸出
ePy-Lite 可以當輸入/輸出的 Pin :P0~P24
使用 Pin Class 指定所使用的Pin 的功能 

### 輸入

```python
from machine import Pin
key1 = Pin(Pin.board.P0,Pin.IN) 
key1_state = key1.value()
print ('key1 is :',key1_state)
```

### 輸出
```python
from machine import Pin
control_pin = Pin(Pin.board.P0,Pin.OUT) 
control.value(1) #輸出 High
control.value(0) #輸出 Low
```
### IO中斷使用方法

中斷Type 有下列幾項
- Pin.IRQ_FALLING
- Pin.IRQ_RISING
- Pin.IRQ_HIGH
- Pin.IRQ.LOW

```python
from machine import Pin
def key_callback(pin):
	print ('P2 FALLING')
key = Pin(Pin.board.P2,Pin.IN)
key.irq(handler=key_callback, trigger=Pin.IRQ_FALLING)
while True:
	pass
```
### 關閉中斷函數
```python
rtc.alarmcallback(None)	
```
## 模擬訊號輸入
12bit ADC 輸入，準度為10bit
讀取到的範圍 為 0 ~ 2048
ePy-Lite 有AIN0~AIN5 六個通道，可同時採樣

```python
from machine import ADC,Pin
adc0 = ADC (Pin.board.AIN0)
val = adc0.read()
print (val)
```

## LED顯示
- 電路板上內建三個單色 LED (紅黃綠) 
- 綠LED閃爍: 等待藍芽連接 (PyCode)
- 綠LED亮 : PC / 藍芽連線
- 紅LED亮 : Python 程式執行錯誤
- 彩色LED 連接器 (最多可外接 64個RGB彩色燈)

### 單色LED控制方法
```python
from machine import LED
r_led = LED('ledr')
g_led = LED('ledg')
y_led = LED('ledy')

r_led.on()
g_led.off() 
y_led.toggle() #切換狀態
```
### 彩色LED 控制方法
```python
from machine import LED
rgb_led = LED(LED.RGB)
rgb_led.rgb_write(1 , 100 , 200 ,100) # 第一號RGB LED 顏色比例 R:G:B = 100:200:100 (最大255)
rgb_led.rgb_write([255,0,0],[0,255,0],[0,0,255])# 一號 紅色 , 二號綠色 ,三號 藍色
rgb_led.lightness(20) #整體RGB LED 亮度 20% (0~100)
rgb_led.off() #全部關閉
```
## 按鍵
內建一按鍵 KEYA，使用Switch Class，可獨立讀取狀態(True, False)，也可外掛中斷處理
### 讀取按鍵狀態
按下為 True ，放開為 False

```python
from machine import Switch
sw = Switch('keya')
print (sw.value())
```
### 使用中斷
```python
from machine import Switch

def key_callback():
	print ('keya is pressed')
	
sw = Switch('keya')
sw.callback(key_callback)

while True:
	pass
```
## Servo
支援四路獨立 Servo 控制 (P10_PWM3~P13_PWM0)

```python
from machine import Servo,delay
s1 = Servo(1)  # serve channel 1 is PWM0 , 2 is PWM1....4 is PWM3
s2 = Servo(2)
s3 = Servo(3)
s4 = Servo(4)
s_all = Servo(Servo.ALL_SERVO)
s1.calibration(1500,7000,1600,4100,3000) #(min,max,angle(0),angle(90),xxxx)
s2.calibration(1500,7000,1600,4100,3000)
s3.calibration(1500,7000,1600,4100,3000)
s4.calibration(1500,7000,1600,4100,3000)
s1.angle(90) # change to angle 90
delay(1000) #wait servo
s1.angle(180,1000) # change to angle 180 use 1000ms
delay(1000)
s1.angle(0,1000) # change to angle 0 use 1000ms
delay(1000)
s1.angle(180,1000) # change to angle 180 use 1000ms
delay(1000)
s1.angle(90)

#同步控制
for i in range (1,10):
    s_all.angle([180,180,180,180,2000]) # [s1 angle,s2 angle, s3 angle,s4 angle , active time(ms)]
    delay(2000)
    s_all.angle([0,0,0,0,5000])
    delay(2000)
```

## PWM
四路 PWM 可以獨立控制

```python
from machine import PWM,Pin 
pwm0 = PWM(Pin.board.PWM0,freq=50,duty=50)  
pwm0.duty(99) 
pwm0.freq(1000) 
pwm1 = PWM(Pin.board.PWM1,freq=200,duty=50)  
pwm1.duty(80) 
pwm1.freq(1000) 
pwm2 = PWM(Pin.board.PWM2,freq=100,duty=50)  
pwm2.duty(30) 
pwm2.freq(2000) 
pwm3 = PWM(Pin.board.PWM3,freq=150,duty=50)  
pwm3.duty(10) 
pwm3.freq(500) 
```
## I2C Function
三組獨立硬體 I2C ，可當MASTER 或 SLAVE

```python
from machine import I2C
i2c0 = I2C(0,I2C.MASTER,baudrate = 400000) # SCL0 /SDA0 , 400K bps
i2c0.send('abc',0x40) # i2c address is 0x40 send 'abc'
recv_data = bytearray(5)
i2c0.recv(recv_data)
i2c0.deinit()
```

## UART
有兩組 UART 可使用 UART0與UART3

```python
from machine import UART

uart= UART(3,115200,bits=8,parity=None, stop=1,timeout=20)
uart.write('AT\r\n')
ret = uart.readline()
uart.read(10) # read 10 characters, returns a bytes object
buf = bytearray(10)
uart.readinto(buf) # read and store into the given buffer
uart.write('abc') # write the 3 characters
uart.readchar() # read 1 character and returns it as an integer
uart.writechar(42) # write 1 character
uart.any() # returns the number of characters waiting
uart.deinit() # turn off the UART bus
```
Lite 版上的  BLE 連接在  UART 1上 , buadrate = 115200
使用方法與其他 UART相同
### UART 可設定參數
UART(1, baudrate=115200, bits=8, parity=None, stop=1 , timeout=2000, timeout_char=2, read_buf_len=64)
* baudrate : <= 921600
* Stop  : 1-2 bit
* timeout: 讀取 第一個 字元timeout (ms)
   wait for writing/reading the first character
* timeout_char : 讀寫byte間  (ms)
   wait between characters while writing or reading.
* read_buf_len : 最大讀取緩衝區大小

## Software SPI Function
---
Software SPI , IO 可以任意使用 Lite 上面的 P0-P24 , CS 若需要使用，需要另外使用 Pin 控制 IO
```python
from machine import SPI,Pin
spi=SPI(baudrate = 500000, polarity=1, phase=0, bits=8,sck=Pin.board.CLK0,miso=Pin.board.MISO, mosi=Pin.board.MOSI)
buf=[0,15]
spi.write(buf)
spi.read(nbyte)
spi.readinto(buf)
spi.write_readinto(write_buf, read_buf)
```
## 超音波 Module HCSR4
單位 cm (0~50cm)
```python
from machine import USonic
sonic=USonic(0)
print (sonic.distance())
```

## RTC

```python
from machine import RTC
today = (2021,2,22,1,0,25,18,0) # (year,month,day,weekly,hour,min,sec,sub) 
rtc = RTC()
rtc.datetime(today)
while True:
    print (rtc.datetime())
    machine.delay(1000)
```
### RTC 中斷與喚醒
```python
from machine import RTC
today = (2021,2,22,1,0,25,18,0) # (year,month,day,weekly,hour,min,sec,sub) 
rtc = RTC()
def alarmcb():
    print('alarm_callback')

def tickcb():
    print ('tickcallback')
rtc.datetime(today)
rtc.alarm((2021,2,22,1,0,25,20,0))
rtc.tickcallback(tickcb)
rtc.alarmcallback(alarmcb)

while True:
    print (rtc.datetime())
    machine.delay(5000)
    rtc.tickcallback()
```


---
## 電源管理  PowerDown
### CPU Stop
```python
from machine import LED,Pin
import machine 
keya = Pin.board.KEYA
keya.irq(handler=None,trigger=Pin.IRQ_RISING)
ledy = LED('ledy')
while True:
    machine.stop()
    ledy.toggle()
```
### Standby 
Lite 完全停止, 透過 P6_MOSI 接GND重新開機

```python
from machine import LED,Pin
import machine,utime
ledy = LED('ledy')
ledy.on()
while True:
    utime.sleep(1)
    ledy.off()
    machine.standby()
```
### RTC Callback 與 CPU stop 使用
CPU Stop 時可除了可以搭配 GPIO 喚醒 ,也可以搭配 RTC Callback 來做為喚醒
RTC tickcallback 一秒一次中斷
```python
from machine import RTC,LED,delay
ledy =LED('ledy')
rtc=RTC()
def tick_cb():
	ledy.toggle()

rtc.datetime ((2021,7,21,2,4,12,3,1))
rtc.tickcallback(tick_cb)

while True:
	delay (100)
	machine.stop()
```


## Timer 
### 設定 Timer 
t = Timer( ID , freq = number) <- ID 0-3 ,number 頻率 次/Sec , 最高 12000000
  ex . 
```python
tim = Timer(3,freq = 1)
```
### 設定中斷程式
tim.callback (tick)  <-- tick 是中斷程式
```python
def tick1(timer):
    ledR.toggle()
tim1.callback(tick1)
```

```python
from machine import LED
from machine import Timer
ledG = LED('ledg')
ledR = LED('ledr')
ledY = LED('ledy')

def tick(timer):
    ledG.toggle()
   
def tick1(timer):
    ledR.toggle()
   
def tick2(timer):
    ledY.toggle()
     
tim = Timer(3,freq = 1)
tim.callback (tick)
tim1 = Timer(2,freq = 2)
tim1.callback(tick1)
tim2 = Timer(1,freq = 3)
tim2.callback(tick2)
 
while True:
    pass
```


