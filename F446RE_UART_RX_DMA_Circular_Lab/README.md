# STM32 UART RX Circular DMA Lab — Buffer Position Tracking

- **Project:** STM32 Renaissance — Lesson 07
- **Project Name:** F446RE_UART_RX_DMA_Circular_Lab
- **Board:** NUCLEO-F446RE
- **MCU:** STM32F446RET6
- **Development Environment:** STM32CubeIDE
- **Framework:** STM32 HAL
- **Scheduled Lesson Date:** 2026-12-16
- **Hardware Verification Date:** 2026-12-18
- **Verification Status:** PASS — 8/8 Core Hardware Verification

## 1. Objective

This lab demonstrates continuous UART reception using circular Direct Memory Access (DMA) combined with UART IDLE detection and DMA buffer-position tracking on the STM32F446RE microcontroller.

The primary objectives are to:

- Configure USART2 RX DMA in circular mode.
- Start Receive-to-IDLE DMA reception only once.
- Handle UART IDLE, DMA Half Transfer, and DMA Transfer Complete events.
- Interpret callback Size as a buffer position rather than an independent reception length.
- Track the previously processed DMA buffer position.
- Calculate newly received data across buffer boundaries.
- Preserve received data before circular DMA overwrites older buffer contents.
- Verify reception of more bytes than the physical DMA buffer capacity.
- Verify received-data ordering and diagnostic counter consistency.
- Understand the fundamental producer-consumer relationship between DMA hardware and CPU software.

This experiment extends Lesson 05 and Lesson 06.

The lab intentionally excludes FreeRTOS synchronization, a production software ring buffer, and continuous high-throughput stress testing.

## 2. Hardware and Software Environment

| Component | Configuration |
|---|---|
| Development board | NUCLEO-F446RE |
| Microcontroller | STM32F446RET6 |
| CPU architecture | ARM Cortex-M4 |
| IDE | STM32CubeIDE |
| Firmware framework | STM32 HAL |
| UART peripheral | USART2 |
| UART TX pin | PA2 |
| UART RX pin | PA3 |
| Baud rate | 115200 |
| UART format | 8N1 |
| Oversampling | 16 |
| Hardware flow control | Disabled |
| Serial interface | ST-LINK Virtual COM Port |
| Serial terminal | MobaXterm |
| Debug interface | ST-LINK / SWD |
| DMA operating mode | Circular |
| DMA RX buffer capacity | 8 bytes |
| Software trace capacity | 16 bytes |
| RTOS | Not used |

The experiment was implemented as an independent STM32CubeIDE project to preserve the previously verified UART DMA projects.

The configuration table describes the intended lab configuration and the operator-confirmed setup. The complete generated source and `.ioc` file were not independently audited during documentation preparation.

## 3. Relationship to Previous DMA Labs

### 3.1 Lesson 05 — Fixed-Length UART RX DMA

Lesson 05 used normal DMA mode and a fixed four-byte receive buffer.

Reception completed when the configured number of bytes had been transferred.

The experiment established the relationship between the received data length and the remaining DMA transfer count.

| Parameter | Verified Result |
|---|---|
| DMA mode | Normal |
| RX buffer capacity | 4 bytes |
| Partial input | XY |
| Remaining DMA count after XY | 2 |
| Completed receive buffers | 3 |
| Successful DMA arm operations | 4 |
| Recorded errors | 0 |
| Git commit | 7e39715 |

### 3.2 Lesson 06 — UART RX DMA with IDLE Detection

Lesson 06 introduced Receive-to-IDLE DMA reception in normal mode.

The experiment demonstrated that reception could complete before the configured DMA buffer became full.

Two input methods were compared:

| Parameter | Individual Character Input | Grouped String Input |
|---|---|---|
| Total input length | 15 bytes | 15 bytes |
| Accepted receive events | 15 | 3 |
| IDLE events | 15 | 2 |
| TC events | 0 | 1 |
| DMA arm operations | 16 | 4 |
| Recorded errors | 0 | 0 |

Git commit: `4071f9a`

The primary limitation was the reception gap between normal DMA completion and software rearming.

### 3.3 Lesson 07 — Circular DMA

The current experiment removes the normal-mode requirement to restart DMA after each accepted reception event.

Instead, the DMA hardware automatically reloads its transfer count and continues writing from the beginning of the receive buffer.

Software is responsible for identifying and preserving newly received data before it is overwritten.

## 4. Technical Background

### 4.1 Normal DMA

In normal DMA mode, the DMA controller performs a configured number of transfers.

After the transfer completes, another reception operation must be started by software.

```text
Start DMA
    |
    v
Receive Data
    |
    v
IDLE or Transfer Complete
    |
    v
Process Received Data
    |
    v
Rearm DMA
```

For the Receive-to-IDLE normal-mode implementation in Lesson 06, accepted IDLE and TC events ended the current reception operation.

The software then processed the buffer and restarted reception.

This architecture introduces a reception gap.

### 4.2 Circular DMA

In circular mode, the DMA controller automatically reloads its transfer count after reaching the configured transfer boundary.

The memory write position returns to the beginning of the buffer.

```text
Index 0 -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7
   ^                                   |
   |___________________________________|
```

Normal circular reception does not require software to restart DMA after every HT, TC, or IDLE notification.

However, circular DMA does not automatically preserve all historical data.

Older buffer contents are overwritten when the DMA controller returns to the same memory positions.

### 4.3 UART Receive-to-IDLE API

The experiment uses:

```c
HAL_UARTEx_ReceiveToIdle_DMA();
```

The associated event callback is:

```c
HAL_UARTEx_RxEventCallback();
```

The event type is obtained using:

```c
HAL_UARTEx_GetRxEventType();
```

These APIs provide notifications that allow software to process newly received data.

