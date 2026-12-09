# MOD 12 Counter: RTL Design (`mod_12_counter`)

This is the design under verification (DUV): a synchronous 4-bit counter with synchronous reset, parallel load, and up/down counting.

## Ports

| Port       | Direction | Width | Purpose                                      |
|------------|-----------|-------|----------------------------------------------|
| `clk`      | input     | 1     | Clock; all logic triggers on the rising edge |
| `rst`      | input     | 1     | Synchronous reset                            |
| `mode`     | input     | 1     | Count direction (`1` = up, `0` = down)       |
| `load`     | input     | 1     | Load `data_in` into the counter              |
| `data_in`  | input     | 4     | Data to load                                 |
| `data_out` | output reg| 4     | Counter output                               |

## Behavior

Priority is from top to bottom: reset, then load, then counting.

| `rst` | `load` | `mode` | Action on `data_out` at `posedge clk`                         |
|-------|--------|--------|---------------------------------------------------------------|
| 1     | x      | x      | Reset to `0`                                                  |
| 0     | 1      | x      | Load `data_in`                                                |
| 0     | 0      | 1      | Count up: wraps to `0` if `data_out > 11`, otherwise `+1`     |
| 0     | 0      | 0      | Count down: wraps to `11` if `data_out == 0`, otherwise `-1`  |

## Mapping to the testbench

| RTL port   | Interface signal | Transaction field |
|------------|------------------|-------------------|
| `rst`      | `rst`            | `rst`             |
| `mode`     | `mode`           | `mode`            |
| `load`     | `load`           | `load`            |
| `data_in`  | `datain`         | `datain`          |
| `data_out` | `dataout`        | `dataout`         |

## Notes

- **Up-count wrap:** the check `data_out > 4'd11` means a value of 11 still increments to 12 before wrapping to 0. So counting up goes `... 10, 11, 12, 0 ...`, while counting down goes `... 1, 0, 11, 10 ...` and never visits 12. A strict MOD-12 up count would wrap at 11 (`data_out >= 11` or `== 11`). The reference model in `count_model.md` uses the same `> 11` check, so the two currently agree with each other.
- **Out-of-range output:** the scoreboard's `DATAOUT` coverpoint only has the bin `[0:11]`, so the value 12 will not be counted in coverage.
- **Reset literal:** `4'b000` has only three digits, so it is zero-extended to 4 bits. It works as intended, but `4'b0000` would be clearer.

## Source code

```verilog
module mod_12_counter(clk,rst,mode,load,data_in,data_out);

input      clk;
input      rst;
input      mode;
input      load;
input      [3:0]data_in;
output reg [3:0]data_out;

always@(posedge clk)
begin
        if(rst) begin
                data_out<=4'b000;
        end
        else begin
                if(load)begin
                        data_out<=data_in;
                end
                else begin
                        if(mode)begin
                                if(data_out>4'd11)
                                        data_out<=4'b0000;
                                else
                                        data_out<=data_out+1'b1;
                        end
                        else begin
                                if(data_out==4'b000)
                                        data_out<=4'b1011;
                                else
                                        data_out<=data_out-1;
                        end
                end
        end
end
endmodule
```
