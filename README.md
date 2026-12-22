P4-Based Firewall with Deep Packet Inspection (DPI) Using Recirculation

This project implements a programmable data plane firewall using P4, developed and tested in the Intel P4Studio Software Development Environment (SDE), which emulates the behavior of a Tofino ASIC.

The implementation demonstrates how Deep Packet Inspection (DPI) can be performed directly within a programmable data plane by inspecting packet payloads character by character. It uses a Recirculate-and-Truncate technique to iteratively process payload data, enabling string matching within the constraints of the P4 pipeline architecture.

Key Features
Deep Packet Inspection (DPI): Inspects packet payload contents to identify specific strings or patterns.
Recirculate-and-Truncate: Implements an iterative inspection mechanism that processes payload characters one at a time by recirculating packets through the pipeline while progressively truncating the inspected data.
String Matching: Compares extracted payload characters against predefined strings or patterns.
Match-Based Packet Filtering: Applies firewall decisions based on the inspection results:
ACCEPT: Allows traffic that matches the configured whitelist criteria.
REJECT: Blocks traffic that matches a prohibited string or fails the required matching criteria.
Example Scenario

Consider a host attempting to access a forbidden URL, such as www.forbidden.com.

The firewall inspects the packet payload character by character using the Recirculate-and-Truncate mechanism. As the payload is processed, the extracted characters are compared against the configured forbidden URL patterns.

If a match is detected, the firewall rejects the traffic, preventing access to the prohibited destination. Conversely, traffic containing an approved, whitelisted URL is allowed to pass through the ASIC pipeline.

Objective

The primary objective of this project is to demonstrate the capabilities of P4-based programmable data planes for application-layer traffic inspection and content-aware packet filtering, showcasing how DPI and string-matching techniques can be implemented within a Tofino-compatible pipeline rather than relying exclusively on conventional software-based firewalls.
