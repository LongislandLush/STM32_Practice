# STM32 UART RX DMA Lab — Receive-to-IDLE Detection

- **Project:** STM32 Renaissance — Lesson 06
- **Project Name:** F446RE_UART_RX_DMA_IDLE_Lab
- **Board:** NUCLEO-F446RE
- **MCU:** STM32F446RET6
- **Development Environment:** STM32CubeIDE
- **Framework:** STM32 HAL
- **Verification Date:** 2026-12-09
- **Status:** PASS — Core Hardware Verification

## 1. Objective

This lab demonstrates variable-length UART reception using Direct Memory Access (DMA) combined with UART IDLE line detection on the STM32F446RE microcontroller.

The primary objectives are to:

- Configure USART2 RX DMA in normal mode.
- Use the HAL Receive-to-IDLE DMA API.
- Detect reception events before the receive buffer becomes full.
- Distinguish UART IDLE events from DMA Transfer Complete events.
- Retrieve the received data length through the RX event callback.
- Disable unnecessary Half Transfer notifications.
- Rearm DMA after processing received data.
- Monitor reception events and error counters.
- Investigate how inter-byte timing affects reception segmentation.
- Verify full-buffer reception as a boundary condition.

This experiment extends Lesson 05, which demonstrated fixed-length UART RX DMA reception.

Circular DMA, ring buffers, and FreeRTOS synchronization are intentionally excluded from this experiment.

## 2. Hardware and Software Environment

| Component | Configuration |
|---|---|
| Development board | NUCLEO-F446RE |
| Microcontroller | STM32F446RET6 |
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
| COM port | COM3 |
| Serial terminal | MobaXterm |
| Debug interface | ST-LINK / SWD |
| DMA mode | Normal |
| RX buffer capacity | 8 bytes |
| RTOS | Not used |

The lab was implemented as an independent STM32CubeIDE project to preserve the previously verified fixed-length DMA project.

## 3. Relationship to Lesson 05

The previous experiment used the following API:

```c
HAL_UART_Receive_DMA();
```

Reception completed after the configured number of bytes had been transferred.

Lesson 05 established the following hardware verification baseline:

| Parameter | Verified Result |
|---|---|
| RX buffer capacity | 4 bytes |
| Partial input | XY |
| Remaining DMA count after XY | 2 |
| Completed receive buffers | 3 |
| Successful DMA arm operations | 4 |
| API errors | 0 |
| Hardware errors | 0 |
| Git commit | 7e39715 |

When only two bytes were received, the fixed-length DMA operation continued waiting for the remaining two bytes.

Lesson 06 introduces UART IDLE detection to support reception completion before the buffer becomes full.

## 4. Technical Background

### 4.1 UART IDLE Line Detection

UART IDLE detection identifies a period of inactivity on the receive line following reception activity.

For the configured UART format:

```text
1 Start Bit
8 Data Bits
0 Parity Bits
1 Stop Bit
----------------
10 Bits per Frame
```

The nominal frame duration at 115200 baud is:

```text
Frame Time = 10 / 115200
           = 86.8056 microseconds
```

Therefore, a receive-line idle interval on the order of one UART frame time can trigger an IDLE event.

Human keyboard input typically introduces inter-character delays much longer than this interval.

As a result, individually typed characters may produce separate reception events.

The frame duration is calculated from the configured baud rate and UART format. Actual signal timing was not measured with a logic analyzer during this experiment.

### 4.2 Fixed-Length DMA versus Receive-to-IDLE DMA

| Property | Fixed-Length DMA | Receive-to-IDLE DMA |
|---|---|---|
| HAL API | HAL_UART_Receive_DMA | HAL_UARTEx_ReceiveToIdle_DMA |
| Buffer capacity | Fixed | Fixed |
| Reception completion length | Configured transfer length | Partial or full buffer |
| Partial-buffer notification | Not provided by standard completion callback | Supported through IDLE event |
| Full-buffer notification | DMA TC | DMA TC |
| Completion callback | HAL_UART_RxCpltCallback | HAL_UARTEx_RxEventCallback |
| Rearming in normal mode | Required | Required after IDLE or TC |

Receive-to-IDLE DMA supports variable-length reception within the configured buffer capacity.

