# MOD 12 Counter: Top Module (`top`)

The top module ties the whole testbench together. It imports the package, generates the clock, instantiates the interface and the DUV, selects the number of transactions from a plusarg, and runs the test.

## Structure

### Declarations

| Name       | Type                | Purpose                                  |
|------------|---------------------|------------------------------------------|
| `clk`      | `reg`               | Clock                                    |
| `duv_if`   | `count_if`          | Interface instance, clocked by `clk`     |
| `test_h`   | `test`              | Handle to the test class                 |
| `DUV`      | `mod_12_counter`    | RTL instance (design under verification) |

### DUV connections

| RTL port   | Connected to        |
|------------|---------------------|
| `clk`      | `clk`               |
| `rst`      | `duv_if.rst`        |
| `data_in`  | `duv_if.datain`     |
| `load`     | `duv_if.load`       |
| `mode`     | `duv_if.mode`       |
| `data_out` | `duv_if.dataout`    |

### Initial blocks

| Block              | Purpose                                                                                       |
|--------------------|-----------------------------------------------------------------------------------------------|
| Clock generation   | Starts `clk` at 0 and toggles it every 10 time units (period of 20).                          |
| Waveform dump      | Under `` `ifdef VCS ``, dumps all signals in `top` to an FSDB file with `$fsdbDumpvars`.      |
| Test control       | Sets `no_of_transactions` from a plusarg, then creates the test, calls `build()` and `run()`, and finishes the simulation. |
| Commented-out block| An earlier version that ran separate tests per plusarg. It is disabled (see Notes).           |

### Plusargs

| Plusarg    | `no_of_transactions` | Purpose          |
|------------|----------------------|------------------|
| `+TEST1`   | 100                  | Short sanity test|
| `+TEST2`   | 500                  | Medium test      |
| `+TEST3`   | 1000                 | Full regression  |
| none       | 1000                 | Default          |

Example: `+TEST1` on the simulator command line runs 100 transactions.

## Simulation flow

```
 set no_of_transactions (plusarg)
        │
 test_h = new(duv_if, duv_if, duv_if)
        │
 test_h.build()   -> creates env, components, mailboxes
        │
 test_h.run()     -> start, wait for DONE, report
        │
 $finish
```

## Notes

- **Plusarg overrides the package default:** `count_pkg` sets `no_of_transactions` to 1, but this module overwrites it before the test is created, so the default run is 1000 transactions.
- **Interface passed three times:** `duv_if` is passed for the driver, write monitor and read monitor arguments. Each class selects its own modport (`DR_MOD`, `WR_MOD`, `RD_MOD`) through its virtual interface type.
- **Commented-out block:** it had `$finish` after each plusarg check, so the second and third tests could never run. The active block below it fixes this by choosing the count first and running one test.
- **Name in `test.md`:** the usage example there uses `DUV_IF`. In your code the instance is named `duv_if`.

## Source code

```systemverilog
//////////TOP MODULE FOR THE MOD 12 COUNTER//////

module top;
        import count_pkg::*;// PACKAGE DECLARATION

        // CLOCK GENERATION AND DECLERATION
        reg clk;
        count_if duv_if(clk);

        test test_h;// TEST HANDLE

//      test_extnd ex_test_h;

        // DUT CONECTION TO RTL
        mod_12_counter DUV (.clk(clk),.rst(duv_if.rst),.data_in(duv_if.datain),.load(duv_if.load),.mode(duv_if.mode),.data_out(duv_if.dataout));

        initial begin
                clk=1'b0;
                forever
                #10 clk=~clk;
        end
/*
        initial begin
                if($test$plusargs("TEST1")) begin
                        no_of_transactions=1000;
                        test_h=new(duv_if,duv_if,duv_if);
                        test_h.build();
                        test_h.run();
                        //$finish;
                end
                $finish;
                if($test$plusargs("TEST2")) begin
                        no_of_transactions=1000;
                        test_h=new(duv_if,duv_if,duv_if);
                        test_h.build();
                        test_h.run();
                //      $finish;
                end
                $finish;
                if($test$plusargs("TEST3")) begin
                        no_of_transactions=1000;
                        test_h=new(duv_if,duv_if,duv_if);
                        test_h.build();
                        test_h.run();
                //      $finish;
                end
                $finish;
        end*/

        initial begin
                `ifdef VCS
                $fsdbDumpvars(0,top);
                `endif
        end

        initial begin
            if($test$plusargs("TEST1"))
              no_of_transactions = 100;     // short sanity test
            else if($test$plusargs("TEST2"))
              no_of_transactions = 500;     // medium test
            else if($test$plusargs("TEST3"))
              no_of_transactions = 1000;    // full regression
            else
              no_of_transactions = 1000;    // default if no plusarg given

            test_h = new(duv_if, duv_if, duv_if);
            test_h.build();
            test_h.run();
            $finish;                        // runs once, after the selected test completes
        end

endmodule
```
