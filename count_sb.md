# MOD 12 Counter: Scoreboard (`count_sb`)

The scoreboard compares the expected output from the reference model with the actual output captured by the read monitor, collects functional coverage, counts how many transactions have been verified, and triggers the `DONE` event once all transactions are checked.

## Structure

### Properties

| Name            | Type              | Purpose                                                                  |
|-----------------|-------------------|--------------------------------------------------------------------------|
| `DONE`          | `event`           | Triggered when `data_verified` reaches `no_of_transactions`; the environment waits on it |
| `rm_data`       | `trans`           | Expected transaction from the reference model                            |
| `sb_data`       | `trans`           | Actual transaction from the read monitor                                 |
| `cov_data`      | `trans`           | Transaction sampled by the covergroup                                    |
| `ref_data`      | `static int`      | Count of transactions received from the reference model                  |
| `rmdata`        | `static int`      | Count of transactions received from the read monitor                     |
| `data_verified` | `static int`      | Count of transactions compared so far                                    |
| `rm2sb`         | `mailbox#(trans)` | Mailbox from the reference model                                         |
| `rdmon2sb`      | `mailbox#(trans)` | Mailbox from the read monitor                                            |

### Covergroup `counter_coverage`

| Coverpoint | Signal            | Bins          |
|------------|-------------------|---------------|
| `RESET`    | `cov_data.rst`    | `zero = {0,1}`  |
| `LOAD`     | `cov_data.load`   | `fst = {0,1}`   |
| `MODE`     | `cov_data.mode`   | `upc = {0,1}`   |
| `DATAIN`   | `cov_data.datain` | `datain = {[0:11]}`  |
| `DATAOUT`  | `cov_data.dataout`| `dataout = {[0:11]}` |

| Cross    | Between                  |
|----------|--------------------------|
| `LXD`    | `LOAD` x `DATAIN`        |
| `LXMXD`  | `LOAD` x `MODE` x `DATAIN` |

### Methods

| Method      | Purpose                                                                                                         |
|-------------|-----------------------------------------------------------------------------------------------------------------|
| `new()`     | Constructor. Stores the mailbox handles and creates the covergroup.                                             |
| `start()`   | Forks a `forever` loop that gets one transaction from each mailbox, updates the counters, and calls `compare()`. Uses `join_none` so it runs in the background. |
| `compare()` | Compares `dataout` of the expected and actual transactions and prints a match or mismatch message. Then it samples coverage, increments `data_verified`, and triggers `DONE` when all transactions are verified. |
| `report()`  | Prints the last expected `dataout` and the number of transactions verified.                                     |

## Data flow

```
 reference model --rm2sb-----> count_sb (compare, coverage, DONE) --> environment stop()
 read monitor   --rdmon2sb-->
```

## Notes

- **Bin definitions:** each bin written as `{0,1}` or `{[0:11]}` is a single bin that holds all those values together, so it is hit when any one of the values occurs. If you want each value tracked separately, use an array of bins, for example `bins zero[] = {0,1};` or `bins datain[] = {[0:11]};`.
- **Mismatches are not counted:** `compare()` only prints a message on a mismatch, and `report()` does not show how many mismatches occurred. A mismatch counter would make the final report show pass/fail directly.
- `no_of_transactions` is not declared in this class. It is expected to come from elsewhere (for example, the package or test file).

## Source code

```systemverilog
//// SCOREBOARD FOR THE MOD 12 COUNTER ////////

class count_sb;

        event DONE; // EVENT DECLARATION 

        // STEP 1: DECLARATIONS
        trans rm_data; // TRANSACTION HANDLE 
        trans sb_data;
        trans cov_data;

        static int ref_data=0;
        static int rmdata=0;
        static int data_verified=0;

        mailbox#(trans)rm2sb; // MAILBOX FOR DATA GET AND PUT
        mailbox#(trans)rdmon2sb;

        // COVERGROUP FOR THE FUNCTIONAL COVERAGE 
        covergroup counter_coverage();
                RESET: coverpoint cov_data.rst {bins zero ={0,1};}
                LOAD: coverpoint cov_data.load {bins fst ={0,1};}
                MODE: coverpoint cov_data.mode {bins upc ={0,1};}
                DATAIN: coverpoint cov_data.datain {bins datain ={[0:11]};}
                DATAOUT: coverpoint cov_data.dataout {bins dataout ={[0:11]};}
                LXD: cross LOAD,DATAIN;
                LXMXD: cross LOAD,MODE,DATAIN;
        endgroup

        // STEP 2: NEW CONSTRUCT
        function new(mailbox#(trans)rm2sb,
                        mailbox#(trans)rdmon2sb);
                        this.rm2sb=rm2sb;
                        this.rdmon2sb=rdmon2sb;
                        counter_coverage=new();
        endfunction


        // TASK START TO GET THE DATA
        virtual task start();
                fork
                        forever
                                begin
                                        rm2sb.get(rm_data);
                                        ref_data++;
                                        rdmon2sb.get(sb_data);
                                        rmdata++;
                                        compare(sb_data);
                                end
                join_none
        endtask


        // TASK COMPARE FOR THE COMPARISION THE BOTH DATA
        virtual task compare(trans r_data);
                begin
                        if(rm_data.dataout==r_data.dataout) begin
                                $display("DATA IS MATCHED\n rm_data :%0d\n r_data :%0d",rm_data.dataout, r_data.dataout);
                        end
                        else
                                $display("DATA IS NOT MATCHED");
                end

                cov_data=rm_data;
                counter_coverage.sample();
                data_verified++;
//              $display("yeah !");
                if(data_verified >= no_of_transactions)
                        begin
                                -> DONE;
                        end
        endtask

        // REPORT TO GET TO KNOW THAT HOW MANY DATA VERIFIED 
        virtual task report();
        //      begin
                        $display("=============SCOREBORAD REPORT================");
                        $display("rm_data:%d",rm_data.dataout);
                        $display("data_verified:%d",data_verified);
                        $display("==============================================");
        //      end
        endtask
endclass
```
