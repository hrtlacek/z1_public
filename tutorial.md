# $z^{+1}$ Tutorial

## 01 Creating Nodes, Connecting Nodes
- Holding '?' shows a menu with shortcuts. 
- New Nodes are created via `tab` or double click.
- Nodes can have positional arguments and named attributes (imagine `[filter 1000 @res 0.9]`. This node does not exist [don't worry, there are many filters] but we might imagine 1000 to be the cutoff and 0.9 the resonance as a named attribute)
- inputs and outputs are little triangles on the borders of nodes.
- By default, signals run left to right. But: Nodes can be rotated (press 'r') and inputs/outputs can be configured to be positioned not in their standard location (this is useful for waveguides e.g.). 
- To get an overview of your patches & built-ins, use the 'addNode' button in gui.
- The `output` node currently has a double function: It is used as the output to your soundcard and as an outlet of a loaded subpatcher/abstraction

### Your fist patcher
- Create a new patcher, press 'New' in the toolbar.
- Make a node `phasor 100`. This generates a 0-1 ramp at 100 Hz. Make a `twopi` node, multiply them. You could press 'm' to make a new multiplication node or just make a node and type `*`.
- *turn down you speakers / headphones as we will next produce a sound with no attenuation.*
- route the result from the multiplication to a new `sine` node and that to an `output` node.

**You have created a sine wave oscillator!**

- Make a comment: press `c`. A comment block appears, click in it and edit it. You can use markdown code in here, so `# My osc` will render a heading.

It should look somewhat like this:.

![Tutorial 01](img/tutorial/01.png)


While we are at it, lets add a `fader` node:

![Tutorial 01](img/tutorial/01.02.png)

For the sake of exploration, let's quickly listen to the signal that goes into our `sin` node. Turn down the volume on the `fader` node and try to *bypass* the sine: select it and press 'b':

![Tutorial 01](img/tutorial/01.03.png)


## 02 Inspecting
- Either open you patcher from `01 Creating Nodes` or `patchers/tutorial/01_sinOsc.json`.
- Inspect the signals that are flowing through the patch: Hover over the wire.
- By default, you will get a numeric readout. Press `space` to switch between available readout modes: 
    - numeric
    - Peak meter
    - Oscilloscope
    - spectroscope

![Tutorial 02](img/tutorial/02.png)


### 02.1 Scopes
There are a number of options for closer signal inspection. These are Nodes that can be placed on the canvas. 

Currently, there are two one on-canvas inspection tools: `readout` and `meter`.

Additionally, there are plotting nodes. Their plot will show up in the scope sidebar.

The scope sidebar can be toggled with `shift+S`.

Add scopes to your patcher:
- readout
- meter
- scope
- spectroscope
- histogram
- cross-correlation

![Scopes](img/tutorial/02.1.png)

## 03 Interaction

$z^{+1}$ is currently built to interact with patches either via midi or osc. It can create generative pieces but sometimes one needs to simply adjust a value in real time.

Let's make our sine wave generator interactive by adding a `numberBoxFlot` node. Pressing `F` also creates these.

Hook it up to our phasor to control its frequency.

Changing the value of that number box can be done by clicking and writing a number in there but there is a much more convenient way: The V-menu.
### 03.1 V-Menu to adjust Values
Box-select the float number box. Press `v`. A menu appears. 
- Just moving the mouse/curso up and down adjusts the value (you don't have to click anything).
- Arrow keys up and down decide how 'fast' the value changes when the mouse is moved.
- click or enter accepts the current value
![Scopes](img/tutorial/03.1.png)


## 04 Multichannel Signals
Most nodes can deal with multichannel signals automatically. In fact, many nodes can deal with matrices even, so two-dimensional signals. 

Let's make our original sine wave more interesting: We will spread 5 sine waves around a fixed frequency that we can control.  

- make a node: `sp.gauss 5 0 1000`. This generates a 'spread', a vector signal. 
- Make an addition node ('a' or a new node '+')
- add the spread to our `numberBoxFloat` and plug that into the Phasor.
- At the end of our chain, before the output, create an `Average 1` node. This will sum up the 5 channels to 1 and normalize.

See image below, added nodes are highlighted. What is also Visible in the image is that all channels are 'scoped' at the same time. 


![Multichannel](img/tutorial/04.1.png) 


The fact that we can see multiple plots in the scopes is particularly useful when you develop an effect (say, a filter) and send a vector to one of its parameters: You can observe it reacting differently at different settings. A simple example can be seen in the next figure (Here, we are using the `constVec` node to generate a vector of cutoff frequencies, feeding into a onepole filter abstraction).

![Multichannel](img/tutorial/04.2.png) 

To generate interesting variations or patterns, the `sp.*` ('spread') object family can be used. For example here are two differently generated random signals:

![Multichannel](img/tutorial/05.03.png) 

These random numbers are generated deterministically and their seed can be adjusted. This is very handy for creating all sorts of feedback systems that sound the same the next time you open the patch.

## 05 Control
$z^{+1}$ features a sample accurate messagedomain.
To access it, create a new msgCodebox. The language running in here is still under development and a bit unusual. It can be used to control polyphonic parts of patches (polybox, poly).
For now, lets try to give our sine wave an amplitude envelope.

First, create a new node: `lparam env`. This will create a new lparam ('line param') object named 'env'. 'env' is just a name, you can pick any.

Then put the following code in the codebox:
```
b = metro(1n*0.8)
l = [1,0.1,0,1000]
on b {
l=>send(env)
}
```

A couple of things are happening here:
- a metronome, creating events, is defined, firing at a speed of 1 bar. What is also demonstrated is that we can just multiply these values (arbitrarily by 0.8 in this case). The tempo is currenlty set to 150 BPM and cannot be changed (to be implemented).
- a list `l` is defined. 
- `on b {...}` makes everything within the curly braces to happen on the event `b` (the metro)
- the `=>` operator can be used to chain operations. Here the list `l` is passed to the `send(<name>)` function, which can be used to send lists to named `lparam` objects.
- The `lparam` object expects lists of value-time pairs: In the end the `lparam` goes to the value 1 in 0.1 milliseconds and to 0 in 1000 milliseconds.

![Multichannel](img/tutorial/05.1.png) 

Note, in the image, we have also added a `Fader` node in order to mute, solo or attenuate our sine waves.


In the end, we can use the line to control the amplitude of our synth by using it in a multiplication, see next figure. Also, the code was changed slightly to give a bit more interesting results. Notice the use of a `choice` function in our list, causing our envelope to have 50ms release 50% of the time and 200 ms otherwise.

![Multichannel](img/tutorial/05.2.png) 




## 06 Rendering to Disk

Assume you tweaked the above synth to your heart's content. How to record it? At the moment, `z1` has no real 'record to disk' functionality (we can record to ram using `buffer` and `record` e.g.). But if you have compiled `z1` yourself, you are all set up to do something even better: Faster-than-real-time offline rendering. 
In a terminal, go to your patch and enter:

 ```sh
cargo run --release --bin render_offline -- --patch mypatch --length 10 --out myrecording.wav
```

## 07 Abstractions
We will now create a simple 'abstraction', a reusable patch. It will be a simple down-sampler.
![Abstractions](img/tutorial/07.png) 

Notice, we have made use of an input and an output node. These will be the ins and outs of our abstraction. 

**Also, we plugged in a sinOsc, a sine was oscillator into the input node's input.**
This is causes the sine oscillator *to be used as long as we are not using our abstraction* in a different patch. So we can use it for testing and development.

There is an additional new object: `argIn` (drawn as '#in'). It allows us to create an argument for our abstraction but also an input at the same time. So our downsampler can later be used like `downsampler 0.4` but also with a live input controlling the downsampling amount.


### Localvars
`localvar` objects are a bit like connections without patchcords. 
They can be used to make patchers very clean and be a bit quicker.

For example, we could want to clean up our patch a bit, giving a name (local variable) to both our input and our rate. 

- Make a new node, `localvar x`. You will see a new node pop up that just shows an italic 'x'. Do the same for 'r'.
- use `x` for input signal and `r` for the rate.
- You can then use `localvar r` or `x` anywhere in this (local) patch to get that information. 
- Notice in the screenshot below that we can even make a `* r` node when we defined `r` via `localvar`

![localVar](img/tutorial/07.1.png) 


Related: `[param]`, `[lparam]`, `[vparam]`. See message domain and polyphony section.

### Editing Abstractions in-place
This application comes with a couple of abstractions. For example make a new patcher and create a node `bitcrush`. You can inspect and even edit (careful, this is permanent and will influence all patchers that use this abstraction) it by rightclicking the node and choosing 'edit':

![localVar](img/tutorial/07.02.png) 

Inside, you can inspect how it is made, and hopefully (as in this case) find some references or explanations.


![localVar](img/tutorial/07.03.png) 


Notice the 'signal in' and 'bits' comments underneath the inlets. This is shown automatically as soon as you use the `@comment` attribute in an `in` node.

You can get back one level 'up' by using the `back` button in teh top left corner of this screenshot or by pressing 'u' (think 'up'). 

## 08 Message Domain Control

A `MsgCodebox` node (search for it in the Add node menu) runs a small
text language at **message rate**, not sample rate: it only does
something when a trigger fires, rather than every sample like a
`DSLCode`/signal node does. It's for sequencing, control logic, and
addressing other parts of your patch by name.

### A simple metro

```
out1 = metro(500)
```
Create a `MsgCodebox` with this text and wire `out1` into a `Scope`. It
sends a bang every 500ms. `metro(4n)` uses a tempo-relative duration
instead (a quarter note, at `self.tempo`/`global.tempo`, see below) --
`4n`, `8n`, `16n`, etc. Combine several timers with `+`:
```
out1 = metro(300) + metro(200)
```

### on { } blocks

Group several statements so they only run when a specific trigger
fires:
```
m = metro(100)
c = m => count(8)
on m {
  out1 = c
}
```
`count(8)` counts 0..7 and wraps, advancing once per `m`. Braces are
optional for a single statement: `on m emit(60)`.

### Sending to a named target

`send(name)` writes a value to any `Param`/`LParam` node elsewhere in
the patch that was given that same name:
```
m = metro(4n)
on m {
  m => 0.8 => send(cutoff)
}
```
Addressing works hierarchically too, reaching into a subpatch/instance
by path: `send(bd_01/gate)`.

### Driving a `Poly` node

Wire a `MsgCodebox`'s `out1` directly into a `Poly` node's message
inlet to trigger notes. A dict literal's fields become that voice's
named `Param`s (here `note`/`vel`):
```
metro(500) => {note=60, vel=0.8} => out1
```
A field can be a list, in which case it's stepped through once per
firing: `{note=[60,64,67], vel=0.8}`. A nested list fires a chord --
every element lands on its own voice at once.

### Reading the inlet

A `MsgCodebox`'s own `in1` inlet is itself a trigger: anything wired
into it fires the box. A bare `in1` is the trigger itself, not its
data -- read a delivered field with `in1[name]`:
```
out1 = in1[vel]
```

### State and branching

A plain `name = expr` assignment persists across firings, so you can
accumulate:
```
m = metro(100)
on m {
  n = n + 1
  out1 = n
}
```
`if (cond) { ... } else { ... }` branches normally (braces optional for
a single statement each side):
```
if (n == 8) { n = 0 } else { out1 = n }
```

### Multiple outputs

`emit(...)` sends a message without an `=>` chain. `out=N` targets
output pin `N` (default is `out1`); named fields build a dict the same
way a `=>`-chained one does:
```
out1 = metro(20)
emit(note=60, vel=100)
emit(out=2, note=70, vel=90)
```

### Presets and tempo

`preset(path, N)` recalls a previously recorded preset `N` of the
`Subpatch`/abstraction instance at `path` (a non-integer `N`
interpolates between the two nearest recorded presets). `self.tempo`
reads/sets this one `MsgCodebox`'s own tempo; `global.tempo` is shared
process-wide, so setting it from one box affects every `Nn` literal
everywhere:
```
global.tempo = 140
```

## 09 DSL Codebox
The DSL (Domain Specific Language) Codebox allows to write simplistic code to process audio sample-per-sample. At the moment, delays, and buffers are not supported, rather, it is used for distortions, switching, and especially when calculating filter coefficients it come in handy.

Say, we want to implement a simple one-pole lowpass filter (see the actual filter below in section *filters*). We find for example [here](https://www.musicdsp.org/en/latest/Filters/237-one-pole-filter-lp-and-hp.html) that our coefficients shall be calculated as follows:
$ x = e^{-2 \pi f / sr}.$
$ a0 = 1-x$
$ b1 = -x$
It really wouldn't be very convenient to translate this to a node based network (it is possible of course). Rather, it would be nice to copy paste the code we found on that website and have a little DSL-Codebox calculate that for us.  

Create a new patcher, make a new `[DSLCode]`-Node and enter the following code:
```
f = in1
x = exp(-2*π*f*sr)
a0 = 1-x
b1 = -x

out1 = a0
out2 = b1
```
As you see, I used the Greek 'pi' symbol here. On linux at least, it is very easy to configure a shortcut to type greek symbols, which can be very handy sometimes. You can also just use `pi` instead of `π`.

This should result in a codebox with one inlet and two outlets:

![localVar](img/tutorial/09.01.png) 

Often, we might combine this with `localvar` objects like so:

![localVar](img/tutorial/09.02.png) 

But essentially any signal can flow through this codebox. If you want to create a distortion, you can:

![localVar](img/tutorial/09.03.png) 


## 10 Working with Buffers

Make a new patch an create a node `[Buffer foo 10]`. Here, 10 is its length in milliseconds. (We can specify its length in samples as well by using the `@samps` attribute.)
You will see a little 'script' button. Pressing it will expose this buffer's init-script. This is run exactly once on startup of the patch (and each time you change it). The language in here is simply python and numpy is imported as `np` by default. This enables us to write the following:

```python
b = buffer("foo")
x = np.random.random(b.N)
b.fill.array(x)
```
Here, `b.N` gives us the number of samples of the buffer. `b.fill` supports a couple of functions (like `sine`, `tukey`, `sineSum` see the `python/z1_buffer.py` script) and is easily extendible.
![localVar](img/tutorial/10.01.png) 




To inspect if this, we hold `ctrl` (or command on mac) and double click on the buffer object. A little pop-up should open, showing us the buffer's contents.

![localVar](img/tutorial/10.02.png) 

The following objects can currently be used with a buffer (reference it by name):
- `index`
- `play`
- `record`
- `convolve`




## 11 Delays, Filters

## 12 Analysis

## 13 Polyphony

Simplest, minimal poly synth setup:
![localVar](img/tutorial/13.01.png) 


- polybox
- poly
- voiceTimer
- free

## Hot-swapping


## Matrix Signals

## Python prototyping and TTD



