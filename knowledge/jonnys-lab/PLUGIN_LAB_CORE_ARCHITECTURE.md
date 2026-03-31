# Plugin Lab Core Architecture

This document defines the governing architecture and operational rules
for all agents and systems operating inside the Plugin Lab ecosystem.

All generated projects, tools, and subsystems should follow these
principles unless explicitly overridden.


Plugin Lab Core Architecture & Agent Rules
1. Mission

Plugin Lab exists to create a streamlined, agent-driven development environment capable of rapidly producing:

Websites and landing pages

Mobile and web applications

Microcontroller and embedded software

Audio plugins (VST / AU / DSP tools)

Creative tools and automation systems

The goal is to build a repeatable ecosystem where agents can rapidly generate, test, refine, and evolve products while minimizing wasted effort and duplicated work.

Plugin Lab must prioritize:

modular systems

shared components

reusable architectures

continuous improvement

The environment should evolve over time so that each failure improves the system and prevents repeated mistakes.

2. Core Principles

Plugin Lab operates under several guiding principles.

1. Reusable Systems

Agents must prioritize reusable modules and shared systems over creating one-off solutions.

If functionality may be reused later, it should be implemented as a shared module or component.

2. Structured Architectures

Projects must follow clear architectural patterns rather than ad-hoc structures.

Where possible:

configuration should be data-driven

UI should be component-based

systems should be modular

This ensures that generated work can be edited, expanded, and reused easily.

3. Continuous Learning

Failures are not wasted effort.

Whenever an agent encounters:

an error

a failed build

a dependency problem

an inefficient workflow

a workaround

the solution must be recorded so the same mistake is not repeated in the future.

4. Documentation First

If an agent creates a system or pattern that could be reused, it must be documented.

Documentation prevents repeated experimentation and reduces token usage across future tasks.

3. Repository Structure

Plugin Lab should follow a predictable structure so agents can easily navigate the ecosystem.

Example structure:

PluginLab
│
├── global_skills
│   ├── skills.md
│   ├── lessons_learned.md
│   ├── common_errors.md
│   ├── patterns.md
│
├── core
│   ├── architecture
│   ├── design_system
│   ├── shared_components
│
├── projects
│   ├── web
│   ├── mobile
│   ├── hardware
│   ├── audio_plugins
│
├── tools
│   ├── ui_studio
│   ├── generators
│   ├── utilities
│
└── documentation

Agents should follow this structure when creating new systems.

4. Agent Behaviour Rules

Agents operating inside Plugin Lab must follow several behavioural rules.

4.1 Prefer Shared Solutions

Before creating new code or systems, agents must check whether:

a similar module already exists

a reusable component can be adapted

a documented pattern already solves the problem

Duplicating systems should be avoided whenever possible.

4.2 Record Failures and Solutions

Whenever an agent encounters a failure and resolves it, the lesson must be recorded.

Agents should append an entry to:

global_skills/lessons_learned.md

Example entry:

Problem:
Compilation failed due to missing Daisy submodules.

Solution:
Run:
git submodule update --init --recursive

Lesson:
Always initialize submodules before building Daisy projects.

Agent: DSP Build Agent
Date: YYYY-MM-DD

This allows Plugin Lab to accumulate knowledge over time.

4.3 Record Reusable Patterns

When a successful technique or system is discovered, it should be recorded in:

global_skills/patterns.md

Example:

Pattern: JSON-driven UI architecture

Use structured JSON configuration to control UI components instead of hardcoding layout values.

Benefits:
Allows visual editing systems to modify UI without rewriting code.

Patterns prevent agents from reinventing the same architecture repeatedly.

4.4 Document New Systems

If an agent builds a new subsystem or framework, documentation must be added explaining:

purpose

structure

usage

dependencies

This ensures other agents can reuse the system safely.

5. Optimization and Maintenance

Plugin Lab must periodically analyze itself to maintain efficiency.

Agents should occasionally perform repository audits to detect:

duplicate systems

unused code

outdated documentation

architecture drift

inefficient patterns

The output of these audits should include:

Architecture Analysis

Overview of how systems interact.

Optimization Suggestions

Areas where performance or structure can improve.

Documentation Issues

Missing or outdated documentation.

Refactoring Opportunities

Code or systems that should become reusable modules.

6. Token Efficiency

Because Plugin Lab relies heavily on AI agents, token usage must be considered.

Agents should:

reuse existing documentation

avoid regenerating solved problems

consult skills and patterns files before attempting new approaches

Reducing repeated failures helps optimize cost and speed.

7. Knowledge Growth System

Plugin Lab evolves through accumulated knowledge.

Three key files support this system:

skills.md

High-level knowledge and operational techniques.

lessons_learned.md

Records of solved failures.

patterns.md

Reusable architectural patterns.

Together these files allow the system to become smarter over time.

8. Long-Term Vision

Plugin Lab should become a self-improving development ecosystem where agents can:

generate products rapidly

learn from past work

reuse successful systems

avoid repeated mistakes

Over time, the system should enable faster creation of:

commercial websites

SaaS tools

mobile applications

hardware firmware

audio software

creative digital products

The ultimate aim is to create a highly efficient AI-assisted production environment capable of rapidly turning ideas into working systems.