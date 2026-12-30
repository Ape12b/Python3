# Python practice journal

A progression of small, day-numbered programming exercises: command-line OOP, Turtle games, data files and Tkinter interfaces. The collection is a learning archive rather than one installable application.

## Where to start

| Area | Examples |
| --- | --- |
| OOP and component state | [Coffee machine](CoffeeMachineOOP/), [Quiz](Day-17/Quiz/) |
| Graphics and event loops | [Etch A Sketch](Day-19/EtchASketch/), [Snake](Day-20/Snake/), [Pong](Day-21/Pong/), [Turtle Crossing](Day-22/TurtleCrossing/) |
| Files and tabular data | [Mail merge](Day-24/mailMerging/), [US states](Day-25/us-states-game/), [NATO alphabet](Day-26/NATO-alphabet-start/) |
| Desktop interfaces | [Tkinter exercises](Day-27/tkinter_project/), [Flash cards](Day-31/flash_card/) |

Run examples separately from their own folder so relative asset paths resolve; e.g. `cd Day-17/Quiz` then `python main.py`. Graphical exercises require a desktop Python installation with Tk support; some data examples also use pandas. No shared environment lock or test suite exists.

## Maintenance and safety

Use the Python source, not the checked-in executable/build artifacts. They are historical outputs, not verified distributions. Never put real credentials, password-manager data, personal notes, or tokens into these exercises; use synthetic or local untracked data only. Older outputs require a separate hygiene and provenance review before reuse. Course/tutorial exercises are shown as practice, not standalone original products.
