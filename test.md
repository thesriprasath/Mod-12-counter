# MOD 12 Counter: Test (`test`)

The test class sits on top of the environment. It receives the virtual interfaces from the top module, creates the environment, and calls the environment's `build()` and `run()` tasks.

## Structure

### Properties

| Name       | Type                      | Purpose                                  |
|------------|---------------------------|------------------------------------------|
| `drv_if`   | `virtual count_if.DR_MOD` | Driver interface handle                  |
| `mon_if`   | `virtual count_if.WR_MOD` | Write monitor interface handle           |
| `rdmon_if` | `virtual count_if.RD_MOD` | Read monitor interface handle            |
| `env_h`    | `count_env`               | Handle to the environment                |

### Methods

| Method    | Purpose                                                                                   |
|-----------|-------------------------------------------------------------------------------------------|
| `new()`   | Constructor. Stores the three interface handles and creates the environment `env_h`, passing the interfaces to it. |
| `build()` | Calls `env_h.build()` to construct all components and mailboxes' connections.             |
| `run()`   | Calls `env_h.run()` to start all components, wait for completion, and print the report.   |

## Testbench hierarchy

```
 test
  └── count_env
        ├── count_gen
        ├── count_drv
        ├── count_mon
        ├── count_rdmon
        ├── count_model
        └── count_sb
```

## Typical usage

The top module creates the test object with the interface handles, then calls `build()` followed by `run()`:

```systemverilog
test t_h;

initial begin
        t_h = new(DUV_IF, DUV_IF, DUV_IF);
        t_h.build();
        t_h.run();
        $finish;
end
```

This usage is only an example. The actual top module is not part of the code you shared, so names such as `DUV_IF` will depend on how you declared your interface instance.

## Source code

```systemverilog
////////////TEST CASE CLASS FOR THE MOD 12 COUNTER/////////////

class test;

// STEP 1: DECLARATION OF INTERFACE AND ENVIRONMENT HANDLE 
        virtual count_if.DR_MOD drv_if;
        virtual count_if.WR_MOD mon_if;
        virtual count_if.RD_MOD rdmon_if;

        count_env env_h;

// STEP 2: NEW CONSTRUCT 
        function new(virtual count_if.DR_MOD drv_if,
                        virtual count_if.WR_MOD mon_if,
                        virtual count_if.RD_MOD rdmon_if);
                this.drv_if=drv_if;
                this.mon_if=mon_if;
                this.rdmon_if=rdmon_if;
                env_h=new(drv_if,mon_if,rdmon_if);
        endfunction

// IN TASK BUILD CALL ENV BUILD 
        virtual task build();
                env_h.build();
        endtask

// IN TASK RUN CALL THE ENV RUN
        virtual task run();
                env_h.run();
        endtask
endclass
```
