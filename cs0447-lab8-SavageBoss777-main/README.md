# Lab 8: Building Sequential Circuits [^1]

[^1]: Adopted from https://cs0447.gitlab.io/sp2024/labs/10/

You will build a cookie watcher circuit using sequential logic in this lab.


The folder named `startup` contains the files you will modify and those used for grading.
Please try opening the "grader" files in Logisim to ensure all ports are correctly aligned, and no red wires are visible! Let us know if you have issues.

## Part A: Grandma Ann's Cookie Watcher™

Grandma Ann, owner and founder of Grandma Ann's Crumbling Cookies, recognizes that to stay competitive in today's marketplace, she must integrate technology into her business to maintain quality and prices.

She enrolled last year in CS 0447 to assist her in this task.
Using her acquired knowledge, she designed her famous Cookie Watcher™.
The cookie watcher "watches" multiple batches of cookies baking simultaneously.
It is precisely timed to an individual recipe's cooking time.
The cookie watcher alerts an employee when a batch is ready to be taken out and when it is ruined (overcooked).
It is easily scalable to watch multiple batches at once.

Thanks to the Cookie Watcher™, fewer cookies are burnt, and the cookies are consistently baked for the proper amount of time.
As a result, Grandma Ann's profits have soared, and she has since retired to a private island where she develops robots in peace for the greater good of society.

In this section of the lab, you will recreate Grandma Ann's Cookie Watcher™ circuit in Logisim.
Naturally, Grandma Ann tested her design in Logisim and soldered her own physical version.
You will recreate her Logisim version.

### Subcircuit Design

**Note**: Look at the final design a little ways down the page and then at the following steps.

1. Open the starter file provided to you for this part of the lab.
2. Click "Project" then "Add Circuit" to create a subcircuit. The benefit of using a subcircuit is that we can design this part one and then instantiate multiple copies. Name the subcircuit EXACTLY "CookieWatcher", the autograder depends on it ;). We will design this circuit first. It will be capable of watching **exactly 1 batch of cookies**.
3. Add 2 input pins (square pins) and give them proper labels: "Clock" and "Batch Handled." Make sure the option ` Three-state?` is set to `No` in its settings; it'll make it easier to test.
4. Add a counter (in the "Memory" section on the left-hand panel). Change its "Action on Overflow" property to "Stay at value." This way, the counter does not wrap around to zero when it reaches its maximum value. Change its "Data Bits" to 10.
5. Connect the input pins to the counter, as shown in the CookieWatcher design (Fig 1). Do not let the counter's control pins float (although Logisim mitigates it.) Connect its `Load` pin to ground or the constant 0. Connect its `Count` pin to power (upwards arrow) or the constant 1. The constants (constant, ground, power) are available in the "Wiring" folder in Logisim.
6. Draw a short wire coming out of the "Q" output of the counter. This is the counter's value. The output is, by default, a "bundle." A bundle represents a group of wires (10, in this case) all cabled together. Using a bundle can save us space when working with multiple bits at once. Bundles are always black in color, so we cannot see the values of individual wires within the bundle.
7. Connect a splitter (from the "Wiring" category) to the end of the bundle. Change the splitter's "Bit Width In" to 10 (since the counter's output is 10 bits.) Change the splitter's "Fan Out" to be 10. This will split the 10-bit input bundle into ten separate individual wires. Each input wire is visually split from the 10-bit splitter input in 10 ways. You can then connect any of these to a 1-bit input of another component.
8. Connect the splitter's most significant two outputs (bits 8 and 9) to an AND gate, as shown. Connect the AND gate's output to an output pin. Use the output pin's "Label" property to label it "CookiesBurnt." When the CookiesBurnt pin is 1, the cookies are burnt!
9. Connect the most significant bit, as shown, to another output pin and label it "CookiesDone".
10. **Before moving on, consider the circuit you've just built.** Why are the outputs from the counter connected up the way that they are? What do you think will happen as the counter changes? When will the outputs of the cookie watcher become true? false?

![The completed subcircuit in Logisim](images/CookieWatcherSubcircuit.png)

**You have now completed the CookieWatcher subcircuit**.

To test it, we will force the clock to tick, thus updating the circuit state.
While viewing the subcircuit, we can poke at the clock pin to have it switch from low (0) to high (1) and vice versa.
This lets us step through time, one cycle at a time.

We observe that the counter counts as expected and that poking the `BatchHandled` button resets the counter for a new batch.

But a single CookieWatcher™ that we have to keep poking isn't very useful or efficient!
What we really want to do is connect multiple CookieWatcher subcircuits to create a Cookie Baking Notification System (or CBNS) capable of automatically monitoring any number of baking batches.

