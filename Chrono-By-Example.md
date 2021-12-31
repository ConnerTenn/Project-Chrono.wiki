# First Module

A module is created with the module name, followed by the input/output list, and then the code block.

```
FirstExample(
    in Clk,
    out Constant)
{
    Constant = 1;
}
```

Inside there are 2 signals declared. <br>
An input named Clk, and an output named Constant.

The variable named constant is assigned to a value of 1;


<br>

# Counter

An example of how a simple counter can be created in Chrono

```
Counter(
    in Clk,
    out reg [7:0] Counter@(Clk))
{
    Counter <= Counter + 1;
}
```

Here the Counter is defined as an 8 bit register (with bit 7 being the MSB and bit 0 being the LSB). The register is synchronous to the positive edge of Clk.

Because `Counter` is a register, the synchronous assignment operator (`<=`) must be used.

At the positive edge of every clock, `Counter` will be assigned to the value of `Counter + 1`. This describes a simple counter where, where `Counter` increments ever clock pulse.

Once the counter reaches it's maximum value (255), it will overflow and wrap around back to 0.


