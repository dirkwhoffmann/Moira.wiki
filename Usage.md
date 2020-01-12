# Usage

## Adding Moira

To integrate Moira into your own application, simply copy the contents of subfolder *Moira* to your application. All other files in this repository are only needed to create the test application.

## Creating a custom CPU

Moira follows basic C++ design principles which means that you create a custom CPU by sub-classing. A minimal custom CPU looks like this:

    #include "Moira.h"
    
    class CPU : public moira::Moira {

        u8 read8(u32 addr) override;
        u16 read16(u32 addr) override;
        void write8 (u32 addr, u8  val) override;
        void write16 (u32 addr, u16 val) override;
    };

*Moira* is an abstract class that requires the implementation of the four mentioned methods. These functions provide the basic functionality for transferring bytes or words between the CPU and memory. 

After the class has been instantiated, the CPU is ready to use. The following two API functions are the main entry points:  

- **void reset()**

  Initiates the CPU's internal reset procedure.

- **void execute()**

  Executes the CPU for one instruction. Make sure that the CPU has been reset before calling this function.

## Advanced memory management

Please keep in mind that during the reset process the Motorola 68000 CPU reads the initial stack pointer and program counter from memory. This means that your memory must be fully initialized before calling reset().  However, you can easily work around this restriction by implementing the following function in your subclass:

- **u16 read16OnReset(u32 *addr*)**

Once implemented, Moira accesses memory with this function during reset. Hence, the initial stack pointer and the program counter can be passed to the CPU even without memory being ready for operation.

The disassembler is subject to a similar problem. By default the disassembler calls *read16()* to grab data words from memory. This causes problems when reading certain memory locations triggers side effects (e.g. reading an OCS register on the Amiga). In Moira this problem can be avoided by redirecting all memory accessed of the disassembler to another function. This is done by implementing the following function:

- **u16 read16Dasm(u32 *addr*)**

If this function is implemented in your subclass, it should return the exact same values as the already implemented function *read16()* would. Only the side effects that would occur on real hardware are not carried out in 'read16Dasm()‘.

## Interrupts 

Interrupts of the Motorola 68000 CPU are controlled via three external pins. The values of these pins encode the so-called Interrupt Priority Level (IPL), ranging from 0 to 7. The IPL is set to 0 on reset and can be read and set using the following function:

- *** u8 getIPL()***
- 
Returns the current interrupt level set on the IPL pins.

 ***void setIPL(u8 level)***

Set the IPL pins to the specified value.


## Timing

Internally, Moira holds a variable called *clock* which counts the number of CPU cycles that have elapsed since power-up. To determine the execution time of certain instructions, you can query this variable as follows:

    i64 now = cpu.getClock()
     cpu.execute();
    I64 elapsedCycles = cpu.getClock() - now;

One of the key features of Moira is to provide information about the number of cycles that have passed between two bus accesses. This information is transmitted via callback function

- Void sync(int cycles)

 that is called each time the CPU accesses memory. The passed integer value indicates the number of cycles that have elapsed since the last call of this function. The default implementation simply adds up the passed cycle counts:

    virtual void sync(int cycles) 
    { 
        clock += cycles;  
    }

In vAmiga this function is utilized to emulate bus sharing between the CPU and coprocessor hardware. As soon as the CPU tries to access memory, vAmiga intercepts the access in the *sync()* function and emulates the external hardware up to the point in time the CPU has already reached. Later, when the actual memory access takes place, vAmiga can determine exactly whether the bus is blocked or not. If it is, the CPU is virtually suspended by increasing variable *clock* by a certain number of wait states.
