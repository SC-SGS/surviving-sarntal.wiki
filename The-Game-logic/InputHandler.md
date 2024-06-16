## Purpose

This page aims to describe the functionality of the input handler.

## Device and game events

The input handler gathers the device events that are recognised by the input device (e.g. pressed buttons or keys) and maps them onto general game events (e.g. hiker jump/ crouch, pick up/drop item).

The input handler serves as an interface for the event processor, since it provides a method that returns all game events that were triggered by the user.