It does not provide unlimited packet length or automatically implement an application-layer communication protocol.

### 4.3 Reception Events

The HAL Receive-to-IDLE mechanism supports the following event types:

| Event | Meaning | Lab Handling |
|---|---|---|
| HT | DMA Half Transfer | Disabled and ignored |
| TC | DMA Transfer Complete | Accepted |
| IDLE | UART receive-line inactivity | Accepted |

Half Transfer does not terminate a normal DMA reception operation.

This lab processes only IDLE and TC events to simplify buffer ownership and reception completion handling.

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
| Mode | Normal |
| Peripheral increment | Disabled |
| Memory increment | Enabled |
| Peripheral data width | Byte |
| Memory data width | Byte |
| DMA priority | Low |
| FIFO | Disabled |

Normal DMA mode was selected deliberately to isolate Receive-to-IDLE behavior from circular-buffer management.

No USART2 TX DMA channel was required because transmission was performed using a blocking HAL UART API in the main loop.

### 5.3 NVIC Configuration

| Interrupt | Enabled | Preemption Priority | Subpriority |
|---|---|---|---|
| DMA1 Stream 5 global interrupt | Yes | 0 | 0 |
| USART2 global interrupt | Yes | 0 | 0 |

Both interrupts are required for the intended reception mechanism.

The DMA interrupt handles DMA transfer events, while the USART interrupt handles UART-related events, including IDLE detection.

### 5.4 Initialization Sequence

```c
MX_GPIO_Init();
MX_DMA_Init();
MX_USART2_UART_Init();
```

DMA initialization precedes UART initialization.

### 5.5 Configuration Evidence

CubeMX screenshots confirmed the USART2 parameters, DMA stream, normal mode, data direction, address increment settings, data widths, FIFO configuration, and enabled interrupts.

The operator subsequently confirmed the remaining configuration checklist.

The complete generated source and `.ioc` file were not independently audited during preparation of this document.

## 6. System Architecture

### 6.1 Receive Data Path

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
8-byte SRAM Receive Buffer
```

The DMA controller transfers received UART data into SRAM without requiring the CPU to read each byte individually.

### 6.2 Event Notification Path

```text
USART2 RX + DMA Reception
             |
             +----------------------+
             |                      |
             v                      v
       UART IDLE Event        DMA TC Event
             |                      |
             v                      v
       USART2 IRQ             DMA1 Stream5 IRQ
             |                      |
             +----------+-----------+
                        |
                        v
          HAL_UARTEx_RxEventCallback()
                        |
                        v
              Record Event and Size
                        |
                        v
                 Set rxReady Flag
                        |
                        v
                    Main Loop
                        |
                        v
                  Echo RX Data
                        |
                        v
                    Rearm DMA
```

This architecture separates interrupt-driven notification from application-level data processing.

The diagram represents the intended firmware control flow rather than a measured interrupt timing trace.

## 7. Firmware Implementation

### 7.1 Receive Buffer and Diagnostic Variables

```c
#define RX_BUF_SIZE 8U

static uint8_t idleRxBuffer[RX_BUF_SIZE];

volatile uint16_t rxSize = 0;
volatile uint8_t rxReady = 0;