### 4.4 Reception Event Types

| Event | Description |
|---|---|
| HT | DMA Half Transfer |
| TC | DMA Transfer Complete |
| IDLE | UART receive-line inactivity |

For the eight-byte DMA buffer:

- HT normally occurs after four bytes have been transferred.
- TC normally occurs after eight bytes have been transferred.
- IDLE may occur when reception activity is followed by an idle interval.

Unlike the previous normal-mode experiment, HT interrupts remain enabled in this lab.

HT and TC notifications provide opportunities to process data before circular DMA overwrites previously received bytes.

### 4.5 UART Frame Duration

For UART 115200 baud with 8N1 formatting:

```text
1 Start Bit
8 Data Bits
1 Stop Bit
----------------
10 Bits per Frame
```

The nominal frame duration is:

```text
Frame Time = 10 / 115200
           = 86.8056 microseconds
```

UART IDLE behavior is influenced by inter-byte timing.

Actual signal timing was not measured with a logic analyzer during this experiment.

## 5. CubeMX Configuration

### 5.1 USART2 Configuration

| Parameter | Setting |
|---|---|
| Mode | Asynchronous |
| Baud rate | 115200 bits/s |
| Word length | 8 bits |
| Parity | None |
| Stop bits | 1 |
| Data direction | Receive and Transmit |
| Oversampling | 16 samples |
| Hardware flow control | Disabled |

### 5.2 DMA Configuration

| Parameter | Setting |
|---|---|
| DMA request | USART2_RX |
| DMA controller | DMA1 |
| DMA stream | Stream 5 |
| DMA channel | Channel 4 |
| Direction | Peripheral to Memory |
| Mode | Circular |
| Peripheral increment | Disabled |
| Memory increment | Enabled |
| Peripheral data width | Byte |
| Memory data width | Byte |
| DMA priority | Low |
| FIFO | Disabled |

The primary configuration change compared with Lesson 06 is:

```c
hdma_usart2_rx.Init.Mode = DMA_CIRCULAR;
```

### 5.3 NVIC Configuration

| Interrupt | Enabled | Preemption Priority | Subpriority |
|---|---|---|---|
| DMA1 Stream 5 global interrupt | Yes | 0 | 0 |
| USART2 global interrupt | Yes | 0 | 0 |

Both DMA and USART interrupts are used by the reception mechanism.

Equal interrupt preemption priorities simplify the callback execution model for this controlled experiment.

They do not guarantee correct handling of every possible interrupt-ordering or delayed-notification scenario.

### 5.4 Peripheral Initialization

The intended initialization order is:

```c
MX_GPIO_Init();
MX_DMA_Init();
MX_USART2_UART_Init();
```

DMA initialization precedes UART initialization.

### 5.5 Half Transfer Interrupt

Unlike Lesson 06, the following operation is intentionally not performed:

```c
__HAL_DMA_DISABLE_IT(huart2.hdmarx, DMA_IT_HT);
```

Half Transfer notifications remain enabled.

This allows the application to process the first half of the circular buffer before the complete transfer boundary is reached.

## 6. System Architecture

### 6.1 Hardware Receive Data Path

```text
PC Serial Terminal
        |
        v
ST-LINK Virtual COM Port
        |
        v
USART2 RX / PA3
        |
        v
DMA1 Stream 5
        |
        v
Circular DMA Buffer
        |
        v
CPU Data Processing
```

The DMA controller transfers received UART bytes into SRAM without requiring the CPU to read each individual UART data register value.

### 6.2 Buffer Architecture

Two separate buffers are used.

| Buffer | Capacity | Purpose |
|---|---|---|
| rxDmaBuffer | 8 bytes | Hardware circular reception |
| rxTrace | 16 bytes | Linear software verification trace |

The DMA buffer is repeatedly reused by the hardware.

The software trace preserves processed data in chronological order.

```text
UART RX
   |
   v
DMA Hardware
   |
   v
rxDmaBuffer[8]
   |
   | HT / TC / IDLE
   v
RX Event Callback
   |
   | Position Tracking
   v
rxTrace[16]
```

The software trace is not a production ring buffer.

It has no independent consumer read position and does not reuse occupied storage.

### 6.3 Producer-Consumer Model

The DMA controller acts as the producer.

The CPU callback acts as the consumer of newly received DMA data.

The consumer tracks the previously processed position and copies newly received bytes into the software trace.

The trace is inspected through STM32CubeIDE Live Expressions.

This arrangement separates the hardware reception buffer from the verification storage.

## 7. Circular DMA Buffer Position Tracking

### 7.1 Meaning of Callback Size

In Lesson 06, normal-mode Receive-to-IDLE reception used the callback Size as the received length of the current reception operation.

In circular mode, Size identifies a position in the DMA receive buffer up to which data is available.

It must not automatically be interpreted as the number of newly received bytes since the previous callback.

For example:

```text
Previous position = 2
Current Size      = 5
New bytes         = 3
```

The software must retain the previously processed position.

### 7.2 Previous Position

The variable:

```c
oldPos
```

represents the previously processed buffer endpoint.

The current callback endpoint is supplied through:

```c
Size
```

The implementation preserves Size equal to the buffer capacity rather than immediately converting it to zero.

For an eight-byte buffer, Size equal to eight represents the end of the current buffer traversal.

### 7.3 Case A — No Wrap-around

When:

```text
Size > oldPos
```

the newly available data occupies one contiguous region.

```text
New Bytes = Size - oldPos
```

Example:

```text
Buffer capacity = 8
oldPos          = 2
Size            = 5

New Bytes = 5 - 2 = 3
```

The application processes buffer indices:

```text
2, 3, 4
```

### 7.4 Case B — Wrap-around

When:

```text
Size < oldPos
```

