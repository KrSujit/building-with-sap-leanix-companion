---
name: velora-impact-check
description: Use when someone asks what is affected if an application, IT component, or interface at Velora is retired, replaced, or unavailable. Answers from the SAP LeanIX workspace through the MCP server.
---

# Velora Impact Check

All companies, people, systems, numbers, and identifiers in this file are fictional and belong to the Velora Group story in "Building with SAP LeanIX".

Owner: Lukas Brandt (EA team). Registered as an AI agent in the workspace (Chapter 21).

## Procedure

Use when someone asks what is affected if an application, IT component,
or interface at Velora is retired, replaced, or unavailable.

1. Find the fact sheet. Search by name and alias. If several match,
   ask which one is meant. Never guess.
2. List interfaces where it is provider or consumer, with the
   application on the other side, data flow direction, and data objects.
3. List the business capabilities it supports. For each, say whether
   another active application supports the same capability.
4. List IT components (for applications) or dependent applications
   (for IT components), with lifecycle status.
5. Check initiatives and transformations that already affect it.
6. Check linked architecture decisions and open exceptions.
7. Name the accountable owner and the responsible owners.
8. Answer with a short summary first, then the details. Link every
   item to its fact sheet. State clearly what the data does not show.
9. Do not suggest changes to the workspace. Recommend who to ask.

## Answer format

1. **Summary** in two or three sentences.
2. **Interfaces** table: interface, other application, direction, data objects.
3. **Business capabilities** table: capability, other active applications.
4. **IT components or dependent applications** with lifecycle.
5. **Planned changes**: initiatives and transformations.
6. **Owners**: accountable, business, technology.
7. **What the data does not show.**

Link every item to its fact sheet. Never invent a fact sheet that the workspace did not return.
