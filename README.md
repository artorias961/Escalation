# Escalation

[Escalation](https://youtu.be/51EdwB1PMXE?si=-GkznRTCZMTEmReu) is a long term personal project I’ve been conceptualizing for some time. It draws inspiration from Watch Dogs, Battlefield 2042, and the research foundations of my thesis. The goal is to explore and integrate multiple communication technologies BLE, Wi-Fi, LoRa, and satellite links within a single overarching system.

Rather than building everything at once, the project will be developed incrementally in clearly defined segments, with each communication layer designed, implemented, and validated independently before being integrated into the broader architecture. This modular approach allows for experimentation, iteration, and learning without forcing premature system-level coupling.

This is intentionally a long horizon project. Development will occur over time as each segment matures, and the repository will evolve accordingly, serving as both a technical archive and a living record of the system’s progression.



## BLE

The BLE segment focuses on redesigning the tracking system from the ground up. Rather than iterating on previous implementations, this phase will re-evaluate the fundamentals of BLE-based ranging and positioning compare to the thesis, with the goal of achieving a reliable 2D tracking model.

This stage will explore techniques such as RSSI modeling, filtering, calibration, and multi-node triangulation to estimate position within a defined space. Emphasis will be placed on repeatability, signal stability, and environmental awareness rather than raw accuracy alone.

As newer hardware and BLE capabilities become available, this segment is designed to naturally evolve beyond 2D. With improved radios, antenna designs, and potentially angle-of-arrival / angle-of-departure support, the system can be extended to 3D spatial tracking, enabling vertical awareness and more realistic spatial representation.


