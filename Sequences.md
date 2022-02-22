
# WORK IN PROGRESS

## Sequences With Goto?
```C++
sequence@(Clk) //Positive edge of Clk
{
State1:
    A <= 1;
    B <= 0;
    C <= 0;
    D <= 0;
    E <= 0;

    @(); //Wait for Clk pulse

State2:
    A <= 0;
    B <= 1;

    @(cond1) goto State1;
    @(cond2) goto State4;

State3:
    B <= 0;
    C <= 1;
    D <= 1;
    Q = 1; //Assign to 1 during this state

    @(cond1) goto State1;
    @(cond2) goto State2;
    @(); //Default transition on next clock

State4:
    C <= 0;
    E <= 1;
}
```

## Sequences With Goto?
```C++
sequence@(Clk) //Positive edge of Clk
{
@State1:
    A <= 1;
    B <= 0;
    C <= 0;
    D <= 0;
    E <= 0;

    goto State2; //Wait for Clk pulse

@State2:
    A <= 0;
    B <= 1;

    if (cond1) { goto State1; }
    if (cond2) { goto State4; }

@State3:
    B <= 0;
    C <= 1;
    D <= 1;
    Q = 1; //Assign to 1 during this state

    goto State4; //Default transition on next clock. Must be placed due to overriding rule
    if (cond1) { goto State1; }
    if (cond2) { goto State2; }

@State4
    C <= 0;
    E <= 1;

    goto State1;
}
```


<br>

## Sequences With Once/Loop/Exit?
WIP

