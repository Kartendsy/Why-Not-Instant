+++
title = "PipeX"
date = 2026-11-29T14:50:03+07:00
draft = false
tags = ["1.12.2", "CleanroomMC", "Tech"]
description = "PipeX is a lightweight, performance-friendly logistics mod"

[cover]
  image = "/images/mods/pipex-banner.png"
  alt = "Pipex Banner"
  relative = false
+++

## Overview
PipeX is a lightweight, performance-friendly logistics mod for Minecraft 1.12.2 (Forge & CleanroomMC). Inspired by Pipez, it focuses purely on clean, reliable transport for Items, Fluids, and Forge Energy (FE) without unnecessary bloat, complex GUIs, or heavy tick overhead.

## Downloads & Source
- **CurseForge:** [Download](https://curseforge.com)
- **Modrinth:** [Download](https://modrinth.com)
- **Source Code:** [Codeberg](https://codeberg.org/Sucat) / [GitHub](https://github.com/Kartendsy)

## Features
- Three Dedicated Pipe Types:

    - Item Pipe: Transfers up to 16 items every 10 ticks across connected inventories (IItemHandler).
    - Fluid Pipe: Transfers up to 200 mB/t across tanks and fluid-handling machines (IFluidHandler).
    - Energy Pipe: Transfers up to 1,000 FE/t across generators, storage cells, and machines (IEnergyStorage).

- One-Click Wrench Configuration:

    - Right-Click any pipe connection arm with the Pipe Wrench to toggle between Connected (Insert) and Extract modes.
    - Shift + Right-Click any pipe with the Pipe Wrench to dismantle and pick it up instantly.

- Lightweight Network Scanning:

    - Uses bounded Breadth-First Search (BFS) routing to keep server TPS smooth even in dense tech setups.

- Clean Multipart Models:

    - Crisp 16x16 pixel-art models with per-arm hitboxes for accurate wrench interaction

## Installation
1. Craft Item Pipes, Fluid Pipes, or Energy Pipes alongside a Pipe Wrench.
2. Place pipes between your source container/generator and target machines.
3. Right-Click the pipe end connected to your source block with the Pipe Wrench to switch it into Extract mode.