the newly available data may span the end and beginning of the circular buffer.

```text
New Bytes = (Buffer Capacity - oldPos) + Size
```

Example:

```text
Buffer capacity = 8
oldPos          = 6
Size            = 2

New Bytes = (8 - 6) + 2
          = 4
```

The processing order is:

```text
6, 7, 0, 1
```

This example explains the implemented general wrap-around calculation.

The exact transition from oldPos equal to six to Size equal to two was not separately exercised during the hardware verification.

### 7.5 Case C — Same Position

When:

```text
Size == oldPos
```

the implementation does not copy additional data.

This prevents duplicate copying when multiple timely notifications describe the same buffer endpoint.

However, equal positions do not universally prove that no new data has arrived.

If software misses an entire DMA buffer traversal, the same position may represent additional overwritten data.

The current implementation assumes timely and correctly ordered event processing.

### 7.6 Position Tracking Limitations

Position tracking alone cannot reliably detect every possible circular DMA overrun.

If DMA advances too far before the application processes pending data, unread bytes may be overwritten.

Delayed or differently ordered interrupt notifications may also complicate endpoint interpretation.

The current experiment verifies a controlled reception sequence rather than arbitrary high-throughput or delayed-interrupt conditions.

## 8. Firmware Implementation

The following excerpts describe the implementation supplied for this lab.

The complete final project source was not independently reviewed during documentation preparation.

### 8.1 Receive Buffers and Diagnostic Variables

```c
#define RX_DMA_SIZE  8U
#define TRACE_SIZE  16U

static uint8_t rxDmaBuffer[RX_DMA_SIZE];

volatile uint8_t rxTrace[TRACE_SIZE];

volatile uint16_t oldPos = 0;
volatile uint16_t lastSize = 0;

volatile uint32_t rxTotalBytes = 0;
volatile uint32_t rxTraceCount = 0;
volatile uint32_t rxArmCount = 0;

volatile uint32_t rxIdleCount = 0;
volatile uint32_t rxHtCount = 0;
volatile uint32_t rxTcCount = 0;

volatile uint32_t rxApiErrorCount = 0;
volatile uint32_t rxHwErrorCount = 0;
volatile uint32_t rxTraceDropCount = 0;
volatile uint32_t rxInvalidSizeCount = 0;
```

The DMA receive buffer has static storage duration.

The trace and diagnostic variables are declared volatile to support observation and access across the relevant execution contexts.

The volatile qualifier does not provide general-purpose concurrency protection or guarantee atomicity for arbitrary operations.

### 8.2 Diagnostic Variable Definitions

| Variable | Purpose |
|---|---|
| rxDmaBuffer | Circular DMA receive storage |
| rxTrace | Linear software verification storage |
| oldPos | Previously processed buffer endpoint |
| lastSize | Most recently reported valid callback endpoint |
| rxTotalBytes | Number of bytes processed by the software |
| rxTraceCount | Number of bytes stored in the trace |
| rxArmCount | Successful DMA start operations |
| rxIdleCount | UART IDLE notifications |
| rxHtCount | DMA Half Transfer notifications |
| rxTcCount | DMA Transfer Complete notifications |
| rxApiErrorCount | Failed receive-start API calls |
| rxHwErrorCount | UART error callback occurrences |
| rxTraceDropCount | Bytes not stored because the trace is full |
| rxInvalidSizeCount | Rejected callback Size values |

The total-byte counter represents bytes processed by the implemented software.

It is not an independent hardware measurement of every byte arriving on the UART line.

### 8.3 Start Circular DMA Reception

The receive operation is started after peripheral initialization.

```c
if (HAL_UARTEx_ReceiveToIdle_DMA(
        &huart2,
        rxDmaBuffer,
        RX_DMA_SIZE) == HAL_OK)
{
    rxArmCount++;
}
else
{
    rxApiErrorCount++;
}
```

The API is called only once during normal startup.

No reception restart is performed after ordinary HT, TC, or IDLE events.

Automatic error recovery is outside the current scope.

### 8.4 Software Trace Storage

```c
static void RX_StoreByte(uint8_t data)
{
    if (rxTraceCount < TRACE_SIZE)
    {
        rxTrace[rxTraceCount] = data;
        rxTraceCount++;
    }
    else
    {
        rxTraceDropCount++;
    }

    rxTotalBytes++;
}
```

This function stores processed bytes in chronological order.

When the trace becomes full, additional processed bytes are counted but are not written beyond the allocated array.

The trace-drop counter records this condition.

Trace saturation was not exercised during the hardware verification.

### 8.5 UART RX Event Callback

```c
void HAL_UARTEx_RxEventCallback(
    UART_HandleTypeDef *huart,
    uint16_t Size)
{
    if (huart->Instance != USART2)
        return;

    HAL_UART_RxEventTypeTypeDef event;

    event = HAL_UARTEx_GetRxEventType(huart);

    switch (event)
    {
        case HAL_UART_RXEVENT_IDLE:
            rxIdleCount++;
            break;

        case HAL_UART_RXEVENT_HT:
            rxHtCount++;
            break;

        case HAL_UART_RXEVENT_TC:
            rxTcCount++;
            break;

        default:
            return;
    }

    if ((Size == 0U) || (Size > RX_DMA_SIZE))
    {
        rxInvalidSizeCount++;
        return;
    }

    lastSize = Size;

    if (Size == oldPos)
        return;

    const volatile uint8_t *dma = rxDmaBuffer;

    if (Size > oldPos)
    {
        // Case A: No wrap-around
        for (uint16_t i = oldPos; i < Size; i++)
        {
            RX_StoreByte(dma[i]);
        }
    }
    else
    {
        // Case B: Wrap-around
        for (uint16_t i = oldPos;
             i < RX_DMA_SIZE; i++)
        {
            RX_StoreByte(dma[i]);
        }

        for (uint16_t i = 0; i < Size; i++)
        {
            RX_StoreByte(dma[i]);
        }
    }

    oldPos = Size;
}
```

