# Goals

1. Clean design and helpful documentation
2. Be extensible to new platforms/architectures while still providing a common set of features
3. Be a foundation that other dynamic analysis tools can be built on top of
4. Provide debugging support for the Rust language (?)

# Features

[x] executing and attaching to processes    
[x] read and write to process memory    
[x] access registers (x86_64)    
[x] set/remove/stop at software breakpoints    
[] implement command args   
[] load config file    
[] command aliases    
[] load ELF data    
[] server    
[] load DWARF info to support source debugging    
[] webclient    

## Command List

[x] help    
[x] break    
[x] continue    
[x] memory    
[x] stepi    
[] print    
[x] disable/enable breakpoint    
[] clear    
[] attach    
[] detach    
[] args    
[] backtrace    
[x] regs    
[] procinfo    
[] plt    
[] aslr    
[] vmmap    

