This is a simple example of how to use NautilusTrader's **Timer** feature in a strategy.

The strategy works by running action at regular time intervals while also handling market data events.
It shows how **timer events** and **market data** can work separately at the same time.

**What this strategy does:**

- Uses **NautilusTrader’s timer** to trigger events on schedule.
- Handles **market data** and **timer events** independently.

This helps you see how timers work alongside market data processing without interfering with each other.


==========

This example demonstrates how to use timers in a trading strategy - executing actions at regular time intervals, independent of incoming data.

The Key Concept: Timers
Two things happen simultaneously:

Data-driven: on_bar() is called when each 1-minute bar arrives
Time-driven: on_timer() is called every 3 minutes, regardless of data
strategy.py - What it does
Setup (on_start):

self.clock.set_timer(
    name="every_3_minutes",
    interval=pd.Timedelta(minutes=3),
    callback=self.on_timer,
)
Creates a timer that fires every 3 minutes and calls on_timer()

Two callbacks running:

- on_bar() - Called for EVERY bar (every minute)
- on_timer() - Called EVERY 3 MINUTES
Example timeline:

23:01 → on_bar() called (bar 1)
23:02 → on_bar() called (bar 2)
23:03 → on_bar() called (bar 3)
23:03 → on_timer() called ← Timer fires!
23:04 → on_bar() called (bar 4)
23:05 → on_bar() called (bar 5)
23:06 → on_bar() called (bar 6)
23:06 → on_timer() called ← Timer fires again!

run_example.py - What it does
Same as example 01, but:

- Uses a helper function prepare_demo_data_eurusd_futures_1min() to load data (cleaner)
- Runs the timer-based strategy instead of the simple counting strategy

Real-world use cases for timers:

- Rebalancing: Every hour, check and rebalance portfolio
- Risk checks: Every 5 minutes, verify position limits
- Reporting: Every 30 minutes, log performance metrics
**- Market scanning: Every 15 minutes, scan for new opportunities**
- Heartbeat: Every minute, confirm system is alive
The timer runs independently of market data, so even if no bars arrive, the timer still fires.