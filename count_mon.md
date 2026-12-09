# MOD 12 Counter: Write Monitor (`count_mon`)

The write monitor samples the input-side signals (`rst`, `load`, `mode`, `datain`) from the DUV through the write clocking block, packs them into a transaction, and sends a copy to the reference model through a mailbox.

## Structure

### Properties

| Name       | Type                      | Purpose                                                       |
|------------|---------------------------|---------------------------------------------------------------|
| `data2rm`  | `trans`                   | Copy of the sampled transaction that is sent to the reference model |
| `rd_data`  | `trans`                   | Working transaction that holds the freshly sampled values     |
| `mon2rm`   | `mailbox#(trans)`         | Mailbox connecting the monitor to the reference model         |
| `mon_if`   | `virtual count_if.WR_MOD` | Interface used to sample signals from the DUV                 |

Two transaction handles are used to avoid data overriding: `rd_data` is reused for sampling, while `data2rm` is a separate copy that goes into the mailbox.

### Methods

| Method      | Purpose                                                                                              |
|-------------|------------------------------------------------------------------------------------------------------|
| `new()`     | Constructor. Stores the interface and mailbox handles and creates the `rd_data` object.              |
| `monitor()` | Waits for the write clocking block event, samples `rst`, `load`, `mode` and `datain` into `rd_data`, and displays it. |
| `start()`   | Forks a `forever` loop that calls `monitor()`, makes a shallow copy of `rd_data` into `data2rm`, and puts it in `mon2rm`. Uses `join_none` so it runs in the background. |

## Data flow

```
 DUV --wr_cb--> count_mon --mon2rm--> reference model
                (sample)    (copy + put)
```

## Source code

```systemverilog
////////////WRITE MONITOR CLASS FOR MOD 12 COUNTER //////////////////

class count_mon;
/////STEP 1: DECLARATION  
        trans data2rm;// TWO TRANSACTION HANDLE FOR AVOID DATA OVERRIDING 
        trans rd_data;

        mailbox#(trans)mon2rm;// MAILBOX TO CONNECT THE MONITOR TO REFERENCR MODEL

        virtual count_if.WR_MOD mon_if; // INTERFACE TO GET FROM DUV

        //// STEP 2: NEW CONSTRUCT  

        function new(virtual count_if.WR_MOD mon_if,
                        mailbox#(trans)mon2rm);
                        this.mon_if=mon_if;
                        this.mon2rm=mon2rm;
                        this.rd_data=new();
        endfunction

        // TASK MONITOR TO TRANSFER THE DATA TO TRANSACTION
        virtual task monitor();
        //      begin
                        @(mon_if.wr_cb)
                                begin
                                        rd_data.rst=mon_if.wr_cb.rst;
                                        rd_data.load=mon_if.wr_cb.load;
                                        rd_data.mode=mon_if.wr_cb.mode;
                                        rd_data.datain=mon_if.wr_cb.datain;
                                        rd_data.display("FROM WRITE MONITOR");
                                end
        //      end
        endtask

        // TASK TO START THE PROCESS
        virtual task start();
                fork
                        forever
                                begin
                                        monitor();
                                        data2rm=new rd_data;
                                        mon2rm.put(data2rm);
                                end
                join_none
        endtask
endclass
```
