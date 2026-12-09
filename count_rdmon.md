# MOD 12 Counter: Read Monitor (`count_rdmon`)

The read monitor samples the output-side signal (`dataout`) from the DUV through the read clocking block, packs it into a transaction, and sends a copy to the scoreboard through a mailbox.

## Structure

### Properties

| Name         | Type                      | Purpose                                                      |
|--------------|---------------------------|--------------------------------------------------------------|
| `data2sb`    | `trans`                   | Copy of the sampled transaction that is sent to the scoreboard |
| `data_rd`    | `trans`                   | Working transaction that holds the freshly sampled value     |
| `rdmon_if`   | `virtual count_if.RD_MOD` | Interface used to sample `dataout` from the DUV              |
| `rdmon2sb`   | `mailbox#(trans)`         | Mailbox connecting the read monitor to the scoreboard        |

Two transaction handles are used (shallow copy) to avoid data overriding: `data_rd` is reused for sampling, while `data2sb` is a separate copy that goes into the mailbox.

### Methods

| Method      | Purpose                                                                                               |
|-------------|-------------------------------------------------------------------------------------------------------|
| `new()`     | Constructor. Stores the interface and mailbox handles and creates the `data_rd` object.               |
| `monitor()` | Waits for the read clocking block event, samples `dataout` into `data_rd`, and displays it.           |
| `start()`   | Forks a `forever` loop that calls `monitor()`, makes a shallow copy of `data_rd` into `data2sb`, and puts it in `rdmon2sb`. Uses `join_none` so it runs in the background. |

## Data flow

```
 DUV --rd_cb--> count_rdmon --rdmon2sb--> scoreboard
                 (sample)     (copy + put)
```

## Source code

```systemverilog
/////// READ MONITOR FOR THE MOD 12 COUNTER ///////

class count_rdmon;
        // STEP 1: DECLARATION
        trans data2sb;// TRANSACTION HANDLE TWO FOR THE SHALLOW COPY TO AVOID DATA OVERRIDING
        trans data_rd;

// INTERFACE 
        virtual count_if.RD_MOD rdmon_if;

//MAILBOX
        mailbox#(trans)rdmon2sb;

        //STEP 2: NEW CONSTRUCT
        function new(virtual count_if.RD_MOD rdmon_if,
                        mailbox#(trans)rdmon2sb);
                this.rdmon_if=rdmon_if;
                this.rdmon2sb=rdmon2sb;
                this.data_rd=new();
        endfunction

// TASK MONITOR TO ASSIGN THE VALUE TO DATAOUT
        virtual task monitor();
                //begin
                        @(rdmon_if.rd_cb)
                                begin
                                        data_rd.dataout=rdmon_if.rd_cb.dataout;
                                        data_rd.display("FROM READ MONITOR");
                                end
        //      end     
        endtask

// TASK TO START TO PUT THE DATA INTO THE MAILBOX
        virtual task start();
                fork
                        forever
                                begin
                                        monitor();
                                        data2sb=new data_rd;
                                        rdmon2sb.put(data2sb);
                                end
                join_none
        endtask
endclass
```
