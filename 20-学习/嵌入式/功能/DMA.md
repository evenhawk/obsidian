---
title: "DMA"
tags:
  - 学习
  - 嵌入式
  - 功能
status: draft
updated: 2026-12-23
---

# DMA

> [!question]- 连续把同一 ADC 的读数存入数组，哪个地址应递增？
> 外设端固定指向数据寄存器，内存端按元素宽度递增。还要明确数组长度和写满后的处理。

[[ADC]] · [[指针]] · [[01-今晚复习|复习计划]]

## 介绍

DMA全称Direct Memory Access直接存储器访问
功能:
不使用DMA数据传输需要CPU轮询,然后搬运,造成程序**堵塞**
创建通道,**数据搬运交给 DMA 控制器，搬运过程 CPU 不参与，只负责启动和收尾**，大幅降低 CPU 开销。

方向
- **M2M**：Memory to Memory，内存到内存，存储器之间搬运数据，软件触发
- **M2P**：Memory to Peripheral，内存到外设，比如从缓冲区发数据到串口、SPI、DAC
- **P2M**：Peripheral to Memory，外设到内存，比如 ADC、串口接收数据存入内存缓冲区

## 初始化结构体

```C
typedef struct
{
  uint32_t DMA_PeripheralBaseAddr;    // 外设基地址
  uint32_t DMA_MemoryBaseAddr;        // 存储器基地址
  uint32_t DMA_DIR;                   // 传输方向：P2M / M2P
  uint32_t DMA_BufferSize;            // 传输数据个数
  uint32_t DMA_PeripheralInc;         // 外设地址是否自增
  uint32_t DMA_MemoryInc;             // 存储器地址是否自增
  uint32_t DMA_PeripheralDataSize;    // 外设数据宽度：8/16/32bit
  uint32_t DMA_MemoryDataSize;        // 存储器数据宽度：8/16/32bit
  uint32_t DMA_Mode;                  // 模式：正常 / 循环
  uint32_t DMA_Priority;               // DMA 通道优先级
  uint32_t DMA_M2M;                   // 是否开启 M2M 模式
} DMA_InitTypeDef;
```
