# STM32 UART RX DMA Lab — Fixed-Length Reception

- **Project:** STM32 Renaissance — Lesson 05
- **Board:** NUCLEO-F446RE
- **MCU:** STM32F446RET6
- **Development Environment:** STM32CubeIDE
- **Framework:** STM32 HAL
- **Scheduled Lesson Date:** 2026-12-02
- **Hardware Verification Date:** 2026-12-05
- **Status:** PASS — Hardware Verification

## 1. Objective

This lab demonstrates fixed-length UART reception using Direct Memory Access (DMA) on the STM32F446RE microcontroller.

The primary objectives are to:

- Configure USART2 RX DMA in normal mode.
- Receive fixed-length data without blocking the application.
- Observe the DMA remaining transfer counter (NDTR).
- Detect reception completion through an interrupt-driven callback.
- Rearm DMA after processing a completed receive buffer.
- Verify partial reception behavior.
- Monitor API and hardware error counters.
- Understand the limitations of fixed-length DMA reception.

This experiment extends the previous UART TX DMA lab by introducing peripheral-to-memory data transfer and receive-buffer management.

FreeRTOS and UART IDLE detection are intentionally excluded from this experiment.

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
| Serial interface | ST-LINK Virtual COM Port |
| COM port | COM3 |
| Serial terminal | MobaXterm |
| Debug interface | ST-LINK / SWD |
| DMA mode | Normal |
| Receive buffer size | 4 bytes |
| RTOS | Not used |

## 3. DMA Configuration

USART2 RX is configured for peripheral-to-memory DMA transfer.

| Parameter | Configuration |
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
| Priority | Low |
| FIFO mode | Disabled |

### 3.1 Interrupt Configuration

The intended interrupt configuration includes:

- DMA1 Stream 5 global interrupt
- USART2 global interrupt

The DMA interrupt handles DMA transfer events, while the USART interrupt supports UART-related events, including hardware error handling.

### 3.2 Initialization Sequence

The peripheral initialization sequence is:

```c
MX_GPIO_Init();
MX_DMA_Init();
MX_USART2_UART_Init();
```

The DMA subsystem is initialized before the UART peripheral.

This initialization sequence was visible in the hardware verification screenshot.

## 4. System Architecture

### 4.1 Receive Data Path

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
SRAM Receive Buffer
```

The DMA controller transfers received UART data directly into the configured SRAM buffer.

The CPU does not need to read each received byte individually.

### 4.2 Reception Completion Path

```text
ArmRxDMA()
     |
     v
HAL_UART_Receive_DMA()
     |
     v
DMA Reception Active
     |
     v
NDTR Decreases
     |
     v
NDTR Reaches Zero
     |
     v
DMA Transfer Complete Interrupt
     |
     v
HAL_UART_RxCpltCallback()
     |
     v
rxDoneFlag = 1
     |
     v
Main Loop Processes Buffer
     |
     v
Rearm DMA
     |
     v
Wait for Next Reception
```

This diagram represents the intended application and HAL operation rather than a measured hardware timing trace.

## 5. Firmware Implementation

### 5.1 Receive Buffer and Diagnostic Variables

```c
#define RX_SIZE 4U

static uint8_t rxBuffer[RX_SIZE];

volatile uint8_t rxDoneFlag = 0;

volatile uint32_t rxArmCount = 0;
volatile uint32_t rxDoneCount = 0;
volatile uint32_t rxRemaining = 0;
volatile uint32_t rxApiErrorCount = 0;
volatile uint32_t rxHwErrorCount = 0;
```

The receive buffer uses static storage duration to ensure that its memory remains valid during asynchronous DMA reception.

### 5.2 Diagnostic Counter Definitions

| Variable | Purpose |
|---|---|
| `rxArmCount` | Number of successful DMA reception requests |
| `rxDoneCount` | Number of reception-completion callbacks |
| `rxRemaining` | Remaining DMA transfer count |
| `rxApiErrorCount` | Unexpected HAL API return states |
| `rxHwErrorCount` | UART error callback occurrences |
| `rxDoneFlag` | Notification of a completed receive buffer |

The diagnostic variables are monitored using STM32CubeIDE Live Expressions.

### 5.3 DMA Reception Initialization

```c
static void ArmRxDMA(void)
{
    HAL_StatusTypeDef status;

    status = HAL_UART_Receive_DMA(
        &huart2,
        rxBuffer,
        RX_SIZE
    );

    if (status == HAL_OK)
    {
        rxArmCount++;
    }
    else
    {
        rxApiErrorCount++;
    }
}
```

The function initiates a non-blocking DMA reception request for four bytes.

The initial reception is started after peripheral initialization:

```c
ArmRxDMA();
```

### 5.4 Reception Completion Callback

```c
void HAL_UART_RxCpltCallback(
    UART_HandleTypeDef *huart)
{
    if (huart->Instance == USART2)
    {
        rxDoneCount++;
        rxDoneFlag = 1;
    }
}
```

The callback performs minimal processing.

It records the completion event and notifies the main loop without performing blocking UART operations inside the interrupt context.

### 5.5 UART Error Callback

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

This callback provides basic visibility into UART errors reported through the HAL error-handling path.

Automatic error recovery is outside the scope of this experiment.

### 5.6 Main Loop

```c
rxRemaining =
    __HAL_DMA_GET_COUNTER(huart2.hdmarx);

