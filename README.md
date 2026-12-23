# Buck-Boost Converter — Engineering Design Journal

## Entry 001 — Introduction to DC-DC Converters: Buck and Boost

**Date:** December 22, 2026

**Time spent:** Approximately 8 hours

**Project Phase:** Phase 1 — Research and Fundamentals

**Section:** 1.1 — Understand DC-DC Converters

---

### 1. Objective

Develop a foundational understanding of DC-DC converters, specifically buck and boost converters, before progressing towards the design and implementation of a physical buck-boost converter.

Since I had limited prior knowledge of circuit theory, my objective was to understand the purpose of these converters, their basic circuit topologies, and how their individual components contribute to voltage conversion.

### 2. Background / Theory

DC-DC converters are electronic circuits that convert a direct current (DC) input voltage into a different DC output voltage.

Two fundamental types of switching converters that I studied were buck and boost converters.

**Buck Converter (Step-Down Converter)**

A buck converter reduces the input voltage to produce a lower output voltage.

For example, a 12 V input could be converted into a regulated 5 V output.

I studied its basic topology and the roles of its main components, including:
- MOSFET switch
- Diode (in an asynchronous buck topology)
- Inductor
- Capacitor
- Load

I learned that the converter uses switching operation to control the energy delivered to the output. The inductor and capacitor work together to smooth the output and maintain a relatively stable DC voltage.

**Boost Converter (Step-Up Converter)**

A boost converter increases the input voltage to produce a higher output voltage.

For example, a 5 V input could be converted into a higher 12 V output.

I studied its circuit topology and the functions of its main components:
- MOSFET switch
- Diode
- Inductor
- Capacitor
- Load

I learned that the inductor stores energy during one switching interval and transfers energy towards the output during another. This allows the output voltage to be greater than the input voltage.

### 3. Work Completed

- Studied the fundamental purpose of DC-DC converters.
- Investigated the operation and topology of buck converters.
- Investigated the operation and topology of boost converters.
- Identified the main components used in both converter topologies.
- Compared the differences between step-down and step-up voltage conversion.
- Studied how switching operation enables voltage conversion.
- Developed an initial understanding of how inductors and capacitors contribute to energy transfer and output voltage stability.

### 4. Engineering Decisions

At this stage, I have not selected a specific buck-boost topology or controller IC.

However, I established that the project should focus on a switching DC-DC converter capable of both increasing and decreasing its input voltage.

Understanding buck and boost converters individually provides the foundation for studying how their functions can be combined into a buck-boost converter.

### 5. Problems Encountered

Coming into this project without a strong background in circuit theory, understanding the function of individual electronic components and how they interact within a switching circuit was initially challenging.

In particular, understanding the relationship between switching operation, energy storage in inductors, and output voltage required additional time and review.

I dedicated approximately eight hours to developing this initial understanding rather than immediately moving into circuit design.

### 6. Solutions / Investigation

I used technical learning resources from Monolithic Power Systems (MPS) to study the two converter topologies.

The resources helped me understand the circuit configurations, component functions, and fundamental operating principles of each converter.

**References:**

1. Monolithic Power Systems — Buck Converters: https://www.monolithicpower.com/en/learning/mpscholar/power-electronics/dc-dc-converters/buck-converters

2. Monolithic Power Systems — Boost Converters: https://www.monolithicpower.com/en/learning/mpscholar/power-electronics/dc-dc-converters/boost-converters

### 7. Evidence

The following materials should be retained as supporting documentation:

- Buck converter topology diagram.
- Boost converter topology diagram.
- Personal notes explaining the purpose of each component.
- Comparison of buck and boost converter operation.
- Reference articles used during research.

### 8. Next Steps

- Continue studying the fundamental principles of DC-DC converters.
- Develop a deeper understanding of inductor and capacitor behaviour.
- Investigate how current and voltage change during switching intervals.
- Study the relationship between PWM, switching frequency, and duty cycle.
- Progress towards understanding how buck and boost functionality can be combined.

### 9. Key Takeaway

This initial learning session established my understanding of two fundamental switching converter topologies.

The main distinction is that a buck converter reduces voltage, whereas a boost converter increases voltage. Although their purposes differ, both rely on switching operation and energy storage components to achieve voltage conversion.

Understanding these two circuits individually provides the foundation necessary to study and eventually design a buck-boost converter.