### Main Circuit Design

**Switch to the "main" circuit**. To do this, double-click on the word "main" at the top of the left-hand panel. (Should be above the words "CookieWatcher")

The main circuit should currently contain the clock, one button, and 2 LEDs, which were placed there with some wires.

**Note that** the wires were placed to mimic the grading circuit. Your CookieWatcher subcircuit should connect to those wires exactly! If you need to move any wires, the autograder will fail! Let me know immediately if you have any trouble with this!


1. The clock is available in the "Wiring" menu
2. Add the remaining five buttons (from "Input/Output")
3. Add 6 CookieWatcher subcircuits. To insert a subcircuit, **single-click** on the "CookieWatcher" entry in the left-hand pane. Then, click in the main circuit to place it somewhere. It will appear as a small box. Do this 6 times.
4. With the arrow tool active, hover over the four dots on a CookieWatcher circuit. Notice that the left-hand ones are blue, meaning they are unconnected and expecting an input. The right-hand ones are dull green now, meaning they output a "0". We call these dots "pins." Hovering over a pin tells you the pin's name, assuming you have given that pin a label. For example, hovering over the top pin on the right-hand side of a CookieWatcher should show the name of our CookiesBurnt pin.
5. Add 12 LEDs (also in "Input/Output")
6. Connect and arrange the components similarly to the figure.

![The completed circuit in Logisim](images/CookieWatcherMainCircuit.png)

**Your circuit should now be done**.

Like before, we can test it by poking the clock to force it to tick.
To test this circuit, let's update the clock automatically at some fixed frequency.
Let's say 128 times a second (or 128 Hz.)
Under the "Simulate" menu, go to "Ticks Frequency" and select "128 Hz".

Now, under "Simulate," also choose "Ticks Enabled" (or use **CTRL-k**).
The clock automatically ticks away, incrementing the counter by advancing the circuit state.

As a result, each CookieWatcher circuit will eventually turn on its corresponding lights.
At 128 Hz, the bottom light should come on in about 8 seconds, which informs the ever-wistful Grandma Ann's employee that a batch of cookies is done.
The employee would then take out the cookies, put in a new batch, and press (i.e., poke) the batch's button to reset the timer.

If, for any reason, this is not done, the top light will come on.
This lets the certainly wistful worker know that the cookies have been burnt.
The worker should throw out the batch, add a new one, and press the reset button.
At a clock rate of 128 Hz, the top light will come on after about 12 seconds.

**Make sure that your circuit is working as designed**.
You should understand what each component is doing and why they are doing it.

Ask yourself the following (you do *not* have to submit answers):

* Under what conditions, exactly, does the CookiesDone light turn on?
* Under what conditions, exactly, does the CookiesBurnt light turn on?
* When the user pokes a button, what happens? How does the counter respond?

**A.1**: Complete the CookieWatcher subcircuit and use it within the Cookie Baking Notification System as described above.

## Part B: Register File

It is now time to implement a small piece of an authentic piece of processor: The Register File.

First, it is good to note that Logisim has a detailed documentation set.
Go to the "Help" menu and choose "**Library Reference**."
You will be able to read detailed information about each component within Logisim,
including how to use the components, their different input and outputs, and the
various ways you can configure them.
You are using several never-before-seen components in this lab.
The technical library will significantly assist you in understanding them.

A **register file** is a subcircuit that lets the surrounding circuitry read from one or two registers.
The registers themselves are chosen dynamically.
A register file also lets the surrounding circuitry optionally write to one register, which is also chosen dynamically.
In this lab part, you will build a register file with two read ports and one write port.
That means your register file circuit should let outside circuitry read two registers at a time while also supporting writing to one register at a time.
You should support four registers in total.
Each register must hold 16 bits of data.
Use Logisim's built-in **register component**.

**Note**: The two registers to read do not necessarily have to be different. For example, it is valid to read from $r0 and $r1 but just as valid to read from $r2 and $r2 simultaneously.

Here is a picture of what your register file subcircuit, *symbolically*, looks like.
The slash indicates more than one bit of data. (In our case, this is a 16-bit bundle for the data lines and a 2-bit bundle for the register selection.)

![The abstracted register file subcircuit](images/RegisterFileAbstraction.png)

* ReadRegister1 specifies which register should be read from. That register's data should be presented on the ReadData1 output.
* ReadRegister2 specifies which register should be read from. That register's data should be presented on the ReadData2 output.
* WriteRegister specifies the register to which to write.
* WriteData is the 16-bit data to write.
* WriteEnable is a wire that indicates, if "1", that WriteData should be written to the register indicated by WriteRegister. On a rising clock edge, the data will be written to the specified register. If "0", however, the WriteData will be ignored, and no register will be updated.
* Clock conveys the clock signal.