The callback performs the following operations:

1. Identifies the UART instance.
2. Retrieves the reception event type.
3. Updates the corresponding event counter.
4. Validates the reported buffer endpoint.
5. Rejects duplicate endpoint notifications.
6. Determines the newly available buffer region.
7. Copies newly received bytes into the software trace.
8. Updates the previously processed endpoint.

The callback processes only the newly available data rather than copying the entire DMA buffer after every notification.

The volatile-qualified pointer is used when reading DMA-written memory.

### 8.6 UART Error Callback

```c
void HAL_UART_ErrorCallback(
    UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART2)
    {
        rxHwErrorCount++;
    }
}
```

This callback records UART errors reported through the HAL error-handling mechanism.

Detailed error classification, DMA restart after errors, and recovery-state management are not implemented.

### 8.7 Main Loop

The main loop does not perform UART echo or restart DMA.

```c
while (1)
{
    /* USER CODE BEGIN 3 */

    /* USER CODE END 3 */
}
```

Reception processing occurs through the RX event callback.

This arrangement avoids introducing blocking UART transmission into the controlled reception experiment.

The callback performs a small bounded data-copy operation for educational verification.

A production implementation may require a different division of work between interrupt context and application context.

## 9. Hardware Verification Method

The experiment consists of two sequential test stages.

### Test A — Partial Buffer Reception

Send:

```text
AB
```

This stage verifies IDLE notification before the DMA buffer reaches its half-transfer boundary.

### Test B — Circular Buffer Boundary

Without resetting the MCU after Test A, send:

```text
CDEFGHIJ
```

The cumulative input becomes:

```text
ABCDEFGHIJ
```

Total input length:

```text
2 + 8 = 10 bytes
```

The total input exceeds the physical DMA buffer capacity of eight bytes.

This stage verifies:

- Half Transfer notification.
- Transfer Complete notification.
- Circular buffer wrap-around.
- Continued reception without software rearming.
- Chronological preservation of received data.

Three debugger screenshots were provided:

1. Test A diagnostic counters.
2. Test B diagnostic counters.
3. Expanded DMA buffer and software trace contents.

The intermediate HT and TC callback states were not individually captured.

## 10. Test A — Partial Buffer IDLE Reception

### 10.1 Test Objective

Verify reception of two bytes before the eight-byte DMA buffer reaches its half-transfer boundary.

### 10.2 Test Input

```text
AB
```

### 10.3 Expected Result

```text
rxArmCount   = 1
rxTotalBytes = 2
rxTraceCount = 2
rxIdleCount  = 1
rxHtCount    = 0
rxTcCount    = 0
oldPos       = 2
lastSize     = 2
```

All error and drop counters should remain zero.

### 10.4 Actual Diagnostic Counters

| Variable | Hexadecimal | Decimal |
|---|---|---|
| oldPos | 0x02 | 2 |
| lastSize | 0x02 | 2 |
| rxTotalBytes | 0x02 | 2 |
| rxTraceCount | 0x02 | 2 |
| rxArmCount | 0x01 | 1 |
| rxIdleCount | 0x01 | 1 |
| rxHtCount | 0x00 | 0 |
| rxTcCount | 0x00 | 0 |
| rxApiErrorCount | 0x00 | 0 |
| rxHwErrorCount | 0x00 | 0 |
| rxTraceDropCount | 0x00 | 0 |
| rxInvalidSizeCount | 0x00 | 0 |

All observed counters matched the expected values.

### 10.5 Expected Intermediate Buffer State

```text
Index:  0 1 2 3 4 5 6 7
Data:   A B - - - - - -
```

The arrays were collapsed in the first screenshot.

Therefore, this intermediate buffer diagram is reconstructed from the intended input and observed counters.

It is not an independently captured memory snapshot.

The first two trace bytes were subsequently confirmed in the final expanded-buffer screenshot.

### 10.6 Result Analysis

The UART IDLE event occurred before the DMA buffer reached the half-transfer boundary.

The software processed two bytes and recorded the current endpoint as two.

DMA remained armed.

No HT or TC events were recorded.

No errors or trace drops were reported.

**Result: PASS — Partial Buffer IDLE Reception**

## 11. Test B — Circular Buffer Wrap-around

### 11.1 Test Objective

Verify reception of additional data across the circular DMA buffer boundary without restarting DMA.

### 11.2 Test Input

Following Test A, the additional input was:

```text
CDEFGHIJ
```

Cumulative input:

```text
ABCDEFGHIJ
```

The cumulative data length was ten bytes.

### 11.3 Expected Event Sequence

For the intended grouped-input sequence:

```text
Initial IDLE: Size = 2
HT:           Size = 4
TC:           Size = 8
Final IDLE:   Size = 2
```

Expected processed-byte increments:

| Event | Previous Position | Current Size | New Bytes |
|---|---|---|---|
| Initial IDLE | 0 | 2 | 2 |
| HT | 2 | 4 | 2 |
| TC | 4 | 8 | 4 |
| Final IDLE | 8 | 2 | 2 |

```text
Total Processed Bytes = 2 + 2 + 4 + 2
                      = 10
```

This sequence is reconstructed from the intended input, final diagnostic counters, and final buffer contents.

The intermediate callback Size values and exact event ordering were not separately recorded.

### 11.4 Actual Final Diagnostic Counters

