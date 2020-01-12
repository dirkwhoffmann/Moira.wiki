## Overview

Moira’s built-in debug features include setting breakpoints, setting watchpoints, and logging the instruction stream. All API calls to the debugger are handled through the *debugger* object which is a public member of the Moira class.

## Breakpoints

If one or more breakpoints are set, Moira monitors the program counter. As soon as one of the monitored memory addresses is reached, function

- **void breakpointReached(u32 addr)**

is invoked. The functions has an empty function body per default and needs to be overwritten in your sub-class. 

All API calls to the debugger are handled through the *breakpoints* object which is a public member of the *debugger* object.

- **debugger.breakpoints.addAt(u32 *addr*, int *skip* = 0)**
    
    Adds a breakpoint at the specified address. If the additional parameter *skip* is provided, Moira will ignore the first *skip* hits of the breakpoint at the specified address.

- **debugger.breakpints.addAt(u32 *addr*)**

   Remove the breakpoint at the specified address.

- **debugger.breakpoints.disableAt(u32 *addr*)**

    Disables the breakpoint at the specified address. A disabled breakpoint is kept in the breakpoint list, but can never trigger.

- **debugger.breakpoints.reableAt(u32 *addr*)**

    Reenables the breakpoint at the specified address. 

- **void debugger.breakpoints.stepInto()**

   This function sets a breakpoint on the instruction that is going to be executed next. The breakpoint is *soft* which means that it is deleted automatically when reached. 

- **void debugger.breakpoints.stepOver()**

This function sets a soft breakpoint on the instruction that is next to the currently executed instruction in memory.  Note: If the current instruction performs a jump, this instruction might never be reached. 

## Watchpoints

If one or more watchpoints are set, Moira monitors all reads and writes from or to memory. As soon as one of the monitored addresses is accessed, function

- **void watchpointReached(u32 *addr*)**

Is invoked. This functions has an empty function body per default and needs to be overwritten in your sub-class. 

All API calls to the debugger are handled through the `breakpoints` object which is a public member of the debugger object.

- **debugger.watchpoints.addAt(u32 *addr*)**
    
    Adds a watchpoint at the specified address.

- **debugger.watchpoints.addAt(u32 *addr*)**

    Remove the watchpoint at the specified address.

- **debugger.watchpoints.disableAt(u32 *addr*)**

    Disables the watchpoint at the specified address. A disabled watchpoint is kept in the watchpoint list, but can never trigger.

- **debugger.watchpoints.reableAt(u32 *addr*)**

    Reenables the watchpoint at the specified address. 

## Logging

Moira provides a logging mode that allows to record the instruction stream. If logging is enabled, the contents of all registers is recorded prior to executing an instruction. The logged information is stored inside a *log buffer*. The log buffer is a ring buffer whose capacity is determined at compile time by a preprocessor constant. The default capacity is 256:

- **#define LOG_BUFFER_CAPACITY 256**

All API calls to the debugger are handled through the `debugger` object.

- **debugger.enableLogging()**

    Turns logging on. 

- **debugger.disableLogging()**

    Turns logging off. 

- **debugger.loggedInstructions()**

    Returns the number of records stored in the log buffer. If the emulator has run for a few cycles, the return value is *LOG_BUFFER_CAPACITY* and does not change thereafter. 

-  **debugger.clearLog()**

    Start over with a clean log buffer.

- **debugger.logEntry(*n*)**

    Read an entry from the log buffer where *n* = 0 specifies the most recently recorded entry. 

- **debugger.logEntryAbs(*n*)**

    Same as *logEntry(*n*)* with reversed addressing. When called with *n* = 0, the oldest record will be read from the log buffer.

