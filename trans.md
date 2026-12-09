# MOD 12 Counter: Transaction (`trans`)

The transaction class is the data packet passed between all the testbench components. It holds the input stimulus fields (randomized by the generator), the output field (filled in by the reference model and read monitor), constraints that control the stimulus, and counters that track what was generated.

## Structure

### Properties

| Name              | Type            | Random | Purpose                                              |
|-------------------|-----------------|--------|------------------------------------------------------|
| `rst`             | `bit`           | `rand` | Reset                                                |
| `load`            | `bit`           | `rand` | Load control                                         |
| `mode`            | `bit`           | `rand` | Count direction (`1` = up count, `0` = down count)   |
| `datain`          | `bit [3:0]`     | `rand` | Data to load into the counter                        |
| `dataout`         | `bit [3:0]`     | no     | Counter output (not randomized)                      |
| `no_of_rst`       | `static int`    | no     | Counter for reset                                    |
| `no_of_load`      | `static int`    | no     | Counter for load                                     |
| `no_of_upcount`   | `static int`    | no     | Counter for up-count transactions (`mode == 1`)      |
| `no_of_downcount` | `static int`    | no     | Counter for down-count transactions (`mode == 0`)    |

The counters are `static`, so they are shared by all `trans` objects.

### Constraints

| Constraint | Rule                               | Effect                                                    |
|------------|------------------------------------|-----------------------------------------------------------|
| `c1`       | `datain inside {[0:11]}`           | Keeps `datain` within the valid MOD-12 range              |
| `c2`       | `rst dist {1:=5, 0:=95}`           | Reset is active about 5% of the time                      |
| `c3`       | `load dist {1:=30, 0:=70}`         | Load is active about 30% of the time                      |
| `c4`       | `mode dist {1:=50, 0:=50}`         | Up and down counting are equally likely                   |

### Methods

| Method             | Purpose                                                                                                   |
|--------------------|-----------------------------------------------------------------------------------------------------------|
| `display()`        | Prints a message along with `datain`, `dataout`, `rst`, `mode` and `load`.                                |
| `post_randomize()` | Runs automatically after each `randomize()`. Updates the counters and displays the randomized data.       |

## Notes

- **`no_of_rst` and `no_of_load`:** the conditions `rst==0 || rst==1` and `load==0 || load==1` are always true for a `bit`, so these two counters increase on every randomization. They count total transactions, not the number of times `rst` or `load` was actually 1. To count only active values, use `if(this.rst==1)` and `if(this.load==1)`.
- `no_of_upcount` and `no_of_downcount` are correct, since each tests a single value of `mode`.

## Source code

```systemverilog
///////////////////TRANSACTION CLASS////////////////////
class trans;
        // RAND DECLARATION
        rand bit rst;
        rand bit load;
        rand bit mode;
        rand bit [3:0]datain;
        // DATAOUT NOT RANDOM
        bit[3:0] dataout;

        static int no_of_rst;
        static int no_of_load;
        static int no_of_upcount;
        static int no_of_downcount;

// CONSTRAITN FOR THE RESTRICTIONS
        constraint c1{datain inside {[0:11]};}
        constraint c2{rst dist {1:=5, 0:=95};}
        constraint c3{load dist {1:=30, 0:=70};}
        constraint c4{mode dist {1:=50, 0:=50};}

        //DISPLAY FUNCTION FOR THE DISPLAY
        function void display(input string message);
                $display("============================");
                $display("The Message : %s",message);
                $display("Datain:%d",datain);
                $display("Dataout :%d",dataout);
                $display("Reset :%d",rst);
                $display("Mode :%d",mode);
                $display("Load :%d",load);
                $display("============================");
        endfunction

        function void post_randomize();
                if(this.rst==0||this.rst==1)
                        no_of_rst++;
                if(this.load==0||this.load==1)
                        no_of_load++;
                if(this.mode==0)
                        no_of_downcount++;
                if(this.mode==1)
                        no_of_upcount++;
                this.display("Randomized data");
        endfunction
endclass
```
