# MSPM0 First Week / MSPM0 第一周练习

Electronic information engineering freshman learning TI MSPM0 (MSPM0G3507) for the national electronic design contest. / 电子信息大一，为电赛补 TI MSPM0。

## Plan / 一周计划
- [ ] Toolchain setup (CCS + MSPM0 SDK, English-only install path) 工具链装好，官方点灯例程能编译下载
- [ ] GPIO + button 点灯与按键
- [ ] Timer interrupt 定时器中断
- [ ] PWM: LED dimming, then motor PWM 调光，再到电机
- [ ] UART send/receive 串口收发
- [ ] ADC sampling with averaging ADC 采样取平均
- [ ] Encoder speed reading 编码器测速
- [ ] Minimum motor speed closed-loop 最小电机速度闭环

## Rules I follow / 给自己定的规矩
- Pins, clocks and peripherals are changed in SysConfig only; generated code is never hand-edited. 引脚/时钟/外设只在 SysConfig 图形界面改，生成代码不手改。
- Motor gets its own power supply, grounds tied together. 电机单独供电、共地。
- Check the schematic before wiring; mind 3.3V logic levels. 接线先查原理图，注意 3.3V 电平。
- Change one variable at a time when debugging. 调试一次只改一个变量。

## Notes / 踩坑记录
See `PRACTICE_LOG.md` — one entry per session: what got stuck, how it was fixed. / 见 `PRACTICE_LOG.md`，每次练完记一条：卡在哪、怎么解决的。

## Hardware / 硬件
- Board: （填实际用的开发板型号）
- PCB: （自己画的板子放 Gerber 和原理图链接）