| Variable | Hexadecimal | Decimal |
|---|---|---|
| oldPos | 0x02 | 2 |
| lastSize | 0x02 | 2 |
| rxTotalBytes | 0x0A | 10 |
| rxTraceCount | 0x0A | 10 |
| rxArmCount | 0x01 | 1 |
| rxIdleCount | 0x02 | 2 |
| rxHtCount | 0x01 | 1 |
| rxTcCount | 0x01 | 1 |
| rxApiErrorCount | 0x00 | 0 |
| rxHwErrorCount | 0x00 | 0 |
| rxTraceDropCount | 0x00 | 0 |
| rxInvalidSizeCount | 0x00 | 0 |

The diagnostic counters were directly captured in the second screenshot.

### 11.5 Result Analysis

The cumulative processed-byte count increased from two to ten.

The successful DMA arm count remained one.

One HT event and one TC event were recorded.

The final endpoint returned to two after the circular buffer boundary was crossed.

All monitored error and drop counters remained zero.

**Result: PASS — Circular DMA Reception and Wrap-around**

## 12. Final DMA Buffer Verification

The third debugger screenshot directly captured the complete DMA buffer contents.

### 12.1 Actual DMA Buffer

| Index | Hexadecimal | ASCII |
|---|---|---|
| 0 | 0x49 | I |
| 1 | 0x4A | J |
| 2 | 0x43 | C |
| 3 | 0x44 | D |
| 4 | 0x45 | E |
| 5 | 0x46 | F |
| 6 | 0x47 | G |
| 7 | 0x48 | H |

Actual physical memory order:

```text
IJCDEFGH
```

Actual hexadecimal representation:

```text
49 4A 43 44 45 46 47 48
```

### 12.2 Expected Circular Buffer Evolution

The expected progression is:

```text
After 2 bytes:

A B - - - - - -

After 4 bytes:

A B C D - - - -

After 8 bytes:

A B C D E F G H

After 10 bytes:

I J C D E F G H
```

The final state was directly verified.

The intermediate states are explanatory reconstructions rather than independently captured memory snapshots.

### 12.3 Wrap-around Analysis

The first two buffer positions originally correspond to A and B in the intended reception sequence.

After the DMA controller completes the first eight-byte traversal, it returns to the beginning of the buffer.

The next two bytes, I and J, occupy indices zero and one.

The final DMA buffer therefore contains:

```text
I J C D E F G H
```

This matches the expected circular-buffer memory layout.

**Result: PASS — Final DMA Buffer Contents**

## 13. Software Trace Verification

### 13.1 Actual Trace Contents

The third screenshot also directly captured all sixteen trace positions.

| Index | Hexadecimal | ASCII / Meaning |
|---|---|---|
| 0 | 0x41 | A |
| 1 | 0x42 | B |
| 2 | 0x43 | C |
| 3 | 0x44 | D |
| 4 | 0x45 | E |
| 5 | 0x46 | F |
| 6 | 0x47 | G |
| 7 | 0x48 | H |
| 8 | 0x49 | I |
| 9 | 0x4A | J |
| 10 | 0x00 | Unused |
| 11 | 0x00 | Unused |
| 12 | 0x00 | Unused |
| 13 | 0x00 | Unused |
| 14 | 0x00 | Unused |
| 15 | 0x00 | Unused |

Actual valid trace data:

```text
ABCDEFGHIJ
```

Actual hexadecimal representation:

```text
41 42 43 44 45 46 47 48 49 4A
```

The remaining six trace positions were observed as zero.

### 13.2 Trace Data Integrity

The expected sequence was:

```text
ABCDEFGHIJ
```

The actual sequence was:

```text
ABCDEFGHIJ
```

The expected and actual sequences matched.

For this controlled ten-byte test:

- No expected bytes were missing.
- No duplicate bytes were present.
- No data-ordering errors were observed.
- No unexpected trace entries were observed.

The valid trace length was ten bytes.

### 13.3 Physical Buffer versus Chronological Trace

```text
DMA Buffer:

I J C D E F G H

Software Trace:

A B C D E F G H I J
```

The physical DMA buffer contains the most recently written values at each circular memory position.

The software trace preserves the original chronological reception order.

This difference demonstrates the purpose of software buffer-position tracking.

**Result: PASS — Received Data Integrity and Ordering**

## 14. Quantitative Verification Summary

### 14.1 Test A versus Test B

| Parameter | Test A | Test B |
|---|---|---|
| Cumulative processed bytes | 2 | 10 |
| Stored trace bytes | 2 | 10 |
| DMA arm count | 1 | 1 |
| IDLE events | 1 | 2 |
| HT events | 0 | 1 |
| TC events | 0 | 1 |
| Previous processed endpoint | 2 | 2 |
| Last callback Size | 2 | 2 |
| RX API errors | 0 | 0 |
| UART hardware errors | 0 | 0 |
| Trace drops | 0 | 0 |
| Invalid Size events | 0 | 0 |

### 14.2 Reception Beyond Physical Buffer Capacity

```text
DMA Buffer Capacity = 8 bytes

Processed Data      = 10 bytes
```

The cumulative processed data was:

```text
10 / 8 = 1.25
```

This corresponds to 125 percent of the physical DMA buffer capacity.

The experiment demonstrates that a circular DMA buffer can be reused while software preserves data outside the hardware buffer.

It does not mean that the physical DMA buffer simultaneously stores ten bytes.

### 14.3 Trace Utilization

```text
Trace Capacity = 16 bytes
Stored Data    = 10 bytes
Unused Space   = 6 bytes
```

Trace utilization:

```text
10 / 16 × 100% = 62.5%
```

No trace saturation occurred.

### 14.4 DMA Start Operations

The observed successful DMA start count was:

```text
rxArmCount = 1
```

The counter remained unchanged between Test A and Test B.

This supports successful continued reception without additional software DMA start operations during the tested sequence.

## 15. Diagnostic Counter Consistency