volatile uint32_t rxArmCount = 0;
volatile uint32_t rxIdleCount = 0;
volatile uint32_t rxTcCount = 0;
volatile uint32_t rxDoneCount = 0;
volatile uint32_t rxApiErrorCount = 0;
volatile uint32_t rxHwErrorCount = 0;
volatile uint32_t txErrorCount = 0;
```

The receive buffer uses static storage duration so that its memory remains valid throughout asynchronous DMA reception.

Diagnostic variables are declared volatile because they are accessed by the main application, interrupt callbacks, or debugger.

The volatile qualifier does not provide general-purpose synchronization or atomicity guarantees for arbitrary concurrent operations.

### 7.2 Diagnostic Variable Definitions

| Variable | Purpose |
|---|---|
| idleRxBuffer | DMA receive buffer |
| rxSize | Length of the most recently accepted receive event |
| rxReady | Notification that received data is ready |
| rxArmCount | Number of successful reception start operations |
| rxIdleCount | Number of IDLE events |
| rxTcCount | Number of Transfer Complete events |
| rxDoneCount | Number of accepted reception events |
| rxApiErrorCount | Failed RX start API calls |
| rxHwErrorCount | UART error callback occurrences |
| txErrorCount | Failed UART transmission API calls |

These variables were monitored through STM32CubeIDE Live Expressions.

### 7.3 Start Receive-to-IDLE DMA

```c
static void UART_StartRxToIdle(void)
{
    HAL_StatusTypeDef status;

    status = HAL_UARTEx_ReceiveToIdle_DMA(
        &huart2,
        idleRxBuffer,
        RX_BUF_SIZE
    );

    if (status == HAL_OK)
    {
        __HAL_DMA_DISABLE_IT(
            huart2.hdmarx,
            DMA_IT_HT
        );

        rxArmCount++;
    }
    else
    {
        rxApiErrorCount++;
    }
}
```

The HAL API starts asynchronous DMA reception and enables UART IDLE detection.

Half Transfer interrupts are disabled after each successful reception start because this experiment does not process partial DMA progress notifications.

The initial receive operation is started after peripheral initialization:

```c
UART_StartRxToIdle();
```

### 7.4 UART RX Event Callback

```c
void HAL_UARTEx_RxEventCallback(
    UART_HandleTypeDef *huart,
    uint16_t Size)
{
    if (huart->Instance != USART2)
        return;

    HAL_UART_RxEventTypeTypeDef event;

    event = HAL_UARTEx_GetRxEventType(huart);

    if (event == HAL_UART_RXEVENT_IDLE)
    {
        rxIdleCount++;
    }
    else if (event == HAL_UART_RXEVENT_TC)
    {
        rxTcCount++;
    }
    else
    {
        return;
    }

    if ((Size == 0U) || (Size > RX_BUF_SIZE))
        return;

    rxSize = Size;
    rxDoneCount++;
    rxReady = 1U;
}
```

The callback performs the following operations:

1. Identifies the UART instance.
2. Retrieves the reception event type.
3. Distinguishes IDLE and TC events.
4. Rejects unsupported events.
5. Validates the reported buffer length.
6. Records the accepted reception event.
7. Notifies the main loop.

In the normal-mode configuration used in this lab, the accepted callback Size represents the received data length for the current reception operation.

Circular DMA may require different interpretation of the callback Size and additional buffer-position tracking.

### 7.5 UART Error Callback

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

The error callback records UART errors reported through the HAL error-handling mechanism.

Detailed error classification and automatic recovery are outside the current lab scope.

### 7.6 Main Loop Processing

```c
if (rxReady != 0U)
{
    uint16_t len = rxSize;

    if (HAL_UART_Transmit(
            &huart2,
            idleRxBuffer,
            len,
            100U) != HAL_OK)
    {
        txErrorCount++;
    }

    rxReady = 0U;

    UART_StartRxToIdle();
}
```

The main loop transmits exactly the number of received bytes reported by the callback.

Blocking UART transmission is performed outside the interrupt callback.

The DMA receive buffer is not rearmed until the echo operation has finished, preventing the next active DMA reception from overwriting the buffer during the blocking transmission.

This design introduces a reception gap and is suitable only for the controlled input conditions used in this experiment.

### 7.7 Explicit-Length Data Handling

The receive buffer is treated as a byte array rather than a null-terminated C string.

The implementation uses the reported reception length directly:

```c
HAL_UART_Transmit(
    &huart2,
    idleRxBuffer,
    len,
    100U
);
```

No null terminator is required.

This avoids relying on strlen or assuming that unused buffer positions contain zero.

The DMA buffer may retain data from previous reception operations until those positions are overwritten.

Only the valid received length should be processed.

## 8. Hardware Verification Method

Two different input methods were evaluated using the same firmware.

### Test A — Individual Character Input

Characters were entered individually through the serial terminal.

This test investigates the effect of inter-character delays on UART IDLE reception.

### Test B — Grouped String Input

The microcontroller was reset through the debugger.

Three strings were then copied and pasted separately into MobaXterm:

```text
XY
HELLO
12345678
```

The terminal display was not cleared between Test A and Test B.

However, the MCU reset restarted the diagnostic counters, allowing the two experiments to be evaluated independently.

The grouped-input method was used to provide consecutive UART characters with shorter inter-byte intervals than manual keyboard input.

Actual UART inter-byte timing was not measured.

## 9. Test A — Individual Character Reception

### 9.1 Test Objective

Verify that UART IDLE detection can complete a reception operation after receiving a single byte when subsequent input is delayed.

### 9.2 Input Data

The following data was entered through the terminal:

```text
xyhello12345678
```

Total input length:

```text
2 + 5 + 8 = 15 bytes
```

### 9.3 Actual Terminal Display

```text
xyhello12345678
```

The displayed data matched the entered character sequence.

### 9.4 Actual Diagnostic Counters

| Variable | Hexadecimal | Decimal |
|---|---|---|
| rxArmCount | 0x10 | 16 |
| rxDoneCount | 0x0F | 15 |
| rxIdleCount | 0x0F | 15 |
| rxTcCount | 0x00 | 0 |
| rxSize | 0x01 | 1 |
| rxReady | 0x00 | 0 |
| rxApiErrorCount | 0x00 | 0 |
| rxHwErrorCount | 0x00 | 0 |
| txErrorCount | 0x00 | 0 |

These values were captured in the first hardware verification screenshot.

### 9.5 Final Receive Buffer Contents

| Index | Hexadecimal Value | Interpretation |
|---|---|---|
| 0 | 0x38 | ASCII 8 |
| 1 | 0x00 | Zero |
| 2 | 0x00 | Zero |
| 3 | 0x00 | Zero |
| 4 | 0x00 | Zero |
| 5 | 0x00 | Zero |
| 6 | 0x00 | Zero |
| 7 | 0x00 | Zero |

The final valid reception length was one byte.

The first buffer position contained the ASCII value of the last entered character.

The remaining buffer positions were observed as zero in this screenshot. This does not imply that DMA automatically clears unused buffer positions.

### 9.6 Result Analysis

Fifteen accepted reception events and fifteen IDLE events were observed.

No Transfer Complete events occurred.

The results are consistent with individual character reception followed by an idle interval after each character.

```text
Receive Character
        |
        v
