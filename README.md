# Tarf Al-Khayt Simulator

An interactive simulator that explains **Tarf Al-Khayt (طرف الخيط)**, a platform for tracking municipal requests. In 9 short steps, the visitor plays the citizen, the employee, and the municipality manager, and follows one request from submission to delivery.

The interface is in Arabic (right to left).

## What it shows

- **Who is responsible:** every step has one named owner.
- **Where the request is:** a clear path across departments.
- **Why it stopped:** an employee must give a reason before pausing a request, and paused time does not count as a delay.
- **Who steps in:** late requests are escalated to the manager.

At the end, the visitor sees a summary with the full request log, delay time, and rating.

## How it works

- Plain HTML, CSS, and JavaScript, with no framework and no build step.
- One state object holds the current scene, simulated clock, request stages, and event log.
- Each step is a scene object with its own role, instructions, and screen.
- Three sample services, each with its own route across departments.

## Run it

Open `index.html` in a browser.

## About

This repository contains the simulator only, not the full platform. Tarf Al-Khayt is a team project by Razan Shalabi, Lina Hamad, and Jana Hijaz, and was a winning solution at the MUNIVERSE Hackathon (2026).

All people, requests, and numbers in the simulator are sample data.