### 15.1 Processed Data versus Trace Storage

For the current test, with no trace drops:

```text
rxTotalBytes = rxTraceCount

10 = 10
```

More generally, for the supplied trace-storage function:

```text
rxTotalBytes = rxTraceCount + rxTraceDropCount
```

This relationship assumes that the counters begin from the same initial state and are observed after processing has completed.

Observed result:

```text
10 = 10 + 0
```

**Result: PASS**

### 15.2 Event Count

The final event distribution was:

```text
IDLE = 2
HT   = 1
TC   = 1
```

Total classified event notifications:

```text
2 + 1 + 1 = 4
```

Event notifications do not necessarily correspond one-to-one with application packets or newly received data regions.

Multiple notifications may describe the same endpoint.

### 15.3 Position and Cumulative Data

The observed final values were:

```text
oldPos       = 2
lastSize     = 2
rxTotalBytes = 10
```

For this test:

```text
10 mod 8 = 2
```

The final position is consistent with ten processed bytes and an eight-byte circular buffer.

However, a buffer position alone cannot distinguish every possible number of completed DMA traversals.

### 15.4 Error Counter Interpretation

All monitored error and drop counters were zero.

This establishes that no errors were reported through the implemented diagnostic paths during the controlled test.

It does not establish that all possible DMA overwrite conditions, missed notifications, or UART data-loss scenarios can be detected by the current counters.

## 16. Comparison with Previous DMA Implementations

| Property | Lesson 05 | Lesson 06 | Lesson 07 |
|---|---|---|---|
| DMA mode | Normal | Normal | Circular |
| RX buffer capacity | 4 bytes | 8 bytes | 8 bytes |
| Receive API | HAL_UART_Receive_DMA | HAL_UARTEx_ReceiveToIdle_DMA | HAL_UARTEx_ReceiveToIdle_DMA |
| Fixed-length completion | Yes | Supported through TC | Supported through TC |
| IDLE notification | No | Yes | Yes |
| HT processing | Not used | Disabled | Enabled |
| TC processing | Yes | Yes | Yes |
| Software rearming | Required | Required | Not required during normal reception |
| Previous-position tracking | No | No | Yes |
| Circular wrap-around | No | No | Yes |
| Separate linear trace | No | No | Yes |
| Hardware verification | PASS | PASS | PASS |

Lesson 07 introduces continuous circular DMA operation and software-managed reception position tracking.

The comparison describes architectural differences.

The three labs used different test procedures and are not a controlled throughput or CPU-performance benchmark.

## 17. Key Engineering Findings

### 17.1 DMA Can Operate as a Continuous Producer

Circular DMA can repeatedly reuse a fixed memory region without software restarting each normal reception cycle.

The current test successfully processed ten bytes using an eight-byte hardware buffer and one DMA start operation.

### 17.2 Physical Memory Order Is Not Chronological Data Order

After wrap-around, the physical buffer contents no longer begin with the earliest received byte.

The observed DMA buffer was:

```text
IJCDEFGH
```

The chronological trace was:

```text
ABCDEFGHIJ
```

Software must track reception progress rather than treating the entire circular buffer as a conventional linear string.

### 17.3 Callback Size Is Not Always the New Data Length

In circular reception, the callback endpoint must be compared with the previously processed endpoint.

Copying Size bytes from index zero after every notification can duplicate previously processed data.

### 17.4 HT and TC Provide Processing Opportunities

Half Transfer and Transfer Complete events provide periodic notifications associated with DMA transfer progress.

These events can reduce the amount of data waiting to be processed.

They do not independently guarantee lossless reception.

The application must still process data before the hardware overwrites it.

### 17.5 UART IDLE Is Not an Application Packet Boundary

UART IDLE indicates receive-line inactivity.

It does not identify the semantic boundaries of an application-layer protocol.

Packet reconstruction may require headers, length fields, delimiters, sequence numbers, or checksums.

### 17.6 Buffer Ownership Remains Important

The DMA controller may continue writing while the CPU processes previously received data.

The CPU must finish reading the relevant region before it is overwritten.

The current experiment uses a small controlled data sequence and a bounded callback copy operation.

It does not validate arbitrary concurrent buffer-access conditions.

### 17.7 A Linear Trace Is Not a Ring Buffer

The software trace preserves received data sequentially until its capacity is reached.

A production ring buffer typically includes:

- A producer write position.
- A consumer read position.
- Wrap-around management.
- Full and empty state handling.
- An overflow policy.
- Appropriate synchronization.

These features are outside the current implementation.

### 17.8 Diagnostic Counters Improve Observability

The implemented counters provide visibility into:

- Reception startup.
- Event distribution.
- Processed-byte totals.
- Stored-byte totals.
- API errors.
- UART errors.
- Trace saturation.
- Invalid callback endpoints.

The counters were useful for verifying the intended behavior before directly inspecting the received data arrays.

### 17.9 Counter Verification and Data Verification Are Complementary

Correct byte counts alone do not establish correct data ordering.

A software implementation could process the expected number of bytes while duplicating or incorrectly ordering individual values.

The final expanded-buffer screenshot was therefore required to verify the actual data sequence.

## 18. Conceptual Knowledge Verification

### Question 1

An eight-byte circular DMA buffer has a previous processed position of six.

The new callback Size is two.

How many newly available bytes should be processed under the intended wrap-around model?

```text
New Bytes = (8 - 6) + 2
          = 4
```

Correct answer: Four bytes.

The operator selected the correct answer.

### Question 2

What should the application normally do after receiving a TC event in circular DMA mode?

Correct answer:

Process newly available data and allow DMA reception to continue.

The application should not restart DMA after every normal TC notification.

The operator selected the correct answer.

**Conceptual Verification: 2/2 PASS**

## 19. Hardware Verification Summary