if ((rxDoneFlag != 0U) &&
    (rxApiErrorCount == 0U) &&
    (rxHwErrorCount == 0U))
{
    rxDoneFlag = 0;

    uint8_t reply[] = "RX: ....\r\n";

    for (uint32_t i = 0; i < RX_SIZE; i++)
    {
        reply[4U + i] = rxBuffer[i];
    }

    /* Rearm for the next reception */
    ArmRxDMA();

    /* Display the completed frame */
    if (HAL_UART_Transmit(
            &huart2,
            reply,
            sizeof(reply) - 1U,
            100U) != HAL_OK)
    {
        rxApiErrorCount++;
    }
}
```

The completed receive buffer is copied into a separate reply buffer before DMA is rearmed.

This prevents the next DMA reception from overwriting the data currently being prepared for transmission.

Blocking UART transmission is used only to simplify the verification output.

The receive operation itself remains DMA-based and non-blocking.

### 5.7 Fixed-Length Buffer Handling

The receive buffer is treated as a four-byte data array rather than a null-terminated C string.

The implementation deliberately avoids:

```c
strlen((char *)rxBuffer);
```

A DMA receive buffer does not automatically contain a terminating null character.

Using explicit buffer lengths avoids reading beyond the valid received data.

## 6. Test A — Fixed-Length Reception

### 6.1 Test Procedure

1. Build the firmware.
2. Download the firmware to the NUCLEO-F446RE.
3. Start the application.
4. Open COM3 using MobaXterm.
5. Send four characters without additional CR or LF characters.
6. Observe the UART response.
7. Monitor the diagnostic variables using Live Expressions.

### 6.2 Actual UART Output

Two consecutive `ABCD` receptions were captured:

```text
RX: ABCD
RX: ABCD
```

### 6.3 Observed Diagnostic Counters

| Variable | Hexadecimal | Decimal |
|---|---|---|
| `rxArmCount` | 0x3 | 3 |
| `rxDoneCount` | 0x2 | 2 |
| `rxRemaining` | 0x4 | 4 |
| `rxApiErrorCount` | 0x0 | 0 |
| `rxHwErrorCount` | 0x0 | 0 |

Two complete four-byte messages were received and processed.

DMA was successfully rearmed after each completed reception.

The remaining transfer count returned to four, indicating that the next receive operation was ready.

**Result: PASS**

## 7. Test B — Partial Reception Boundary Test

### 7.1 Test Objective

Verify that fixed-length DMA reception does not complete prematurely when fewer than four bytes are received.

### 7.2 Test Procedure

After the two successful `ABCD` receptions, send only:

```text
XY
```

Observe the DMA remaining transfer counter before sending the remaining bytes.

The expected remaining transfer count is:

```text
NDTR = 4 - 2 = 2
```

### 7.3 Observed Partial Reception Result

The operator confirmed through STM32CubeIDE Live Expressions that:

```text
rxRemaining = 2
```

This observation was made directly during hardware testing.

No screenshot was captured for this intermediate state.

The observation confirms that two bytes remained to be transferred after receiving `XY`.

The intermediate values of the other diagnostic counters were not separately recorded.

### 7.4 Complete the Receive Buffer

Send the remaining two characters:

```text
Z!
```

The completed four-byte message is:

```text
XYZ!
```

### 7.5 Actual UART Output

```text
RX: ABCD
RX: ABCD
RX: XYZ!
```

The final response confirms that the partial data and subsequent data were combined into the expected four-byte receive buffer.

### 7.6 Final Diagnostic Counters

| Variable | Hexadecimal | Decimal |
|---|---|---|
| `rxArmCount` | 0x4 | 4 |
| `rxDoneCount` | 0x3 | 3 |
| `rxRemaining` | 0x4 | 4 |
| `rxApiErrorCount` | 0x0 | 0 |
| `rxHwErrorCount` | 0x0 | 0 |

The final counter values and UART output were captured in a hardware verification screenshot.

**Result: PASS — Partial Reception and Subsequent Completion**

## 8. Hardware Verification Summary

**Verification date:** 2026-12-05

### 8.1 Observed Counter Comparison

| Variable | After Two ABCD Messages | After XYZ! Message |
|---|---|---|
| `rxArmCount` | 3 | 4 |
| `rxDoneCount` | 2 | 3 |
| `rxRemaining` | 4 | 4 |
| `rxApiErrorCount` | 0 | 0 |
| `rxHwErrorCount` | 0 | 0 |
| Completed receive buffers | 2 | 3 |
| Completed received bytes | 8 | 12 |

A total of three complete receive buffers containing twelve bytes were observed during the captured verification interval.

No API errors or UART error callback occurrences were recorded by the implemented counters.

### 8.2 Receive State Consistency

During a stable state after successful DMA rearming:

```text
rxArmCount = rxDoneCount + 1
```

Observed results:

```text
First screenshot:
3 = 2 + 1