UART IDLE Event
        |
        v
Size = 1
        |
        v
Echo Character
        |
        v
Rearm DMA
```

The observed final counters satisfy:

```text
rxArmCount = rxDoneCount + 1

16 = 15 + 1
```

And:

```text
rxDoneCount = rxIdleCount + rxTcCount

15 = 15 + 0
```

No errors were recorded by the implemented counters.

**Result: PASS — Single-byte IDLE Reception**

## 10. Test B — Grouped String Reception

### 10.1 Test Objective

Verify partial-buffer IDLE reception and full-buffer DMA Transfer Complete reception using grouped string input.

### 10.2 Test Preparation

The MCU was reset before starting this experiment.

The existing terminal output was retained.

Each test string was copied and pasted separately.

### 10.3 Test Cases

| Test | Input | Length | Expected Event |
|---|---|---|---|
| T01 | XY | 2 bytes | IDLE |
| T02 | HELLO | 5 bytes | IDLE |
| T03 | 12345678 | 8 bytes | TC |

T03 is the full-buffer boundary test.

### 10.4 Actual Terminal Display

The terminal displayed the combined output from both experiments:

```text
xyhello12345678XYHELLO12345678
```

The first portion belongs to Test A:

```text
xyhello12345678
```

The second portion belongs to Test B:

```text
XYHELLO12345678
```

The two portions are distinguished by the operator-confirmed MCU reset and input sequence.

### 10.5 Actual Final Diagnostic Counters

| Variable | Hexadecimal | Decimal |
|---|---|---|
| rxArmCount | 0x04 | 4 |
| rxDoneCount | 0x03 | 3 |
| rxIdleCount | 0x02 | 2 |
| rxTcCount | 0x01 | 1 |
| rxSize | 0x08 | 8 |
| rxReady | 0x00 | 0 |
| rxApiErrorCount | 0x00 | 0 |
| rxHwErrorCount | 0x00 | 0 |
| txErrorCount | 0x00 | 0 |

All final diagnostic values matched the expected results.

### 10.6 Actual Final DMA Buffer

| Buffer Index | Hexadecimal | ASCII |
|---|---|---|
| 0 | 0x31 | 1 |
| 1 | 0x32 | 2 |
| 2 | 0x33 | 3 |
| 3 | 0x34 | 4 |
| 4 | 0x35 | 5 |
| 5 | 0x36 | 6 |
| 6 | 0x37 | 7 |
| 7 | 0x38 | 8 |

The final receive buffer contained:

```text
12345678
```

All eight buffer positions matched the final transmitted test string.

The final callback length was eight bytes.

The Transfer Complete counter was one.

These observations directly support successful full-buffer reception.

### 10.7 Reception Event Reconstruction

Based on the transmitted strings, final event counters, terminal display, and final DMA buffer, the expected reception sequence is:

| Stage | Input | Expected Size | Expected Event | Arm Count After Rearm |
|---|---|---|---|---|
| Initial | None | 0 | None | 1 |
| T01 | XY | 2 | IDLE | 2 |
| T02 | HELLO | 5 | IDLE | 3 |
| T03 | 12345678 | 8 | TC | 4 |

The intermediate Size values of two and five were not separately captured in screenshots.

Their corresponding reception behavior is supported by the controlled input sequence and aggregate event counts, rather than independently recorded callback traces.

The final Size value of eight and the final DMA buffer contents were directly captured.

### 10.8 Result Analysis

The final counter relationship was:

```text
rxArmCount = rxDoneCount + 1

