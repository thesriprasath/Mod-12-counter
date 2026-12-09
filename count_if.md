# MOD 12 Counter: Interface (`count_if`)

The interface bundles all the DUV signals together, and provides a separate clocking block and modport for each testbench component (driver, write monitor, read monitor). The clocking blocks make sure signals are driven and sampled with proper timing relative to the clock, which avoids race conditions.

## Signals

| Signal    | Type          | Direction (w.r.t. DUV) | Purpose                    |
|-----------|---------------|------------------------|----------------------------|
| `clk`     | `input bit`   | Input (port of interface) | Clock for the interface |
| `datain`  | `logic [3:0]` | Input                  | Data to load into counter  |
| `dataout` | `logic [3:0]` | Output                 | Counter output             |
| `rst`     | `logic`       | Input                  | Reset                      |
| `mode`    | `logic`       | Input                  | Up/down mode select        |
| `load`    | `logic`       | Input                  | Load control               |

## Clocking blocks

All three clocking blocks are triggered on `posedge clk` and use `default input #1 output #1`, so inputs are sampled 1 time unit before the clock edge and outputs are driven 1 time unit after it.

| Clocking block | Used by       | Signals                         | Direction |
|----------------|---------------|---------------------------------|-----------|
| `dr_cb`        | Driver        | `rst`, `load`, `mode`, `datain` | `output`  |
| `wr_cb`        | Write monitor | `rst`, `load`, `mode`, `datain` | `input`   |
| `rd_cb`        | Read monitor  | `dataout`                       | `input`   |

## Modports

| Modport  | Exposes  | Used by       |
|----------|----------|---------------|
| `DR_MOD` | `dr_cb`  | Driver        |
| `WR_MOD` | `wr_cb`  | Write monitor |
| `RD_MOD` | `rd_cb`  | Read monitor  |

## Source code

```systemverilog
/////////INTERFACE FOR THE MODE 12 COUNTER //////////////

interface count_if(input bit clk);
        // ALL PINS USED IN THE MODULE
        logic[3:0]      datain;
        logic[3:0]      dataout;
        logic           rst;
        logic           mode;
        logic           load;

//CLOCKING BLOCK FOR THE DRIVER
clocking dr_cb@(posedge clk);
        default input#1 output#1;
        output rst;
        output load;
        output mode;
        output datain;
endclocking


///CLOCKING BLOCK FOR THE WRITE MONITOR 
clocking wr_cb@(posedge clk);
        default input#1 output#1;
        input rst;
        input load;
        input mode;
        input datain;
endclocking


// CLOCKING BLOCK FOR THE READ MONITOR 
clocking rd_cb@(posedge clk);
        default input#1 output#1;
        input dataout;
endclocking


/// MODPORTS FOR ALL CLOCKING BLOCK
modport DR_MOD(clocking dr_cb);
modport WR_MOD(clocking wr_cb);
modport RD_MOD(clocking rd_cb);

//always@(posedge clk)
//      $display("[%0t],rst=%d load=%d mode=%d datain=%d dataout=%d",$time,rst,load,mode,datain,dataout);

endinterface
```
