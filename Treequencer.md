# Treequencer
Binary tree based sequencer.

### Clock
Sends the clock trigger that moves the sequence forward.

### Gate
If in sequence trigger mode this changes the current sequence. If not it acts the same as the clock.

### Reset
Resets to the first node.

### Sequence Completed
Triggers when the end of a sequence has been reached.

### VOct Out
Sends out the current node value divided by 12 to be used as octave control. Node values higher than 8 will still output here.

### Chance Mod
Globally offsets all node chance values. Can be controlled with voltage.

### Hold
Overrides clock value and keeps outputting current node values.

### Bounce
When bounce is enabled the sequence will iterate backwards once it has reached the end instead of just restarting back to the first node.

### Trigger mode.
The Step trigger mode will randomly select one child node and move to it when the Gate trigger is activated. The Sequence mode instead limits the movement to one sequence and activating the Gate will change the selected sequence. You can iterate the sequence with the clock input.

### Outputs 1-8
Node values 1 through 8 will activate these corresponding output triggers. Values higher and lower than 8 will not be output here but will still output to VOct.
