# MOD 12 Counter: Reference Model (`count_model`)

The reference model mimics the expected behavior of the counter. It takes the input transactions captured by the write monitor, computes the expected counter value, stores it in `dataout`, and sends the result to the scoreboard through a mailbox.

## Structure

### Properties

| Name        | Type              | Purpose                                                                 |
|-------------|-------------------|-------------------------------------------------------------------------|
| `wr_data`   | `trans`           | Transaction received from the write monitor                             |
| `ref_count` | `static logic [3:0]` | Reference counter value (expected output); `static` so the value persists across transactions |
| `wrmon2sb`  | `mailbox#(trans)` | Input mailbox from the write monitor (connected to `mon2rm` in the environment) |
| `rm2sb`     | `mailbox#(trans)` | Output mailbox to the scoreboard                                        |

### Methods

| Method          | Purpose                                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------------|
| `new()`         | Constructor. Stores the two mailbox handles.                                                              |
| `model_check()` | Implements the counter's behavior and updates `ref_count` based on `rst`, `load`, `mode` and `datain`.    |
| `start()`       | Forks a `forever` loop that gets a transaction, runs `model_check()`, copies `ref_count` into `dataout`, and puts the transaction in `rm2sb`. Uses `join_none` so it runs in the background. |

## Counter behavior (`model_check`)

| `rst` | `load` | `mode` | Action on `ref_count`                                        |
|-------|--------|--------|--------------------------------------------------------------|
| 1     | x      | x      | Reset to `0`                                                 |
| 0     | 1      | x      | Load `datain`                                                |
| 0     | 0      | 1      | Count up: wraps to `0` if `ref_count > 11`, otherwise `+1`   |
| 0     | 0      | 0      | Count down: wraps to `11` if `ref_count == 0`, otherwise `-1`|

## Data flow

```
 write monitor --wrmon2sb--> count_model --rm2sb--> scoreboard
                              (model_check, set dataout)
```

## Notes

- **Non-blocking assignments:** `ref_count` is updated with `<=` inside `model_check()`, and `start()` reads it right after the task returns. Non-blocking updates only take effect later in the time step, so `wr_data.dataout` may capture the value from before the current update. If that is not intended, use blocking assignments (`=`) in the model.
- **Up-count wrap:** the check `ref_count > 4'b1011` means a value of 11 still increments to 12 before wrapping to 0. For a strict MOD-12 sequence (0 to 11), the condition would normally be `ref_count >= 11` (or `== 11`). Check this against your RTL.
- The comment mentions an associative array, but `ref_count` is a plain 4-bit `logic` variable.

## Source code

```systemverilog
//////////REFERENCE MODEL CLASS FOR MOD 12 COUNTER////////////////

class count_model;
//////STEP 1: DECLERATION 
        trans wr_data;///TRANSACTION HANDLE

        static logic[3:0]ref_count;// REFERENCE OUTPUT PIN use the associative array

        mailbox#(trans)wrmon2sb;// TWO MAILBOXS TO TRANSFER THE DATA
        mailbox#(trans)rm2sb;

        // STEP 2: NEW CONSTRUCT 
        function new(mailbox#(trans)wrmon2sb,
                        mailbox#(trans)rm2sb);
                this.wrmon2sb=wrmon2sb;
                this.rm2sb=rm2sb;
        endfunction

        // RTL LOGIC TO GET THE REFERENCE OUTPUT
        virtual task model_check(trans model_c);
                if(model_c.rst==1) begin
                        ref_count<= 4'b0000;
                end
                else begin
                        if(model_c.load==1) begin
                                ref_count<=model_c.datain;
                        end
                        else if(model_c.load==0) begin
                                if(model_c.mode==1)begin
                                        if(ref_count>4'b1011)
                                                ref_count<=0;
                                        else
                                                ref_count<=ref_count+1'b1;
                                end
                                else if(model_c.mode==0)begin
                                        if(ref_count==1'b0)
                                                ref_count<=4'd11;
                                        else
                                                ref_count<=ref_count-1'b1;
                                end
                        end
                end
        endtask


        // START TASK TO GENERATE THE OUTPUT AND PUT IT INTO THE MAILBOX
        virtual task start();
                fork
                        forever
                                begin
                                        wrmon2sb.get(wr_data);
                                        model_check(wr_data);
                                        wr_data.dataout=ref_count;
                                        rm2sb.put(wr_data);
                                end
                join_none
        endtask
endclass
```