| Verification Item | Evidence | Result |
|---|---|---|
| Circular DMA configuration | Operator-confirmed setup and observed wrap-around behavior | PASS |
| Build / Flash / Debug | Running firmware and debugger observations | PASS |
| Test A partial reception | Two processed bytes and one IDLE event | PASS |
| Test B circular boundary | Ten processed bytes using an eight-byte buffer | PASS |
| Single DMA start | rxArmCount remained one | PASS |
| HT and TC notifications | One HT and one TC event | PASS |
| Data ordering | Direct inspection of rxTrace | PASS |
| Error and drop monitoring | All implemented counters remained zero | PASS |

**Final Hardware Verification Result: 8/8 PASS**

Additional directly observed evidence:

- Final DMA buffer: IJCDEFGH.
- Final software trace: ABCDEFGHIJ.
- Final callback Size: 2.
- Final processed endpoint: 2.
- Unused trace positions: six zero-valued bytes.

## 20. Verification Evidence and Traceability

Three screenshots support the hardware verification.

### Evidence 1 — Test A Diagnostic Counters

Directly observed:

```text
oldPos             = 2
lastSize           = 2
rxTotalBytes       = 2
rxTraceCount       = 2
rxArmCount         = 1
rxIdleCount        = 1
rxHtCount          = 0
rxTcCount          = 0
rxApiErrorCount    = 0
rxHwErrorCount     = 0
rxTraceDropCount   = 0
rxInvalidSizeCount = 0
```

The receive arrays were collapsed.

### Evidence 2 — Test B Diagnostic Counters

Directly observed:

```text
oldPos             = 2
lastSize           = 2
rxTotalBytes       = 10
rxTraceCount       = 10
rxArmCount         = 1
rxIdleCount        = 2
rxHtCount          = 1
rxTcCount          = 1
rxApiErrorCount    = 0
rxHwErrorCount     = 0
rxTraceDropCount   = 0
rxInvalidSizeCount = 0
```

The receive arrays were collapsed.

### Evidence 3 — Expanded Buffer Inspection

Directly observed DMA buffer:

```text
49 4A 43 44 45 46 47 48
```

Directly observed software trace:

```text
41 42 43 44 45 46 47 48
49 4A 00 00 00 00 00 00
```

The expanded-buffer screenshot confirmed the physical circular memory layout and the chronological data sequence.

The screenshots were used to prepare this verification record.

Their inclusion as image files in the Git repository is not assumed.

## 21. Reproduction Procedure

### 21.1 Hardware Preparation

1. Connect the NUCLEO-F446RE through its ST-LINK USB interface.
2. Open the F446RE_UART_RX_DMA_Circular_Lab project.
3. Confirm USART2 and circular RX DMA configuration.
4. Confirm that USART2 and DMA1 Stream 5 interrupts are enabled.
5. Build and download the firmware.
6. Start the application through STM32CubeIDE.
7. Open the corresponding serial terminal.
8. Configure the terminal for 115200 baud, 8N1, and no hardware flow control.

Disable automatic CR/LF insertion where applicable.

The actual COM port may differ between host computers.

### 21.2 Live Expressions

Add the following expressions:

```text
rxDmaBuffer
rxTrace
oldPos
lastSize
rxTotalBytes
rxTraceCount
rxArmCount
rxIdleCount
rxHtCount
rxTcCount
rxApiErrorCount
rxHwErrorCount
rxTraceDropCount
rxInvalidSizeCount
```

Allow the application to run normally.

Avoid stopping the CPU at callback breakpoints during active UART transmission.

### 21.3 Execute Test A

Reset the MCU and resume execution.

Send the following string as one group:

```text
AB
```

Do not append Enter, CR, or LF.

Expected counters:

```text
oldPos             = 2
lastSize           = 2
rxTotalBytes       = 2
rxTraceCount       = 2
rxArmCount         = 1
rxIdleCount        = 1
rxHtCount          = 0
rxTcCount          = 0
rxApiErrorCount    = 0
rxHwErrorCount     = 0
rxTraceDropCount   = 0
rxInvalidSizeCount = 0
```

The exact IDLE event count depends on input timing.

### 21.4 Execute Test B

Do not reset the MCU after Test A.

Send:

```text
CDEFGHIJ
```

Expected final counters:

```text
oldPos             = 2
lastSize           = 2
rxTotalBytes       = 10
rxTraceCount       = 10
rxArmCount         = 1
rxIdleCount        = 2
rxHtCount          = 1
rxTcCount          = 1
rxApiErrorCount    = 0
rxHwErrorCount     = 0
rxTraceDropCount   = 0
rxInvalidSizeCount = 0
```

### 21.5 Inspect the Final DMA Buffer

Expand `rxDmaBuffer` in Live Expressions.

Expected hexadecimal contents:

```text
49 4A 43 44 45 46 47 48
```

Expected ASCII representation:

```text
IJCDEFGH
```

### 21.6 Inspect the Software Trace

Expand `rxTrace` in Live Expressions.

Expected valid contents:

```text
41 42 43 44 45 46 47 48 49 4A
```

Expected ASCII representation:

```text
ABCDEFGHIJ
```

The valid trace length must be ten bytes.

### 21.7 Reproduction Notes

The firmware does not implement UART echo.

An empty terminal output is therefore not necessarily a reception failure.

The debugger counters and buffer contents are the primary verification evidence.

Different serial-terminal transmission timing may produce a different number of IDLE events.

The primary acceptance criteria are correct processed data, chronological ordering, one successful DMA start, the expected HT and TC progress for the controlled input, and zero monitored errors.

## 22. Troubleshooting Guide

The following cases are diagnostic guidance rather than failures observed during this experiment.