4 = 3 + 1
```

And:

```text
rxDoneCount = rxIdleCount + rxTcCount

3 = 2 + 1
```

No RX API, UART hardware, or TX API errors were recorded.

**Result: PASS — Core Grouped-input IDLE and TC Reception**

## 11. Comparison of Input Methods

Both experiments used the same firmware, UART configuration, DMA mode, and receive buffer capacity.

The principal experimental difference was the method used to enter the data.

### 11.1 Quantitative Comparison

| Parameter | Test A: Individual Input | Test B: Grouped Input |
|---|---|---|
| Input length | 15 bytes | 15 bytes |
| RX buffer capacity | 8 bytes | 8 bytes |
| Successful arm operations | 16 | 4 |
| Accepted receive events | 15 | 3 |
| IDLE events | 15 | 2 |
| TC events | 0 | 1 |
| Last reception length | 1 byte | 8 bytes |
| RX ready flag | 0 | 0 |
| RX API errors | 0 | 0 |
| UART hardware errors | 0 | 0 |
| TX API errors | 0 | 0 |

### 11.2 Event Distribution

```text
Test A — Individual Character Input

IDLE : 15
TC   :  0
Total: 15

Test B — Grouped String Input

IDLE :  2
TC   :  1
Total:  3
```

### 11.3 Reception Event Reduction

The observed reduction in accepted reception events was:

```text
Event Reduction
= (15 - 3) / 15 × 100%
= 80%
```

The average number of received bytes per accepted reception event was:

```text
Test A = 15 / 15 = 1 byte/event

