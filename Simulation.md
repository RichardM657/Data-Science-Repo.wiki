# Chapter 1: Models

## 1.1 Introduction
**Model**: conceptual framework describing a system

**Simulate**: perform experiments using computer implementation of the model

**Analyze**: draw conclusions from output

**Deterministic and Stochastic:**

[DE]
Stochastische Modelle können dabei Unsicherheiten explizit berücksichtigen. Deterministische Modelle setzen dagegen voraus, dass alle zu berücksichtigenden Parameter hinlänglich bekannt sind. Stochastische Modelle dienen somit der Entscheidungsfindung unter Unsicherheit.

[ENG]
Stochastic models can explicitly take uncertainties into account. Deterministic models, on the other hand, assume that all parameters to be considered are sufficiently known. Stochastic models are thus used for decision making under uncertainty.

### 1.1.1 Model Characterization:

1. A system model can be _deterministic (no randomness)_ or _stochastic (includes randomness)_. Discrete-event simulation is flexible for accommodating stochastic components in models.
2. System models can be _static (time-independent)_ or _dynamic (time-dependent)_. Dynamic models consider time as a significant variable, especially when events affect probabilities over time.
3. Dynamic models can be _continuous (modeled with differential equations)_ or _discrete (state changes at specific times)_. Systems like queuing and inventory are typically modeled discretely due to state changes at specific events.

![image](https://github.com/RichardM657/Data-Science-Repo/assets/128396067/3d59992e-bd04-4948-a7c3-c302037ad892)

### 1.1.2 Algorithm for Simulation-Models:

(1) Define analysis **goals and objectives** for the identified system.

(2) Create a comprehensive **conceptual** model of the system, considering state variables and dynamics.

(3) Transform the conceptual model into a **specification** model, using data or stochastic models if needed.

(4) Develop a **computational** model as a computer program, choosing between general-purpose and simulation languages.

(5) **Verify** the correctness of the computational model compared to the specification model.

(6) **Validate** the computational model by comparing it to the real system, using techniques like comparing output with an expert's evaluation or interactive computer graphics.


## 1.2 Single Server Queue

* A single-sever service node consists of a server plus its queue
* If there is only one service technician, the machine shop model from section 1.1 is a single-server queue

![image](https://github.com/RichardM657/Data-Science-Repo/assets/128396067/afb7c0ec-75d0-448d-8307-9acc61f024d4)


**Queue discipline:** (the algorithm used when a job is selected from the queue to enter service)
* **FIFO** – first in, first out
* **LIFO** – last in, first out
* **SIRO** – serve in random order
* **Priority** – typically shortest job first (SJF)

FIFO is also known as first come, first serve (FCFS):
* The order of arrival and departure are the same
* This observation can be used to simplify the simulation
* Unless otherwise specified, assume FIFO with infinite queue capacity.

Service is _non-preemptive_:
* Once initiated, service of a job will continue until completion

Service is _conservative_:
* Server will never remain idle if there is one or more jobs in the
service node


* The _arrival_ time of job i is ai.
* The _delay_ of job i in the queue is di ¸>= 0.
* The _time that job i begins service_ is bi = ai + di.
* The _service time_ of job i is si > 0.
* The _wait_ of job i in the service node (queue and service) is wi = di + si.
* The time that job i _completes_  service (the departure time) is ci = ai + wi.

![image](https://github.com/RichardM657/Data-Science-Repo/assets/128396067/06ccced8-3b79-4dfb-a38b-9f14144991aa)


## 1.3 A Simple Inventory System


# 2. Random Number Generation
## 2.1 Lehmer Random Number Generation
## 2.2 Monte Carlo Simulation

There are two approaches to probability, one approach is experimental (**empirical**), the otehr is theoretical (**axiomatic**):

With Empirical Probability, we perform an experiment many
times n and count the number of occurrences na of an event
A
The relative frequency of occurrence of event A is na/n
The frequency theory of probability asserts that the relative
frequency converges as Pr(A) = lim n → ∞ (n_a/n)





# 3. Discreter-Event Simulation