Welcome to the EmbeddedTimbre wiki!

Embedded Timbre has been overhauled from the bottom up to make it more modular, easier to use and remove some of its historical but dated roots. It is now completely unit tested. The branch etnew contains this rewrite and will eventually be merged back to master.

Here are several articles to get you started about thinking simpler.
* [Simply Embedded](http://timbreworks.dlinkddns.com/TimbreWorks/resources/Simply-Embedded.pdf) - How to think differently about bare metal systems and minimize complexity.

* [Machines](http://timbreworks.dlinkddns.com/TimbreWorks/resources/machinations.pdf) - crafting code with the notion of combining machines to get the work done.

* [Queues](http://timbreworks.dlinkddns.com/TimbreWorks/resources/Get-a-Queue.pdf) - and how to use this powerful but simple data structure for capturing segments of data flow or control flow

* [Timeout!](http://timbreworks.dlinkddns.com/TimbreWorks/resources/AboutTIme.pdf) - setting limits on executions or timing when things will happen are easy with a simple hardware counter and a bit of code.

Here is an example of how one machine and a timeout can be combined to create a blinking pattern for an LED:

	void blinkBlink(void)
	{
		static struct {machine action; Long time; int next; } sm[] =
		{	{initLed,  100 TO_MSECS,	1},
			{greenOff,	700 TO_MSECS, 	2},
			{greenOn,	100 TO_MSECS,	3},
			{greenOff,	100 TO_MSECS,	4},
			{greenOn,	100 TO_MSECS,	1}};
		static Timeout bto = {0};
		static int state = 0;
	
		if (checkTimeout(&bto)){
			sm[state].action();
			setTimeout(sm[state].time, &bto);
			state = sm[state].next;
		}
		activate(blinkBlink);
	}

Latest additions include the TEA interface and associated machinery. One pattern for the above example for low power using this interface is:

	void blinkBlink(void)
	{
		static int state = 0;
		static struct {machine action; Long time; int next; } sm[] =
		{	{initLed,  100 TO_MSECS,	1},
			{greenOff,	700 TO_MSECS, 	2},
			{greenOn,	100 TO_MSECS,	3},
			{greenOff,	100 TO_MSECS,	4},
			{greenOn,	100 TO_MSECS,	1}};

		sm[state].action();
		after(sm[state].time, blinkBlink);
		state = sm[state].next;
	}

Or:

	void blinkBlink(void)
	{
		greenOff();
		after(700 TO_MSECS, greenOn};
		after(800 TO_MSECS, greenOff};
		after(900 TO_MSECS, greenOn};
	}
	void init() {
		every(1000 TO_MSECS, blinkBlink};
	}

More to follow...

Website: http://timbreworks.dlinkddns.com/timbreworks/