Second screenshot:
4 = 3 + 1
```

The observed counter relationship is consistent with one initial reception request followed by one successful rearm operation after each completed receive buffer.

This relationship is not necessarily maintained during transient states between reception completion and rearming, or when an error occurs.

### 8.3 Verification Results

| Verification Item | Result | Evidence |
|---|---|---|
| Firmware compilation | PASS | Build console |
| Zero compiler errors and warnings | PASS | Build console |
| Firmware download and verification | PASS | Debug console |
| Fixed-length reception | PASS | UART terminal |
| Consecutive ABCD reception | PASS | Screenshot |
| RX completion callback | PASS | Debugger counters |
| Partial reception with NDTR = 2 | PASS | Operator observation |
| Completion of XYZ! message | PASS | Screenshot |
| DMA rearming | PASS | Debugger counters |
| API error count equals zero | PASS | Screenshot |
| Hardware error count equals zero | PASS | Screenshot |

**Final Result: PASS — Hardware Verification**

## 9. Troubleshooting and Recovery Record

### 9.1 Initial Symptom

During the initial debugging attempt, STM32CubeIDE displayed the following error:

```text
No ST-LINK detected!
Please connect ST-LINK and restart the debug session.
```

The firmware had already compiled successfully:

```text
Build Finished. 0 errors, 0 warnings.
```

The failure occurred during debugger initialization rather than during firmware compilation.

### 9.2 Windows Device Enumeration

Windows Device Manager recognized the following serial interface:

```text
STMicroelectronics STLink Virtual COM Port (COM3)
```

This confirmed that the Virtual COM Port interface was enumerated by Windows.

However, the presence of a Virtual COM Port does not independently guarantee that the ST-LINK debug interface is available to STM32CubeIDE.

The ST-LINK/V2-1 provides multiple USB interfaces, including serial communication and debugging functionality.

### 9.3 Independent Hardware Verification

STM32CubeProgrammer was used to isolate the failure.

The following connection parameters were observed:

| Parameter | Observed Result |
|---|---|
| Debug probe | ST-LINK |
| ST-LINK serial number | Detected |
| ST-LINK firmware | V2J47M34 |
| Target board | NUCLEO-F446RE |
| Target voltage | Approximately 3.25–3.26 V |
| Debug interface | SWD |
| SWD frequency | 4000 kHz |
| Device ID | 0x421 |
| Revision | Rev A |
| Connection mode | Normal |
| Reset mode | Software reset |

The tool successfully connected to the target and read 1024 bytes of Flash memory starting at:

```text
0x08000000
```

The programmer log reported:

```text
Data read successfully
```

This independently verified successful communication through the ST-LINK and SWD interfaces at the time of testing.

### 9.4 Flash Memory Inspection

The first two 32-bit words observed at the beginning of Flash were:

| Address | Value |
|---|---|
| `0x08000000` | `0x20020000` |
| `0x08000004` | `0x08000A51` |

These values are consistent with the initial stack pointer and reset vector entries of a Cortex-M vector table.

The Flash read was used as evidence of successful target communication.

It was not used to identify or validate the newly built RX DMA firmware.

### 9.5 Debug Configuration Review

The STM32CubeIDE debug configuration was inspected.

| Parameter | Observed Configuration |
|---|---|
| Project | F446RE_UART_RX_DMA_Lab |
| Application | Debug/F446RE_UART_RX_DMA_Lab.elf |
| GDB server | Local ST-LINK GDB server |
| Interface | SWD |
| Specific ST-LINK serial number | Disabled |
| SWD frequency | Auto |
| Access port | 0 — Cortex-M4 |
| Reset behavior | Connect under reset |
| Shared ST-LINK | Disabled |
| Live Expressions | Enabled |
| Flash download verification | Enabled |
| Download image | Enabled |
| Load symbols | Enabled |
| Initial breakpoint | main |

No obvious configuration mismatch was identified during the review.

The configured ELF belonged to the correct RX DMA project.

### 9.6 Fault Isolation Summary

```text
Firmware Build
    |
    +-- PASS
    |
