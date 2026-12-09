# MOD 12 Counter: Driver (`count_drv`)

The driver takes transactions from the generator through a mailbox and drives their values onto the DUV (design under verification) pins through the driver clocking block.

## Structure

### Properties

| Name       | Type                      | Purpose                                      |
|------------|---------------------------|----------------------------------------------|
| `data2duv` | `trans`                   | Handle to the transaction currently driven   |
| `gen2drv`  | `mailbox#(trans)`         | Mailbox carrying transactions from generator |
| `drv_if`   | `virtual count_if.DR_MOD` | Interface connecting the driver to the DUV   |

### Methods

| Method    | Purpose                                                                                           |
|-----------|---------------------------------------------------------------------------------------------------|
| `new()`   | Constructor. Stores the virtual interface and the mailbox handle.                                 |
| `drive()` | Waits for the clocking block event, then drives `datain`, `load`, `mode` and `rst` to the DUV.    |
| `start()` | Forks a `forever` loop that gets a transaction from `gen2drv` and calls `drive()`. Uses `join_none` so it runs in the background. |

## Data flow

```
 generator --gen2drv--> count_drv --dr_cb--> DUV
                         (get)    (drive)
```

## Source code

```systemverilog
/////////////////////DRIVER CLASS FOR MOD-12 COUNTER/////////////////////

class count_drv;
// step 1 : declaration
        trans data2duv; // handle for transaction class

        mailbox#(trans)gen2drv;// mailbox from generator

        virtual count_if.DR_MOD drv_if;// interface connects the duv to driver

        // step2: new construct
        function new(virtual count_if.DR_MOD drv_if,
                        mailbox#(trans)gen2drv);
                this.gen2drv=gen2drv;
                this.drv_if=drv_if;
        endfunction

        virtual task drive(); //////// task to drive the value from trans to duv
                begin
                        @(drv_if.dr_cb)
                                begin
                                        drv_if.dr_cb.datain<=data2duv.datain;
                                        drv_if.dr_cb.load<=data2duv.load;
                                        drv_if.dr_cb.mode<=data2duv.mode;
                                        drv_if.dr_cb.rst<=data2duv.rst;
                                end
                end
        endtask

        virtual task start(); /// task to start process
                fork
                        forever
                                begin
                                        gen2drv.get(data2duv);
                                        drive();
                                end
                join_none
        endtask
endclass
```
