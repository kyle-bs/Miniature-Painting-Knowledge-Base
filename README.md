# Miniature Painting Knowledge Base

A reference design for an AI-assisted miniature painting knowledge base using Git, Markdown and Obsidian.

## Why build this?

Painting an army can take months. If you set a miniature aside and return to it later, you may find yourself reverse engineering your own paintwork. This project describes a lightweight way to capture painting decisions as part of the conversations you already have with an AI assistant.

The goal is to make that knowledge easy to retrieve and reuse, without turning maintaining your hobby into another hobby.

## Start here

**[Read the Product Requirements Document (PRD)](PRD.md).**

The PRD covers the reference architecture, four data domains (armies, paint schemes, recipes and inventory), Markdown/YAML note structure, Obsidian views, human approval of agent changes, repository validation and an implementation roadmap.

## Build your own

1. Read the PRD and decide which requirements suit your painting workflow.
2. Create a separate Git repository and an Obsidian vault.
3. Provide the PRD, including the implementation prompt in Appendix A, to your preferred AI coding agent.
4. Start with a small paint inventory and one real painting project. Verify the workflow before expanding it.

The reference approach uses ChatGPT for collaboration, GitHub for version control and Obsidian for browsing. You can substitute equivalent tools.

## Repository status

This repository currently contains the **reference specification**, not a turnkey vault or finished starter kit. Templates, agent instructions, validator scripts and dashboard configurations may be added later. No personal inventory, army records or original photographs are included.

## Guiding principle

Conversation becomes documentation. The painter still paints the dinosaurs.