Test B = 15 / 3 = 5 bytes/event
```

The grouped-input experiment produced fewer reception events for the same total input length.

This is a comparison of recorded reception events only.

It does not establish an equivalent reduction in CPU utilization, interrupt execution time, latency, or energy consumption.

### 11.4 Engineering Interpretation

The experiment demonstrates that reception segmentation depends on the temporal characteristics of incoming UART data.

A sequence of characters entered individually can produce multiple IDLE events.

The same number of characters transmitted in groups can produce fewer IDLE events and may fill the DMA buffer completely.

Therefore, UART Receive-to-IDLE behavior is influenced by:

- Receive buffer capacity.
- Baud rate and frame format.
- Inter-byte timing.
- DMA operating mode.
- Application processing time.
- DMA rearm latency.

The experiment did not directly measure the inter-byte timing or DMA rearm latency.

## 12. Diagnostic Counter Consistency

### 12.1 Arm and Completion Relationship

During a stable state following successful DMA rearming:

```text
rxArmCount = rxDoneCount + 1
```

This relationship includes the initial receive operation.

| Experiment | Arm Count | Done Count | Consistency |
|---|---|---|---|
| Test A | 16 | 15 | PASS |
| Test B | 4 | 3 | PASS |

The relationship may temporarily differ between reception completion and rearming, or when a reception start fails.

### 12.2 Event Classification Relationship

For the valid IDLE and TC events observed in this experiment:

```text
rxDoneCount = rxIdleCount + rxTcCount
```

| Experiment | Done Count | IDLE + TC | Consistency |
|---|---|---|---|
| Test A | 15 | 15 + 0 | PASS |
| Test B | 3 | 2 + 1 | PASS |

The implementation increments the event-type counters before validating Size.

Therefore, this relationship is not a universal invariant if an invalid reception length is reported.

### 12.3 Error Counter Interpretation

All implemented error counters remained zero in both captured experiments.

This indicates that no errors were reported through the monitored API return values or UART error callback during the tested operations.

It does not establish error-free operation under all possible UART traffic conditions.

## 13. Key Engineering Findings

### 13.1 UART IDLE Is Not an Application Packet Boundary

UART IDLE detection identifies receive-line inactivity.

It does not understand the structure or semantics of an application protocol.

A logical application packet may be:

- Received as one IDLE event.
- Split across several IDLE events.
- Split at DMA buffer boundaries.
- Combined with another logical packet if the receive timing permits.

A production communication protocol may require explicit framing mechanisms such as:

- Packet headers.
- Length fields.
- Delimiters.
- Sequence numbers.
- Checksums or CRC.
- Application-level timeouts.

UART IDLE should be treated as a reception event rather than an unconditional packet-completion indicator.

### 13.2 Buffer Capacity and Received Length Are Different

The configured buffer capacity remains eight bytes throughout the experiment.

The accepted reception length can vary between one and eight bytes.

```text
Buffer Capacity = 8 bytes

Received Length = Size
```

For an eight-byte normal DMA transfer, the theoretical remaining transfer count before rearming is:

```text
NDTR = 8 - Received Length
```

Examples:

| Received Length | Theoretical Remaining Count |
|---|---|
| 1 | 7 |
| 2 | 6 |
| 5 | 3 |
| 8 | 0 |

These NDTR values are theoretical examples for the configured transfer.

They were not directly captured during Lesson 06.

### 13.3 Full-buffer Reception Must Be Handled

A Receive-to-IDLE implementation must not assume that every completed reception is caused by UART IDLE.

When the DMA buffer becomes full, a Transfer Complete event can occur.

The final grouped-input experiment successfully verified this boundary condition.

### 13.4 Interrupt Context Should Remain Lightweight

The RX event callback records the event type, received length, and notification flag.

Blocking transmission is performed in the main loop.

This separation helps avoid unnecessary blocking operations inside interrupt context.

### 13.5 Normal DMA Requires Rearming

In normal DMA mode, accepted IDLE or TC completion events require the application to start another reception operation.

The successful arm and completion counters provide useful diagnostic visibility into this process.

### 13.6 Buffer Ownership Must Be Managed

The current design follows this sequence:

```text
DMA Owns Receive Buffer
          |
          v
Reception Completes
          |
          v
Application Processes Buffer
          |
          v
Blocking Echo Completes
          |
          v