STM32CubeIDE Debug Initialization
    |
    +-- FAIL: No ST-LINK detected
    |
Independent STM32CubeProgrammer Test
    |
    +-- ST-LINK Detection: PASS
    +-- Target Voltage: PASS
    +-- SWD Connection: PASS
    +-- Flash Read: PASS
    |
Debug Configuration Review
    |
    +-- No obvious mismatch identified
    |
Windows Restart
    |
    +-- Debug Connection Recovered
    +-- Firmware Download: PASS
    +-- RX DMA Verification: PASS
```

### 9.7 Recovery Action

The Windows host computer was restarted.

After restarting, STM32CubeIDE successfully established a debug session and downloaded the RX DMA firmware.

The debug console reported:

```text
Download verified successfully
```

UART RX DMA functionality was subsequently verified on the physical development board.

### 9.8 Root Cause Assessment

The exact root cause was not established.

Possible contributing factors include:

- Temporary USB device enumeration issues.
- Host-side ST-LINK driver state.
- Residual debugger or GDB server processes.
- Temporary debug probe resource contention.
- Host software initialization issues.

These are hypotheses rather than confirmed causes.

A Windows restart resets multiple host-side software and device states simultaneously. Therefore, successful recovery alone does not identify the specific failing component.

### 9.9 Troubleshooting Conclusion

| Item | Result |
|---|---|
| Initial symptom | ST-LINK detection failure |
| Firmware build | PASS |
| Independent probe detection | PASS |
| Independent SWD communication | PASS |
| Independent Flash read | PASS |
| Debug configuration review | No obvious mismatch |
| Effective recovery action | Windows restart |
| Recovery verification | PASS |
| Confirmed root cause | Unknown |

**Troubleshooting Status: Recovered — Root Cause Unconfirmed**

The independent programmer test was particularly useful because it narrowed the investigation without requiring speculative firmware modifications.

## 10. Key Technical Findings

### 10.1 DMA Remaining Transfer Counter

The DMA NDTR register represents the number of remaining data items in the configured transfer.

For this experiment:

```text
Initial NDTR = 4
Received bytes = 2
Remaining NDTR = 2
```

Because the configured peripheral and memory data widths are both one byte, the remaining item count corresponds to the remaining byte count.

The remaining transfer counter can be inspected using:

```c
__HAL_DMA_GET_COUNTER(huart2.hdmarx);
```

### 10.2 Fixed-Length Reception

Normal fixed-length DMA reception is configured to complete after the requested number of data items has been transferred.

Receiving fewer bytes does not automatically complete the configured transfer merely because the UART becomes idle.

This behavior motivates the use of UART IDLE detection when receiving variable-length data.

### 10.3 DMA Rearming

In normal DMA mode, the receive operation must be restarted after completion.

The application performs the following sequence:

```text
Receive Complete
       |
       v
Copy Completed Data
       |
       v
Rearm DMA
       |
       v
