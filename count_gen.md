# MOD 12 Counter: Generator (`count_gen`)

The generator creates randomized transactions and sends them to the driver through a mailbox. It produces `no_of_transactions` transactions, then stops.

## Structure

### Properties

| Name        | Type              | Purpose                                                              |
|-------------|-------------------|----------------------------------------------------------------------|
| `ch`        | `trans`           | Working transaction that gets randomized on every iteration          |
| `data2send` | `trans`           | Shallow copy of `ch` that is placed into the mailbox                 |
| `gen2drv`   | `mailbox#(trans)` | Mailbox carrying transactions from the generator to the driver       |

Two handles are used so that each `put` sends an independent copy. Without the copy, the mailbox would hold multiple references to the same object, and the next randomization would overwrite data the driver has not consumed yet.

### Methods

| Method    | Purpose                                                                                                          |
|-----------|------------------------------------------------------------------------------------------------------------------|
| `new()`   | Constructor. Stores the mailbox handle and creates the `ch` object.                                              |
| `start()` | Forks a loop that runs `no_of_transactions` times: randomize `ch`, shallow-copy it into `data2send`, and `put` it in `gen2drv`. Uses `join_none` so it runs in the background. |

## Data flow

```
 count_gen --gen2drv--> count_drv
 (randomize, copy, put)
```

## Notes

- `no_of_transactions` is not declared in this class. It is expected to be defined elsewhere (for example, as a global variable or parameter in the package or test file).
- `assert(ch.randomize())` has no `else` branch, so a randomization failure will report an assertion error but the loop will carry on.

## Source code

```systemverilog
////// GENERATOR FOR THE MOD-12 COUNTER////////////

class count_gen;

        /// Two handles for the transaction class to use the shallow copy method
        trans ch;
        trans data2send;

        //mailbox for the data travel from generator to write driver//
        mailbox#(trans)gen2drv;

        ///construct a function to assign the value
        function new(mailbox#(trans)gen2drv);
                this.gen2drv=gen2drv;
                ch=new();
        endfunction

        ////task to send the data(put) in the mailbox
        virtual task start();
                fork
                        begin
                                for(int i=0;i<no_of_transactions;i++)begin
                                        assert(ch.randomize());
                                        data2send=new ch;
                                        gen2drv.put(data2send);
                                end
                        end
                join_none
        endtask
endclass
```
