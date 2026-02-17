# Automobile Builder Pattern Example

## Overview

This project demonstrates the implementation of the **Builder design pattern**, a creational design pattern.

The example models a configurable `Automobile` object with mandatory and optional attributes. The purpose of this implementation is to illustrate how the Builder pattern improves object construction when dealing with complex object configurations.

---

## Design Pattern Classification

- **Pattern Name:** Builder  
- **Pattern Type:** Creational Pattern  

---

## Problem Statement

The `Automobile` object contains:

- Mandatory attributes (e.g., `model`, `engine`, `color`)
- Optional attributes (e.g., `wheel`, `interior`, `audioSystem`, `sunroofType`, `gpsEnabled`)

If implemented using traditional constructors, the class would suffer from:

- Constructor telescoping (multiple overloaded constructors)
- Reduced readability
- Lower maintainability
- Potential inconsistent intermediate states

The Builder pattern addresses these issues by separating the object construction process from the final representation.

---

## Solution Approach

The implementation applies the Builder pattern as follows:

- `Automobile` is modeled as an immutable `record`.
- A nested `Builder` class handles incremental object construction.
- Mandatory attributes are provided at builder creation.
- Optional attributes are configured via fluent methods.
- The `build()` method produces the final immutable object.

### Example Usage

```java
Automobile car = Automobile.builder(
        "Corolla Cross 2026",
        new Engine(EngineType.HYBRID, 2.0, FuelType.GASOLINE),
        new Color("Pearl White")
    )
    .withWheel(new Wheel(new Rim(18), WheelType.SPORT))
    .withInterior(new Interior(InteriorMaterial.LEATHER, new Color("Black")))
    .withAudioSystem(new AudioSystem(AudioLevel.PREMIUM))
    .withSunroof(SunroofType.PANORAMIC))
    .withGPS(true)
    .build();