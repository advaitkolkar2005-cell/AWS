Suraksha Requirements Specification
1. Project Overview
Suraksha is a proactive safety ecosystem designed by Advait Kolkar to provide immediate emergency response through AI-driven detection and hybrid offline protocols.
2. Functional Requirements
2.1 Core Safety Features
 * SOS Protocol: A 3-second countdown trigger that broadcasts GPS coordinates and initiates emergency sequences.
 * Sentinel Mode: On-device background monitoring for specific vocal triggers and high-impact physical movements.
 * Emergency Suite: Direct integration with public services (Police, Medical, Fire, Women & Child Helplines) with simulated dispatch confirmation.
2.2 Hybrid Offline Capabilities
 * Offline Maps: Cached lightweight tile rendering for navigation without cellular data.
 * Offline AI (TinyML): A local fallback chatbot capable of providing safety instructions and system status when disconnected from APIs.
 * Offline Protocol Toggle: Manual override to force local-only data processing for privacy or bandwidth conservation.
2.3 User Experience
 * Profile Management: Secure storage of user identification and emergency contact details.
 * Safe-Zone Radar: Real-time visual identification of verified safe havens.
 * Sentient UI: A high-end iOS-inspired glassmorphism interface prioritizing legibility in high-stress situations.
3. Non-Functional Requirements
 * Latency: Critical SOS triggers must execute within < 500ms of detection.
 * Availability: Safety features (SOS/Offline Maps) must maintain 99.9% uptime.
 * Security: End-to-end encryption for all shared location and biometric data.
4. System Constraints
 * Hardware: Requires Microphone and GPS permissions.
 * Network: Must gracefully degrade from 5G to Edge/Offline without crashing.
