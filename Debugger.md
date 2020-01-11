# How to use the debugger

Moira comes with an integrated debugger that provides the following three basic functionalities:

- Setting breakpoints
- Setting watchpoints
- Recording all recently executed instructions in a ring buffer

## Breakpoints

The purpose of breakpoints is to monitor the execution of a program at certain memory addresses. As soon as the program counter reaches one of the monitored memory addresses, function

    void breakpointReached(u32 addr);

is executed. This virtual function does nothing by default, but can be overwritten freely in the derived CPU class. 

Breakpoints are managed via the `breakpoint` object, which is accessible through the `debugger` object. 

#### Examples:

- Set a breakpoint at address 0xE00000:

      cpu.debugger.breakpoints.addAt(0xE00000);

- Set a breakpoint at address 0xE00000 with a signal delay:

      cpu.debugger.breakpoints.addAt(0xFF0000, 4);

  The additional parameter forces to skip the breakpoint a certain of number of times. A value of 4, as in this example, means that the breakpoint is passed 4 times before the CPU signals that it has been reached.

- Remove the breakpoint at address 0xFF0000:

      cpu.debugger.breakpoints.removeAt(0xFF0000)


Breakpoints can be disabled temporarily without removing them entirely. 

#### Examples:

- Disable the breakpoint at address 0xFF0000:

      cpu.debugger.breakpoints.disableAt(0xFF0000);

- Reactivate the breakpoint at address 0xFF0000: 

      cpu.debugger.breakpoints.enableAt(0xFF0000);

Breakpoints can be utilized to emulate the well-known single-stepping features *step into* and *stop over*. The Debugger provides the following two functions for this purpose:

    void stepInto();

This function sets a breakpoint on the instruction that is going to be executed next. The breakpoint is *soft* which means that it is deleted automatically when reached. 

    void stepOver();

This function sets a soft breakpoint on the instruction that is next to the currently executed instruction in memory.  Note: If the current instruction performs a jump, this instruction might never be reached. 

## Watchpoints

Watchpoints are used to monitor read and write accesses to certain memory addresses. As soon as a monitored memory address is read or written, function

    void watchpointReached(u32 addr);

is executed. This virtual function does nothing by default, but can be overwritten freely in the derived CPU class. 

Watchpoints are managed via the `watchpoint` object, which is accessible through the `debugger` object. 

#### Examples:

- Set a watchpoint at address 0xFFC180:       

      cpu.debugger.watchpoints.addAt(0xFFC180);

- Remove the watchpoint at address 0xFFC180:    

      cpu.debugger.watchpoints.removeAt(0xFFC180);

Similar to breakpoints, watchpoints can also be delayed or temporarily deactivated. 

## Logging

Moira provides a logging mode that can be turned on and off via the following function calls:

    debugger.enableLogging()
    debugger.disableLogging()

When logging is enabled, Moira writes the contents of all registers to a log buffer. The log buffer is a ring buffer whose capacity is determined at compile time by a preprocessor constant in `MoiraConfig.h`. The default capacity is 256:

    #define LOG_BUFFER_CAPACITY 256

The `debugger` object provides API functions for querying the number of records stores in the buffer, reading a record, and clearing the buffer.

#### Examples:

- Start over with a clean log buffer:

      debugger.clearLog()

- Determine the number of entries stored in the log buffer:

      debugger.loggedInstructions()

  If the emulator has run for a few cycles, the return value is 'LOG_BUFFER_CAPACITY' and does not change thereafter. 

- Read the most recently recorded entry from the log buffer

      debugger.logEntry(0)

  Increasing values of the passed integer move us further back in time.

- Read the oldest recorded entry from the log buffer

      debugger.logEntry(debugger.loggedInstructions() - 1)

  Instead of function `logEntry()`, function `logEntryAbs()` can be called which addresses the log buffer in reversed order. I.e., `logEntryAbs(0)` returns the oldest entry from the buffer.


