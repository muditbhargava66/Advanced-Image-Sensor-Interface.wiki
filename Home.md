# Advanced Image Sensor Interface

A Python simulation framework for multi-protocol camera interfaces (MIPI CSI-2,
CoaXPress, GigE Vision, USB3 Vision), with image processing, multi-sensor
synchronization, and camera calibration.

**Version 4.0.0** adds real AES-GCM authenticated encryption (optional
`[security]` extra), an explicit `FrameCodec`/`FramePipeline` capture-to-processing
path with unpacked 8/10/12/14/16/20-bit frame storage, fail-closed integrity
verification, measured protocol lifecycle metrics, and stricter processing
format validation.

This is a simulation framework for algorithm development and testing, not a
hardware driver. Protocol drivers, RoCE, and CRC/FEC envelopes are simulations.

## Start Here

- [Protocol Guides Index](protocols_index)
- [Protocol Comparison Guide](protocol_comparison_guide) — choose a protocol
- [System Architecture](system_architecture) — v4.0.0 layered design

## Protocol Guides

- [MIPI CSI-2 Protocol](protocol_mipi_csi2)
- [CoaXPress Protocol](protocol_coaxpress)
- [GigE Vision Protocol](protocol_gige_vision)
- [USB3 Vision Protocol](protocol_usb3_vision)
- [Protocol Technical Reference](protocols)

## Reference

- [API Documentation](api_documentation)
- [API Reference](api_reference)
- [Calibration](calibration)
- [Performance Analysis](performance_analysis)
- [Testing Guide](testing_guide)
- [Hardware Integration](hardware_integration)
- [Design Specifications](design_specs)

## Source and Issues

- Repository: https://github.com/muditbhargava66/Advanced-Image-Sensor-Interface
- Issue tracker: https://github.com/muditbhargava66/Advanced-Image-Sensor-Interface/issues