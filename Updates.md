---
### 2016/03/16

**This is an API breaking change**  
Commit: [5b3f1ddb1995747ab9c0108c2b57a75542ec7d56](https://github.com/Celtoys/Remotery/commit/5b3f1ddb1995747ab9c0108c2b57a75542ec7d56)

Support for sample aggregation has been added. If you have sampling similar to this:

```
ParentSample
   SampleA
   SampleB
   SampleA
   SampleB
   SampleA
```

CPU samples can now aggregate these into their uniquely-named samples by adding a second parameter, `flags` to the following API functions:

```
rmt_BeginCPUSample(name, flags)
rmt_BeginCPUSampleDynamic(namestr, flags)
rmt_ScopedCPUSample(name, flags)
```

To aggregate, specify this flag:

```
rmt_ScopedCPUSample(name, RMTSF_Aggregate);
```

Resulting in:

```
ParentSample
   SampleA
   SampleB
```

Otherwise just set flags to zero:

```
rmt_ScopedCPUSample(name, 0);
```

Keep in mind:

* Samples will only be aggregated with other samples that share the same parent.
* Aggregation is achieved by doing a linear search over already pushed samples. When using aggregate samples, keep the sibling count low.
* The start and end points on the timeline for aggregate samples represents the entire duration of all aggregated samples.
Non-aggregate samples in between this will be hidden (they will still be visible in the sample view, however).

---
### 2015/11/14

Previous behaviour was that if `RMT_ENABLED` was defined Remotery would be compiled into your program. If it wasn't defined, it wouldn't be added. The main [Remotery.h](https://github.com/Celtoys/Remotery/blob/master/lib/Remotery.h) header file had this defined by default requiring you to change the header file yourself to undefine it.

New behaviour always expects `RMT_ENABLED` to be defined. You can set it to 1 or 0 to compile/not-compile Remotery into your program. If `RMT_ENABLED` is not defined, its default will be 1.

Similar behaviour has been adopted for the other configuration macros for consistency. See [Remotery.h](https://github.com/Celtoys/Remotery/blob/master/lib/Remotery.h) for use.