Process or Display Data
```

The separate reply buffer allows the application to preserve the completed data while preparing the receive buffer for another DMA operation.

### 10.4 Buffer Ownership

While DMA reception is active, the DMA controller can modify the receive buffer asynchronously.

The application must distinguish between:

- A buffer currently owned by the active DMA reception.
- A completed buffer ready for application processing.
- A buffer that has been rearmed for another reception.

Incorrect buffer ownership can lead to overwritten data or inconsistent application results.

### 10.5 Interrupt-driven Notification

The reception-completion callback provides an asynchronous event notification.

In this experiment, the notification is implemented using a flag and diagnostic counter.

Future implementations may use RTOS synchronization mechanisms such as:

- Binary semaphores.
- Task notifications.
- Event flags.
- Message queues.

### 10.6 Error Handling

The implemented error counters provide basic visibility into unexpected API results and UART error callbacks.

The current application does not automatically recover from an error condition.

Production firmware would require additional error classification, recovery procedures, and timeout handling.

## 11. Relationship to Previous Labs

| Previous Lab | Related Concept |
|---|---|
| UART Polling Echo | Basic UART communication |
| UART Interrupt Echo | Interrupt-driven reception |
| EXTI + FreeRTOS Semaphore | Event notification |
| EXTI + FreeRTOS Queue | Structured event delivery |
| Queue Full + Drop Counter | Resource exhaustion handling |
| UART TX DMA | Asynchronous memory-to-peripheral transfer |
| UART RX DMA | Asynchronous peripheral-to-memory transfer |

The previous UART TX DMA experiment verified transmission completion and busy-state handling.

This experiment extends the learning path to receive-buffer management, transfer-length tracking, and repeated DMA reception.

## 12. Limitations

The following were not evaluated:

- UART IDLE line detection.
- Variable-length reception.
- Circular DMA operation.
- DMA half-transfer processing.
- Continuous high-speed UART reception.
- Maximum sustained throughput.
- Receive overrun error injection.
- Automatic UART or DMA error recovery.
- Long-duration reliability.
- Logic analyzer timing measurements.
- CPU utilization measurements.
- FreeRTOS synchronization.
- Concurrent receive-buffer consumers.

Normal DMA mode introduces a potential reception gap between transfer completion and successful rearming.

The current experiment uses controlled, low-rate serial input and does not establish lossless continuous reception.

The intermediate NDTR value of two was confirmed by the operator but was not captured in a screenshot.

The implementation and CubeMX configuration descriptions follow the planned lab setup. The actual project source and complete `.ioc` configuration were not independently audited during documentation preparation.

## 13. Relevance to Embedded Linux and Device Drivers

This experiment introduces several concepts applicable to embedded Linux driver development:

| STM32 Concept | Related Linux Driver Concept |
|---|---|
| DMA receive buffer | DMA buffer management |
| NDTR | Transfer residue and progress tracking |
| DMA completion interrupt | Asynchronous completion notification |
| Receive-completion flag | Event synchronization |
| DMA rearming | Transfer resubmission |
| UART error callback | Driver error reporting |
| Buffer ownership | Safe asynchronous data access |
| ST-LINK troubleshooting | Layered hardware/software fault isolation |

Although STM32 HAL and Linux kernel driver APIs use different interfaces, both require careful management of asynchronous operations, buffer ownership, completion events, and error conditions.

## 14. Future Learning Direction

Potential follow-up experiments include:

1. UART RX DMA with IDLE line detection.
2. Variable-length UART reception.
3. DMA event-type handling.
4. Circular DMA reception.
5. Ring-buffer management.
6. UART error recovery.
7. FreeRTOS task synchronization with DMA completion.
8. Queue-based UART receive processing.

These experiments are outside the current verification scope.

## 15. Final Status

- **Fixed-Length UART RX DMA:** PASS
- **Partial Reception Boundary Test:** PASS
- **DMA Rearming:** PASS
- **API Error Counter:** 0
- **Hardware Error Counter:** 0
- **ST-LINK Debug Connection:** Recovered
- **ST-LINK Failure Root Cause:** Unconfirmed
- **Hardware Verification Date:** 2026-12-05

This experiment successfully demonstrated fixed-length UART DMA reception, partial transfer observation, interrupt-driven completion, and repeated reception on the NUCLEO-F446RE.

The troubleshooting process also demonstrated the value of independent hardware verification and systematic fault isolation.

---

**Final Result: PASS — Hardware Verification**