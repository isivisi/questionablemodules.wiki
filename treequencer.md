# Treequencer
Binary tree based sequencer.

# Docs for this module have changed! Please go to https://isivisi.github.io/questionablemodules/treequencer for up to date information.

### Editing Nodes
You can zoom into the screen using your scroll wheel. Right/Left click drag to move around the view, Left clicking a node will open a context menu where you can set the node value, chance, and add children.

### Clock
Clock trigger that moves the sequence forward.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerClock.jpg?raw=true" width="150">

### Gate
If in [sequence trigger mode](https://github.com/isivisi/questionablemodules/wiki/Treequencer#trigger-mode) this changes the current sequence. If not it acts the same as the clock.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerGate.jpg?raw=true" width="150">

### Reset
Resets to the first node.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerReset.jpg?raw=true" width="150">

### Sequence Completed
Triggers when the end of a sequence has been reached.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerSequenceOut.jpg?raw=true" width="150">

### VOct Out
Sends out the current node value divided by 12 to be used as octave control. Node values higher than 8 will still output here.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerVoctOut.jpg?raw=true" width="150">

### Chance Mod
Globally offsets all node chance values. Can be controlled with voltage.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerChanceMod.jpg?raw=true" width="150">

### Hold
Overrides clock value and keeps outputting current node values.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerHold.jpg?raw=true" width="150">

### Bounce
When bounce is enabled the sequence will iterate backwards once it has reached the end instead of just restarting back to the first node.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerBounce.jpg?raw=true" width="150">

### Trigger mode.
The Step trigger mode will randomly select one child node and move to it when the Gate trigger is activated. The Sequence mode instead limits the movement to one sequence and activating the Gate will change the selected sequence. You can iterate the sequence with the clock input.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerTriggerType.jpg?raw=true" width="150">

### Outputs 1-8
Node values 1 through 8 will activate these corresponding output triggers. Values higher and lower than 8 will not be output here but will still output to VOct.

<img src="https://github.com/isivisi/questionablemodules/blob/master/images/treequencerDocs/treequencerOutputs.jpg?raw=true" width="250">
