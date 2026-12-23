
# EC1801-DLC-EXP1

### EXPERIMENT 1
### MINIMIZATION AND IMPLEMENTATION OF BOOLEAN FUNCTION

## Aim
To simplify the given Boolean expression and implement the resulting function using logic gates. The output is tested and verified with Synopsys VCS and DVE.

## Software Required
- Synopsys VCS
- Synopsys DVE
- Linux Terminal
- Verilog HDL

## Boolean Function

The Boolean expression considered for this experiment is:

F(A,B,C,D) = Σm(0,2,5,7,8,10,13,15)

The simplified Boolean expression is:

**F = B'D' + BD**

The minimized function is implemented using Verilog HDL.

## Files Used

| File Name | Description |
|---|---|
| exp1_boolean_min.v | Main Verilog design module |
| exp1_boolean_min_tb.v | Verilog testbench file |
| exp1_boolean_min.vcd | Simulation waveform output |

## Verilog Program

## Testbench Program

## Truth Table

The truth table shows all possible combinations of inputs and their corresponding output values.

## Simulation Procedure

### STEP 1 – Open Terminal
Launch the Linux terminal in the experiment directory.

### STEP 2 – Initialize Synopsys Environment
Execute the following command:

```bash
source /synopsys/start.sh
```

### STEP 3 – Compile the Verilog Files
Enter the compilation command:

```bash
vcs exp1_boolean_min.v exp1_boolean_min_tb.v -full64
```

After successful compilation, the simulation executable `simv` will be generated.

### STEP 4 – Run Simulation
Execute the simulation:

```bash
./simv
```

The terminal displays the input combinations and their corresponding output values.

A waveform dump file named `exp1_boolean_min.vcd` is also generated.

### STEP 5 – Launch DVE
Open the waveform viewer using:

```bash
dve -full64 &
```

The DVE graphical interface will be displayed.

## DVE Waveform Verification

1. Open the testbench hierarchy.
2. Identify the signals A, B, C, D and F.
3. Add the required signals to the waveform window.
4. Run or inspect the simulation waveform.
5. Check that F = 1 when B and D have identical values.
6. Confirm that F = 0 when B and D have different values.

The waveform output must match the truth table.

## Expected Result

The Boolean function

F(A,B,C,D) = Σm(0,2,5,7,8,10,13,15)

is minimized to:

**F = B'D' + BD**

The resulting expression is implemented using Verilog HDL and verified through simulation.

## OUTPUT

The design is compiled and simulated using Synopsys VCS. Its functionality is checked through waveform analysis in Synopsys DVE.

## Viva-Voce Questions

1. What is Boolean function minimization?
2. Define a minterm.
3. What is a Karnaugh map?
4. Why is Boolean minimization necessary?
5. What are universal gates?
6. Differentiate between SOP and POS.
7. What is the purpose of a Verilog testbench?
8. Why is a VCD file generated?
9. What is the purpose of the `./simv` command?
10. What is Synopsys DVE used for?
11. Differentiate between simulation and synthesis.
12. Why are A and C absent from the minimized expression?
13. What is the purpose of `$dumpfile`?
14. What is the purpose of `$dumpvars`?

## Result

Thus, the given Boolean function was minimized and implemented using Verilog HDL. The design was successfully simulated using Synopsys VCS, and its functionality was verified using Synopsys DVE.
