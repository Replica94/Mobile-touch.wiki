# Touch
	
Touch based input provides new possibilites for user interface
design. Gestures like "zoom" and "rotate" wouldn't be possible
with only a single pointer: they require two fingers to communicate
the "zoom" or "rotate" gesture. As always, using such device
specific input gestures can be a problem when the user uses other
input methods. Typically one would detect if the user has a touch
input available and enable the touch gestures only then. But this
is not always the solution: sometimes the user has multiple input
methods, such as a mouse and a touch screen, or the user may switch
from touch input to mouse input on fly. A portable website should
support both mouse and touch. Touch input is more often used on mobile apps and games. These usually use multi-touch.
## How touch input differs from mouse input?
 - There can be multiple simultaneous touches
 - Mouse can be hovered over objects without "a press"
 - Touch input has surface area falling under the touch unlike
	mouse, which points to a single point
## Touch getures
 - Tap
 - Double tap
 - Swipe
 - Long press
 - Rotate
 - Scale (pinch/expand)
 - And possibly others
	
## HTML5 touch events.
	
HTML5 has touch events "touchstart", "touchend", "touchmove" and
"touchcancel" for handling different phases of the touch. These
touch events will be generated on touch input only. The mouse 
events "mousedown", "mouseup", "click" etc. are generated for touch
events as well, if the preventDefault() isn't used to prevent event
propagation.
https://developer.mozilla.org/en-US/docs/Web/API/Touch_events
Touch input differs from mouse input quite a bit and this is 
reflected in the touch events:
 
Touch event support for multiple touches (multi-touch) can be a
challenge, but multi-touch is useful, sometimes even necessary
for different touch based widgets. 
Typically one would use a library to handle touch based widgets
unless you are building some application specific functionality
e.g a drawing app, bouncing gnome simulator, HTML5 game...

## [Useful libraries](https://github.com/bebraw/jswiki/wiki/Touch)