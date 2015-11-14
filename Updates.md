### 2015/11/14

Previous behaviour was that if `RMT_ENABLED` was defined Remotery would be compiled into your program. If it wasn't defined, it wouldn't be added. The main [Remotery.h](https://github.com/Celtoys/Remotery/blob/master/lib/Remotery.h) header file had this defined by default requiring you to change the header file yourself to undefine it.

New behaviour always expects `RMT_ENABLED` to be defined. You can set it to 1 or 0 to compile/not-compile Remotery into your program. If `RMT_ENABLED` is not defined, its default will be 1.

Similar behaviour has been adopted for the other configuration macros for consistency. See [Remotery.h](https://github.com/Celtoys/Remotery/blob/master/lib/Remotery.h) for use.