| Observation | Possible Area to Inspect |
|---|---|
| rxArmCount remains zero | Receive-start API failure |
| No IDLE notifications | USART2 interrupt configuration |
| No HT notifications | DMA interrupt configuration or disabled HT interrupt |
| No TC notifications | DMA configuration or insufficient input length |
| DMA stops after eight bytes | Normal mode selected instead of Circular |
| Incorrect trace order | Previous-position tracking |
| Duplicate trace bytes | Incorrect endpoint handling |
| Unexpected trace length | Input segmentation, extra terminal bytes, or callback logic |
| rxTraceDropCount increases | Linear trace capacity exhausted |
| rxHwErrorCount increases | UART or HAL-reported reception error |
| Terminal displays no echo | Expected behavior for the current firmware |

A correct diagnostic approach should inspect both counters and actual memory contents.

The exact cause of an unexpected result must be established through additional evidence rather than assumed from a single counter.

## 23. Limitations

The following were not evaluated:

- Sustained continuous high-speed UART traffic.
- Multiple consecutive full DMA buffer traversals.
- Maximum sustainable receive throughput.
- DMA interrupt latency.
- Callback execution time.
- Delayed or reordered interrupt notifications.
- Duplicate-endpoint notification handling as an independent boundary test.
- Complete DMA buffer overwrite detection.
- DMA hardware overrun under delayed CPU processing.
- Trace saturation and trace-drop behavior.
- Invalid callback Size injection.
- UART error injection.
- Automatic UART or DMA recovery.
- FreeRTOS task synchronization.
- Production software ring-buffer management.
- Concurrent application-level trace consumption.
- Application packet reconstruction.
- CRC or checksum verification.
- Logic analyzer timing measurements.
- CPU utilization and energy consumption.
- Long-duration reliability.

The current implementation assumes timely reception event handling.

The software trace is limited to sixteen bytes.

The observed zero trace-drop count does not establish that circular DMA overwrite conditions are universally detectable.

The experiment verifies the intended controlled ten-byte sequence, not lossless reception under arbitrary traffic conditions.

The complete final project source and generated configuration were not independently audited.

## 24. Relevance to Embedded Linux and Device Drivers

| STM32 Concept | Related Driver Concept |
|---|---|
| Circular DMA | Cyclic DMA transfers |
| DMA receive buffer | DMA memory management |
| Hardware write position | Producer position |
| Previously processed position | Consumer progress |
| HT and TC events | Transfer progress notifications |
| UART IDLE | Receive inactivity notification |
| RX event callback | Asynchronous event handling |
| Buffer wrap-around | Circular-buffer indexing |
| Data overwrite | Buffer overrun risk |
| Software trace | Upper-layer data storage |
| Error counters | Driver diagnostics |
| Buffer capacity | Bounded resource management |

STM32 HAL and Linux kernel drivers use different programming interfaces and execution models.

However, the underlying engineering problems are closely related.

Both require attention to:

- Asynchronous hardware operation.
- Memory ownership.
- Data lifetime.
- Producer and consumer progress.
- Interrupt handling.
- Buffer capacity.
- Error reporting.
- Synchronization.
- Data integrity.

This lab establishes a practical foundation for understanding more advanced UART drivers, cyclic DMA transfers, and software ring-buffer implementations.

## 25. Future Learning Direction

Potential follow-up experiments include:

1. Software ring-buffer implementation.
2. Independent producer and consumer positions.
3. Ring-buffer full and empty conditions.
4. Overflow and drop policies.
5. FreeRTOS task notification.
6. DMA-to-task synchronization.
7. Continuous UART reception testing.
8. UART protocol parsing.
9. Error classification and recovery.
10. Driver-level performance measurement.

These topics are outside the current lab scope.

## 26. References

- STMicroelectronics STM32CubeF4:
  https://github.com/STMicroelectronics/STM32CubeF4

- STMicroelectronics NUCLEO-F446RE UART Reception-to-IDLE Circular DMA Example:
  https://github.com/STMicroelectronics/STM32CubeF4/tree/master/Projects/STM32446E-Nucleo/Examples/UART/UART_ReceptionToIdle_CircularDMA

- STM32F4 Reference Manual RM0390.

- STM32F4 HAL UART and DMA driver source code.

- Previous project: F446RE_UART_RX_DMA_Lab, commit 7e39715.

- Previous project: F446RE_UART_RX_DMA_IDLE_Lab, commit 4071f9a.

## 27. Final Status

| Item | Final Result |
|---|---|
| Hardware platform | NUCLEO-F446RE |
| DMA mode | Circular |
| DMA buffer capacity | 8 bytes |
| Software trace capacity | 16 bytes |
| Processed data | 10 bytes |
| Stored trace data | 10 bytes |
| DMA arm operations | 1 |
| UART IDLE events | 2 |
| DMA Half Transfer events | 1 |
| DMA Transfer Complete events | 1 |
| Final DMA endpoint | 2 |
| Final DMA buffer | IJCDEFGH |
| Final software trace | ABCDEFGHIJ |
| RX API errors | 0 |
| UART hardware errors | 0 |
| Trace drops | 0 |
| Invalid Size events | 0 |
| Hardware verification | 8/8 PASS |
| Conceptual verification | 2/2 PASS |

**Hardware Verification Date: 2026-12-18**

This experiment successfully demonstrated UART RX circular DMA reception with buffer-position tracking on the STM32F446RE.

The application processed ten bytes using an eight-byte DMA buffer and a single successful DMA start operation.

The final DMA memory layout confirmed circular wrap-around.

The separate software trace preserved the complete chronological input sequence without observed missing, duplicated, or incorrectly ordered bytes in the controlled test.

The results establish a foundation for future software ring-buffer management and asynchronous driver development.

---

**Final Result: PASS — 8/8 Core Hardware Verification**