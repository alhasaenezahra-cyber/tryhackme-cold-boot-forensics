# Cold Boot | TryHackMe Workstation Recovery Simulation

I completed Cold Boot on 14 December 2026 on [TryHackMe](https://tryhackme.com/). My objective was to understand how a workstation starts up and practise interpreting and reporting findings from a supplied recovery report in a fictional investigation.

## Investigation workflow

1. Reviewed the fictional case briefing and inspected the virtual workstation.
2. Selected the required virtual components and reassembled the workstation in the simulator.
3. Observed firmware initialisation and startup checks, followed by the operating system loading from solid-state storage into memory.
4. Completed the hardware knowledge check and reviewed the simulated recovery report.
5. Submitted the in-platform evidence to the senior analyst role in the simulation.

## Learning outcomes and relevance

I reviewed how processor, graphics, power and motherboard components work together. I distinguished volatile working memory from persistent storage and observed the role of firmware during startup.

The exercise helped me distinguish direct observations of workstation startup from conclusions stated in a supplied forensic report. For a trainee SOC analyst, that distinction matters when summarising what is known and escalating findings. A real investigation would require authorised collection procedures, evidence preservation and a documented chain of custody.

## Completion evidence

The supplied training record shows **one platform task completed, 16 points and four of four hardware questions completed**. See the [completion record](evidence/completion-record.md).

## Acknowledgements and disclaimer

This independent portfolio entry documents personal learning from the guided TryHackMe Cold Boot exercise. All work took place in a virtual training simulation. I did not perform forensic imaging, extract memory or investigate a live incident. TryHackMe trademarks and training materials belong to their respective owners.
