# MOD 12 Counter: Environment (`count_env`)

The environment class is the top-level container of the testbench. It holds the virtual interfaces, creates the mailboxes that connect the components, constructs every component, and controls the start/stop flow of the simulation.

## Structure

### 1. Virtual interfaces

| Handle     | Modport                | Used by            |
|------------|------------------------|--------------------|
| `drv_if`   | `count_if.DR_MOD`      | Driver             |
| `mon_if`   | `count_if.WR_MOD`      | Write monitor      |
| `rdmon_if` | `count_if.RD_MOD`      | Read monitor       |

### 2. Mailboxes

| Mailbox    | Direction                          |
|------------|------------------------------------|
| `gen2drv`  | Generator → Driver                 |
| `mon2rm`   | Write monitor → Reference model    |
| `rdmon2sb` | Read monitor → Scoreboard          |
| `rm2sb`    | Reference model → Scoreboard       |

### 3. Component handles

| Handle      | Class          |
|-------------|----------------|
| `gen_h`     | `count_gen`    |
| `drv_h`     | `count_drv`    |
| `mon_h`     | `count_mon`    |
| `rdmon_h`   | `count_rdmon`  |
| `r_model_h` | `count_model`  |
| `sb_h`      | `count_sb`     |

## Data flow

```
 gen_h --gen2drv--> drv_h ---> DUT
                                |
 mon_h  <-----------------------+
   |                            |
   +--mon2rm--> r_model_h --rm2sb--> sb_h
                                      ^
 rdmon_h <-----------------------DUT  |
   |                                  |
   +-----------rdmon2sb---------------+
```

## Methods

| Method    | Purpose                                                              |
|-----------|----------------------------------------------------------------------|
| `new()`   | Constructor. Only initializes the virtual interfaces.                |
| `build()` | Constructs all components and connects them through the mailboxes.   |
| `start()` | Calls the `start()` task of every component.                         |
| `stop()`  | Waits for the scoreboard's `DONE` event to be triggered.             |
| `run()`   | Runs `start()`, then `stop()`, then `sb_h.report()`.                 |

## Source code

```systemverilog
/////ENVIRONMENT FOR THE MOD 12 COUNTER //////

class count_env;
        // STEP 1: DECLARATION
        virtual count_if.DR_MOD drv_if; // ALL INTERFACE
        virtual count_if.WR_MOD mon_if;
        virtual count_if.RD_MOD rdmon_if;

        mailbox#(trans)gen2drv=new; // ALL MAILBOX
        mailbox#(trans)mon2rm=new;
        mailbox#(trans)rdmon2sb=new;
        mailbox#(trans)rm2sb=new;

        // DECLARE THE HANDLE FOR THE ALL COMPONENTS
        count_gen gen_h;
        count_drv drv_h;
        count_mon mon_h;
        count_rdmon rdmon_h;
        count_model r_model_h;
        count_sb sb_h;

        // STEP 2: NEW CONSTRUCT, IN THIS INITIATE ONLY THE INTERFACE 
        function new(virtual count_if.DR_MOD drv_if,
                        virtual count_if.WR_MOD mon_if,
                        virtual count_if.RD_MOD rdmon_if);
                this.drv_if=drv_if;
                this.mon_if=mon_if;
                this.rdmon_if=rdmon_if;
        endfunction

        // BUILD TASK TO DISCOVER THE MAILBOX CONNECTION
        virtual task build();
        //      begin
                        gen_h=new(gen2drv);
                        drv_h=new(drv_if,gen2drv);
                        mon_h=new(mon_if,mon2rm);
                        rdmon_h=new(rdmon_if,rdmon2sb);
                        r_model_h=new(mon2rm,rm2sb);
                        sb_h=new(rm2sb,rdmon2sb);
        //      end
        endtask

        // START TO CALL ALL THE COMPNENTS START TASK
        virtual task start();
        //      begin
                        gen_h.start();
                        drv_h.start();
                        mon_h.start();
                        rdmon_h.start();
                        r_model_h.start();
                        sb_h.start();
        //      end     
        endtask

        // TO STOP THE BY TRIGGERING THE DONE EVENT 
        virtual task stop();
        //      begin
                        wait(sb_h.DONE.triggered);
        //      end     
        endtask

        // TAKS RUN TO DO THE ALL THE ABOVE TASK 
        virtual task run();
                start();
                stop();
                sb_h.report();
        endtask
endclass
```