DMA Rearmed
```

This prevents an active DMA reception from overwriting data during the blocking echo operation.

However, it creates a reception gap while the application processes and transmits the received data.

A more advanced design may use separate processing buffers, circular DMA, or a ring buffer to reduce reception gaps.

### 13.7 Test Stimulus Matters

The initial manual-input experiment did not produce the originally expected multi-byte reception events.

Instead, it produced fifteen single-byte IDLE events.

Changing the input method to grouped string transmission produced the expected aggregate event distribution.

This demonstrates the importance of controlling test stimulus before concluding that firmware behavior is incorrect.

## 14. Troubleshooting Record

### 14.1 Initial Observation

The initial experiment produced:

```text
rxIdleCount = 15
rxTcCount   = 0
rxSize      = 1
```

The originally planned grouped-input experiment expected:

```text
rxIdleCount = 2
rxTcCount   = 1
rxSize      = 8
```

### 14.2 Investigation

The total number of entered characters was fifteen.

The observed fifteen IDLE events were consistent with character-by-character reception.

At 115200 baud, the nominal UART frame duration is approximately 86.8 microseconds.

Manual keyboard input introduces much longer intervals between characters.

Therefore, UART IDLE detection can terminate reception after each individually entered character.

### 14.3 Corrective Test Action

The MCU was reset through the debugger.

The same firmware was retained.

The input method was changed from individual character entry to grouped copy-and-paste transmission.

Three separate strings were transmitted:

```text
XY
HELLO
12345678
```

### 14.4 Verification Result

The subsequent experiment produced:

```text
rxArmCount      = 4
rxDoneCount     = 3
rxIdleCount     = 2
rxTcCount       = 1
rxSize          = 8
rxApiErrorCount = 0
rxHwErrorCount  = 0
txErrorCount    = 0
```

The final DMA buffer contained all eight expected ASCII characters.

### 14.5 Troubleshooting Conclusion

| Item | Assessment |
|---|---|
| Initial unexpected behavior | Single-byte IDLE segmentation |
| Firmware modification required | No |
| Corrective test action | Grouped string transmission |
| Subsequent verification | PASS |
| Most likely explanation | Inter-character idle intervals |
| Direct timing measurement | Not performed |

The initial result was consistent with valid UART IDLE behavior rather than an established firmware defect.

The exact signal timing remains unmeasured.

## 15. Hardware Verification Summary

| Verification Item | Evidence | Result |
|---|---|---|
| CubeMX configuration | Configuration screenshots and operator checklist | PASS |
| Build and firmware execution | Operator confirmation and running application | PASS |
| UART communication | Serial terminal display | PASS |
| Single-byte IDLE reception | Test A diagnostic counters | PASS |
| Repeated DMA rearming | Arm and completion counters | PASS |
| Multi-byte IDLE reception | Grouped input and aggregate counters | PASS — Aggregate evidence |
| Full-buffer TC reception | TC count, Size, and final buffer | PASS |
| Final eight-byte data integrity | DMA buffer inspection | PASS |
| RX API error monitoring | Zero recorded errors | PASS |
| UART error monitoring | Zero recorded errors | PASS |
| TX API error monitoring | Zero recorded errors | PASS |

**Final Result: PASS — Core Hardware Verification**

The individual callback Size values for the first two grouped-input test cases were not separately captured.

The aggregate reception behavior and final full-buffer boundary condition were successfully verified.

## 16. Reproduction Procedure

### 16.1 Hardware Preparation

1. Connect the NUCLEO-F446RE through its ST-LINK USB interface.
2. Build the F446RE_UART_RX_DMA_IDLE_Lab project.
3. Download the firmware using STM32CubeIDE.
4. Start the application.
5. Open the corresponding ST-LINK Virtual COM Port.
6. Configure the terminal for 115200 baud, 8N1, and no hardware flow control.
7. Disable local echo and automatic CR/LF insertion where applicable.
8. Add the diagnostic variables to Live Expressions.

The COM port number may differ on another host computer.

### 16.2 Reproduce Individual Character Input

Reset the MCU and resume execution.

Enter the following characters individually:

```text
xyhello12345678
```

Allow sufficient time between characters for reception completion, echo, and DMA rearming.

Expected final counters:

```text
rxArmCount      = 16
rxDoneCount     = 15
rxIdleCount     = 15
rxTcCount       = 0
rxSize          = 1
rxReady         = 0
rxApiErrorCount = 0
rxHwErrorCount  = 0
txErrorCount    = 0
```

### 16.3 Reproduce Grouped String Input

Reset the MCU again and resume execution.

Send each string as a separate group:

```text
XY
```

```text
HELLO
```

```text
12345678
```

Wait for echo completion and DMA rearming between groups.

Expected final counters:

```text
rxArmCount      = 4
rxDoneCount     = 3
rxIdleCount     = 2
rxTcCount       = 1
rxSize          = 8
rxReady         = 0
rxApiErrorCount = 0
rxHwErrorCount  = 0
txErrorCount    = 0
```

Expected final receive buffer:

```text
31 32 33 34 35 36 37 38
```

The grouped-input results depend on the terminal and USB-to-UART interface transmitting each group without an intervening idle interval sufficient to trigger reception completion.

If copy-and-paste transmission produces unexpected segmentation, a serial Send String function or a controlled serial transmission script can be used as an alternative test stimulus.

These alternative methods were not required during the actual verification.

## 17. Limitations

The following were not evaluated:

- Circular DMA reception.
- Ring-buffer implementation.
- DMA Half Transfer event processing.
- Continuous high-speed UART reception.
- Input streams exceeding the eight-byte buffer capacity.
- Back-to-back reception without application processing gaps.
- Maximum sustained throughput.
- DMA rearm latency.
- Interrupt execution time.
- CPU utilization.
- UART signal timing using a logic analyzer.
- Receive overrun error injection.
- Framing, noise, and parity error injection.
- Automatic UART or DMA error recovery.
- Application-layer packet reconstruction.
- FreeRTOS task synchronization.
- Long-duration reliability.
- Production-level concurrency handling.

The current design uses blocking UART transmission before rearming normal DMA.

Incoming data during this interval may be lost or may cause UART errors.

The experiment therefore does not establish lossless continuous reception.

The implementation is intended for controlled educational verification rather than production deployment.

The code excerpts describe the lab implementation provided for the experiment. The complete final project source was not independently reviewed during documentation preparation.

## 18. Relationship to Previous STM32 Labs

| Previous Lab | Related Concept |
|---|---|
| UART Polling Echo | Basic serial communication |
| UART Interrupt Echo | Asynchronous receive notification |
| EXTI + FreeRTOS Semaphore | Interrupt-to-application signaling |
| EXTI + FreeRTOS Queue | Structured event delivery |
| Queue Full + Drop Counter | Resource exhaustion and diagnostics |
| UART TX DMA | Asynchronous transmission |
| UART RX DMA Fixed-Length | Receive buffer and completion handling |
| UART RX DMA + IDLE | Variable-length reception events |

Lesson 06 extends the previous DMA experiments by introducing reception segmentation based on UART activity and buffer capacity.

## 19. Relevance to Embedded Linux and Device Drivers

The experiment introduces several concepts relevant to asynchronous driver development.

| STM32 Concept | Related Driver Concept |
|---|---|
| DMA receive buffer | DMA buffer management |
| UART IDLE event | Receive inactivity notification |
| DMA TC event | Transfer completion notification |
| Callback Size | Received-data length tracking |
| Receive event classification | Interrupt and event dispatch |
| DMA rearming | Transfer resubmission |
| Buffer ownership | Safe asynchronous data access |
| Diagnostic counters | Driver observability |
| Input timing differences | Test stimulus and transport behavior |
| Reception gap | Throughput and latency limitations |

STM32 HAL and Linux kernel drivers use different programming interfaces.

However, both require careful handling of asynchronous transfers, buffer lifetime, event notification, error conditions, and data ownership.

The distinction between transport-level events and application-level packet boundaries is particularly relevant to serial driver and communication protocol development.

## 20. Future Learning Direction

Potential follow-up experiments include:

1. UART RX Circular DMA.
2. DMA buffer-position tracking.
3. Ring-buffer management.
4. Half Transfer and Transfer Complete event handling.
5. Continuous reception with reduced rearm gaps.
6. Application-layer packet parsing.
7. UART error classification and recovery.
8. FreeRTOS task notification and queue integration.

These topics are outside the current lab verification scope.

## 21. Final Status

- UART Receive-to-IDLE DMA: PASS
- Single-byte IDLE reception: PASS
- Grouped-input IDLE reception: PASS — Aggregate evidence
- Full-buffer Transfer Complete reception: PASS
- Final DMA buffer integrity: PASS
- DMA rearming: PASS
- RX API errors: 0
- UART hardware errors: 0
- TX API errors: 0
- Verification platform: NUCLEO-F446RE
- Hardware verification date: 2026-12-09

This experiment successfully demonstrated UART Receive-to-IDLE DMA reception using normal DMA mode on the STM32F446RE.

Two different input methods produced different reception event distributions while transferring the same total number of bytes.

The experiment also verified full-buffer Transfer Complete handling, repeated DMA rearming, and correct final receive-buffer contents.

The results establish the foundation for future circular DMA, ring-buffer, and RTOS-based reception experiments.

---

**Final Result: PASS — Core Hardware Verification**