Before starting, ask yourself the following questions:

1. How can we tell how many bits will be outputted on ReadData1? On ReadData2?
2. How can we tell how many bits specify ReadRegister1 and ReadRegister2?
3. How can we tell how many bits specify WriteRegister?
4. How can we tell how many bits specify WriteData?
5. How can we tell how many bits specify WriteEnable?
6. Why is WriteEnable necessary?
7. Why does the circuit not have ReadEnable inputs?
8. Why does the register file have a clock input? Why doesn't it just use its internal clock instead of requiring a clock from outside circuitry?

Many of these questions can be easily tackled by considering what would happen if you omitted those details and observing the ensuing chaos.

To assist you, here are some tips about sizing different bit widths:

1. Since the registers are 16 bits wide, and since ReadData1 will output all the contents of a register, ReadData1 will be 16 bits wide. Similarly, ReadData2 is also 16 bits.
2. Since only four registers exist, a mere 2 bits are needed to "name" each register. The register of the name 00 is register 0, 01 is register 1, and so on. ReadRegister1 and ReadRegister2 are, therefore, each 2 bits wide.
3. WriteRegister describes which register of the four to write to. Therefore, WriteRegister is similarly 2 bits wide.
4. WriteData will consist of the data to write to the register, which is as large as the register itself: 16 bits.
5. WriteEnable says whether or not a register write should be performed. Since it is a yes or no question, the wire is a simple one-bit input.

Here are some general tips to help you implement the register file:

* The data written to a register must be 'given' to *any* of the four registers in the register file (i.e., your circuit must be able to write to any register.)
* Registers can be made read-only by setting one of their pins appropriately. This lets you control which register, if any, is written to. Ensure that the registers' contents that are not being written preserve their original values.
* Given multiple inputs, a *multiplexer* lets you select from precisely one of them. This component is under the "plexers" category. The number of inputs from which a multiplexer chooses can be configured by changing its "Select Bits" property. Setting this to 2, for instance, lets it choose among four options. Convenient for this case, no? The "Data Bits" property controls the size of the data that flows through.
* A **decoder** has multiple output wires, but only one is true at any given time. It is easy to control which output is true. Decoders are found under the plexers category. A **demultiplexer** is like a decoder in that it sends its input to exactly one of many outputs (the other outputs will be set to 0.)
* **Pins** (whether input or output) can be made to support multiple bits at a time by changing their "Data Bits" property. You can use the poke tool to test different values for an input pin (e.g., to simulate outside circuitry in your subcircuit trying to read different registers.)
* You can poke a register to give it a value. This will let you give each register a different value to ensure the circuitry reads from the correct register (that is, responds correctly to ReadRegister1 and ReadRegister2).

![A partial implementation of the register file subcircuit](images/RegisterFilePartial.png)

In this figure, a not-yet-completed register file is shown. In this example, the outside circuitry requests that a) register 0 is read from and output on ReadData1, b) that register 0 is read from and output on ReadData2, c) that no register is written to since WriteEnable is 0. If WriteEnable were 1, then register 0 would become "0a00" in hex (0000101000000000) on the next clock tick rising edge while the other registers would retain their values. Note that ReadData1 and ReadData2 will then report the value of 0x0a00 when the clock goes high.

**B.1**: Complete a register file subcircuit according to the goals and procedures listed above.

You only need to connect the labels to the appropriate RegisterFile subcircuit ports in the "main" circuit.

### Submission

 For each of the parts (A and B) you should submit one file named `lab8A.circ` and `lab8B.circ`, respectively.
Modify the files inside the `startup` folder within this repository, commit and push your changes, and then submit your repository to the Gradescope assignment for the lab. You can submit it as many times as you want until the deadline!

Let the Grader TA know immediately if there are any problems submitting your work.

1- Use the start-up files given to you!
2— Do not modify, add, remove, or move any input/output pins in those files. They are used to grade your submission.
3- If the grading fails for no apparent reason, please inform the Grader TA!

**Remember**: Gradescope is evaluating your submission; it's ONLY A MACHINE! And as I told you, MACHINES ARE NOT INTELLIGENT!
Also, the autograder script may have mistakes. So, TEST YOUR SUBMISSIONS on your computers. Gradescope will only tell you whether the result is correct or incorrect. Gradescope may be wrong.

**Note:** The grade given by Gradescope may change upon inspection of your circuit.

