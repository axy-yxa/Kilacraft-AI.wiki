# Kilacraft-AI Document Index

> **Last Updated**: 2026-04-23  
> **Description**: This document provides a complete index of all Kilacraft-AI documentation, helping users quickly find the documentation they need

---
## 📚 Document Overview
This document index lists all Chinese technical documents of the Kilacraft-AI project to help you quickly find the required information.
---
## 🎯 Quick Navigation
### 👥 Server Owner/Administrator Documents
| Document Name | Description | Target Audience |
|--------------|-------------|----------------|
| [Server Owner's Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide) | Complete installation, configuration, and usage guide | Server Administrators |
| [Changelog](https://github.com/axy-yxa/Kilacraft-AI/wiki/Changelog) | Version history and change descriptions | Everyone |
### 🔌 Developer Documents
| Document Name | Description | Target Audience |
|--------------|-------------|----------------|
| [Skill SPI Integration Document](https://github.com/axy-yxa/Kilacraft-AI/wiki/Skill-SPI-Integration-Guide) | How to develop custom skills for Kilacraft-AI | Plugin Developers |
| [Plugin Command Mode Detailed Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Plugin-Command-Mode-Detailed-Guide) | Complete guide for third-party plugin integration (callback mechanism, async optimization, etc.) | Plugin Developers |
### 📖 Technical Reference Documents
| Document Name | Description | Target Audience |
|--------------|-------------|----------------|
| [Bukkit API Reference Manual](https://github.com/axy-yxa/Kilacraft-AI/wiki/Bukkit-API-Reference) | Detailed descriptions and examples of 44+ built-in APIs | Server Owners, Developers |
| [Bukkit Event Listener Reference](https://github.com/axy-yxa/Kilacraft-AI/wiki/Bukkit-Event-Listener-Reference) | Complete reference and integration guide for Bukkit event listeners | Developers |
| [Personality System Configuration Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Personality-System-Guide) | Management and customization methods for multiple personalities | Server Owners, Advanced Users |
| [Knowledge Base Enhancement Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Knowledge-Base-Guide) | Usage and optimization techniques for RAG knowledge base | Server Owners, Content Creators |
| [Intent Recognition Prompt Configuration Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Intent-Recognition-Prompt-Configuration-Guide) | Configuration and optimization of LLM intent recognition system | Server Owners, Developers |
| [System Architecture Details](https://github.com/axy-yxa/Kilacraft-AI/wiki/System-Architecture-Details) | Complete call chains and design philosophy of three interaction modes | Developers, Technical Personnel |
| [AFK Task System Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/AFK-Task-System-Guide) | Complete usage guide and configuration instructions for AFK task system | Server Owners, Developers |
| [Known Bugs](https://github.com/axy-yxa/Kilacraft-AI/wiki/Known-Bugs) | List of known issues, impact scope, and temporary solutions | Everyone |
---
## 📋 Detailed Document Descriptions
### 1. Server Owner's Guide
**File**: `Kilacraft-AI-Server-Owner's-Guide.md`  
**Size**: ~45 KB  
**Content**:
- ✅ Why Choose Kilacraft-AI (Advantage Comparison)
- ✅ Core Feature Showcase (Intelligent Chat, Knowledge Base, Intent Recognition, etc.)
- ✅ Quick Start (5-Minute Getting Started Tutorial)
- ✅ Performance and Resource Usage Analysis
- ✅ Complete Command List
- ✅ Dependence Requirements
- ✅ Advanced Configuration Details
- ✅ Troubleshooting Guide
  **Recommended Chapters**:
- Chapters 1-3: Understand core features and quick start
- Chapter 7: Plugin Command Mode Integration (Must-read for third-party plugin developers)
- Chapter 9: Troubleshooting
---
### 2. Changelog
**File**: `Kilacraft-AI-Changelog.md`  
**Size**: ~10 KB  
**Content**:
- ✅ Change records for all versions from v1.0.0 to v1.4.0
- ✅ New features, optimizations, and compatibility notes for each version
- ✅ Packaging changes and breaking update warnings
  **Recommended Usage Scenarios**:
- Check compatibility notes before upgrading
- Learn about the latest features and improvements
- Troubleshoot version-related issues
---
### 3. Skill SPI Integration Document
**File**: `Kilacraft-AI-Skill-SPI-Integration-Document.md`  
**Size**: ~33 KB  
**Content**:
- ✅ SPI Architecture Overview and Data Flow
- ✅ Quick Start (5-Minute Integration Tutorial)
- ✅ Detailed Explanation of Core Interfaces (SkillProvider, Skill, SkillContext, SkillResult)
- ✅ Skill Development Specifications
- ✅ Multi-step Task Data Transfer Mechanism
- ✅ Error Isolation and Exception Handling
- ✅ Permission and Availability Control
- ✅ Naming Conventions and Conflict Resolution
- ✅ Complete Example Code
  **Recommended Chapters**:
- Chapter 3: Quick Start (Must-read for beginners)
- Chapters 4-5: Core Interfaces and Development Specifications
- Chapter 7: Error Isolation Mechanism
- Chapter 11: Complete Examples
---
### 4. Bukkit API Reference Manual
**File**: `Kilacraft-AI-Bukkit-API-Reference-Manual.md`  
**Size**: ~23 KB  
**Content**:
- ✅ Complete list of 44+ built-in APIs
- ✅ Configuration examples and usage scenarios for each API
- ✅ Parameter type and return type descriptions
- ✅ Detailed permission management
- ✅ Performance optimization suggestions
- ✅ Troubleshooting guide
  **API Categories**:
- 👤 Player-related APIs (16): Health, Hunger, Inventory, Location, etc.
- 🌍 World-related APIs (6): Time, Weather, Difficulty, Seed, etc.
- 🖥️ Server-related APIs (8): Online Players, TPS, Version, etc.
- 🐾 Entity-related APIs (3): Nearby entity count statistics
  **Recommended Usage Scenarios**:
- Need to know which game data the AI can query
- Configure custom Bukkit API calls
- Set fine-grained permission control
---
### 5. Personality System Configuration Guide
**File**: `Kilacraft-AI-Personality-System-Configuration-Guide.md`  
**Size**: ~18 KB  
**Content**:
- ✅ Personality system architecture and configuration file structure
- ✅ Best practices for writing system prompts
- ✅ Detailed language style configuration (tone, formality, emojis, etc.)
- ✅ 4 complete personality configuration examples:
    - Default Assistant (Friendly and Professional)
    - Newbie Mentor (Patient and Gentle)
    - Technical Expert (Rigorous and Detailed)
    - Humorous Chat Partner (Funny and Witty)
- ✅ Personality switching methods (commands, permissions, automatic assignment)
- ✅ Advanced usage (dynamic switching, personality combination, seasonal personalities)
- ✅ Frequently Asked Questions
  **Recommended Chapters**:
- Chapter 2: Writing System Prompts (Core Content)
- Chapter 3: Complete Configuration Examples (Can be copied and modified directly)
- Chapter 5: Frequently Asked Questions
---
### 6. Knowledge Base Enhancement Guide
**File**: `Kilacraft-AI-Knowledge-Base-Enhancement-Guide.md`  
**Size**: ~16 KB  
**Content**:
- ✅ RAG technology principles and workflow
- ✅ Document writing specifications (Markdown best practices)
- ✅ Detailed explanation of intelligent segmentation algorithm and three-level scoring mechanism
- ✅ Configuration option descriptions (max_chunks, similarity_threshold, etc.)
- ✅ Advanced usage:
    - Multilingual knowledge base
    - Permission-controlled knowledge base
    - Time-sensitive knowledge
    - Versioned knowledge base
- ✅ Performance optimization suggestions
- ✅ Troubleshooting guide
  **Recommended Chapters**:
- Chapter 2: Document Writing Specifications (Key to improving retrieval accuracy)
- Chapter 3: Detailed Explanation of Retrieval Mechanism (Understand working principles)
- Chapter 5: Performance Optimization
---
### 7. System Architecture Details

**File**: `Kilacraft-AI-System-Architecture-Details.md`  
**Size**: ~15 KB  
**Content**:

- ✅ Overview of three interaction modes (ChatListener / KilacraftCommand / Plugin Command)
- ✅ Complete call chain for Mode 1 & 2 (Agent Enabled)
  - Entry Layer → Intent Recognition Layer → Skill Execution Layer → Secondary Analysis Layer → Response Layer
  - Intelligent intent recognition, multi-step orchestration, knowledge enhancement, failure fallback
- ✅ Complete call chain for Mode 3 (Agent Disabled)
  - Why plugin command mode doesn't enable Agent capabilities
  - Entry Layer → Personality Configuration → Normal AI Dialogue → Callback Layer
  - Pure text output, personality, isolated history, callback mechanism
- ✅ Core differences comparison table (detailed comparison across 12 dimensions)
- ✅ Design philosophy summary (responsibility separation, performance optimization, reliability, flexibility)
- ✅ How to choose which mode to use (decision guide)

**Recommended Chapters**:
- Chapter 2: Mode 1 & 2 Call Chains (Understand Agent workflow)
- Chapter 3: Mode 3 Call Chain (Understand plugin integration principles)
- Chapter 4: Core Differences Comparison Table (Quickly understand the differences between two modes)

**Applicable Scenarios**:
- Need in-depth understanding of internal system mechanisms
- Developing third-party plugin integration features
- Troubleshooting complex interaction issues
- Optimizing performance and response speed
---
### 8. Intent Recognition Prompt Configuration Guide
**File**: `Kilacraft-AI-Intent-Recognition-Prompt-Configuration-Guide.md`  
**Size**: ~23 KB  
**Content**:
- ✅ Intent recognition system architecture and configuration file structure
- ✅ Response format specification (single intent, invalid intent, multi-step task)
- ✅ Decision rules details (when to use single/multi-step/return invalid)
- ✅ Critical constraint rules (placeholder usage, reference resolution, vague instruction handling)
- ✅ Example library (single intent examples, multi-step examples, invalid intent examples)
- ✅ Special scenario handling (continuous conversation, conflicting intents, missing parameters)
- ✅ Output quality requirements and JSON format specification
- ✅ Difference from personality system explanation
- ✅ Optimization strategies and common problem troubleshooting
  **Recommended Chapters**:
- Chapter 2: Response Format Specification (Understand three response types)
- Chapter 4: Critical Constraint Rules (Avoid common errors)
- Chapter 6: Difference from Personality System (Important concept distinction)
- Chapter 8: Optimization Strategies (Improve recognition accuracy)
---
### 9. Plugin Command Mode Detailed Guide

**File**: `Kilacraft-AI-Plugin-Command-Mode-Detailed-Guide.md`  
**Size**: ~25 KB  
**Content**:

- ✅ Three interaction modes comparison analysis
- ✅ Why plugin command mode doesn't enable Agent capabilities
- ✅ Command format and parameter details
- ✅ Callback mechanism deep dive
- ✅ **Callback method optimization best practices** (key techniques to avoid blocking main thread)
- ✅ Complete Java code integration examples
- ✅ MythicMobs configuration-driven plugin integration examples
- ✅ Personality system configuration details
- ✅ History isolation mechanism
- ✅ FAQ and debugging tips

**Recommended Chapters**:
- Chapter 3: Callback Mechanism Details (Understand working principles)
- Chapter 4: Callback Method Optimization Best Practices (Must-read! Avoid server lag)
- Chapter 5: Complete Integration Examples (Can be referenced directly)
- Chapter 8: FAQ (Quick problem solving)

**Applicable Scenarios**:
- Developing third-party plugin integration features
- Implementing NPC intelligent dialogue
- Need to process AI responses asynchronously
- Troubleshooting callback execution issues
---

### 10. Bukkit Event Listener Reference

**File**: `Kilacraft-AI-Bukkit-Event-Listener-Reference.md`  
**Size**: ~12 KB  
**Content**:

- ✅ Bukkit event listener architecture and registration mechanism
- ✅ AIResponseReadyEvent detailed explanation
- ✅ Event parameter descriptions and usage examples
- ✅ Asynchronous processing best practices
- ✅ Event integration solutions with other plugins
- ✅ Common issues and debugging tips

**Recommended Chapters**:
- Chapter 2: Event Listener Registration (Must-read for developers)
- Chapter 3: AIResponseReadyEvent Details (Core event)
- Chapter 5: Asynchronous Processing Best Practices (Avoid blocking main thread)

**Applicable Scenarios**:
- Need to listen for AI response completion events
- Implement custom AI response handling logic
- Event-driven integration with other plugins

---

### 11. AFK Task System Guide

**File**: `Kilacraft-AI-AFK-Task-System-Guide.md`  
**Size**: ~20 KB  
**Content**:

- ✅ AFK task system architecture design
- ✅ Detailed task types (mining, fishing, mob grinding, etc. - 11 built-in tasks)
- ✅ Task configuration methods and parameter descriptions
- ✅ Callback mechanism and task status management
- ✅ Permission control and availability checks
- ✅ Complete usage examples and best practices
- ✅ Troubleshooting and performance optimization

**Task Types**:
- ⛏️ Mining Task: Automatically mine specified blocks
- 🎣 Fishing Task: Automatically fish and collect items
- ⚔️ Mob Grinding Task: Automatically attack nearby monsters
- 🌾 Farming Task: Automatically plant and harvest
- Plus 7 other task types

**Recommended Chapters**:
- Chapter 2: Task Type Details (Learn all available tasks)
- Chapter 3: Configuration Methods (Quick start)
- Chapter 6: Best Practices (Improve task efficiency)

**Applicable Scenarios**:
- Provide AFK挂机 functionality for players
- Automated resource collection
- Server economy system assistance

---

### 12. Known Bugs

**File**: `Kilacraft-AI-Known-Bugs.md`  
**Size**: ~5 KB  
**Content**:

- ✅ Current list of known issues
- ✅ Impact scope and severity for each bug
- ✅ Temporary solutions and workarounds
- ✅ Fix plans and estimated timelines
- ✅ How to report newly discovered bugs

**Bug Categories**:
- 🔴 Critical: Affects core functionality, needs immediate fix
- 🟡 Medium: Affects partial functionality, planned for fix
- 🟢 Minor: Does not affect usage, low priority

**Recommended Reading Scenarios**:
- Check this document first when encountering abnormal behavior
- Understand known limitations of the current version
- Confirm whether to submit a new Issue

---
## 🔍 Find Documents by Topic
### Installation and Configuration
- [Server Owner's Guide - Quick Start](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide#%EF%B8%8F-quick-start-5-minutes-to-get-started)
- [Server Owner's Guide - Advanced Configuration Details](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide#-advanced-configuration-details)
### Feature Usage
- [Server Owner's Guide - Core Feature Showcase](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide#-core-feature-showcase)
- [Bukkit API Reference Manual](https://github.com/axy-yxa/Kilacraft-AI/wiki/Bukkit-API-Reference)
- [Personality System Configuration Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Personality-System-Guide)
- [Intent Recognition Prompt Configuration Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Intent-Recognition-Prompt-Configuration-Guide)
### Knowledge Base Management
- [Knowledge Base Enhancement Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Knowledge-Base-Guide)
- [Server Owner's Guide - Knowledge Base Enhancement](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide#2%EF%B8%8F%E2%83%A3-knowledge-base-enhancement-rag-retrieval)
### Developer Integration
- [Skill SPI Integration Document](https://github.com/axy-yxa/Kilacraft-AI/wiki/Skill-SPI-Integration-Guide)
- [Plugin Command Mode Detailed Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Plugin-Command-Mode-Detailed-Guide) (Complete guide for third-party plugin integration)
- [System Architecture Details](https://github.com/axy-yxa/Kilacraft-AI/wiki/System-Architecture-Details) (Deep understanding of three interaction modes)
### AFK Task System
- [AFK Task System Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/AFK-Task-System-Guide)
### Performance Optimization
- [Server Owner's Guide - Performance and Resource Usage](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide#-performance-and-resource-usage)
- [Knowledge Base Enhancement Guide - Performance Optimization](https://github.com/axy-yxa/Kilacraft-AI/wiki/Knowledge-Base-Guide#-performance-optimization)
- [Bukkit API Reference Manual - Performance Optimization Suggestions](https://github.com/axy-yxa/Kilacraft-AI/wiki/Bukkit-API-Reference#-performance-and-resource-usage)
### Troubleshooting
- [Known Bugs](https://github.com/axy-yxa/Kilacraft-AI/wiki/Known-Bugs) (Check first)
- [Server Owner's Guide - Troubleshooting](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide#-troubleshooting)
- [Bukkit API Reference Manual - Troubleshooting](https://github.com/axy-yxa/Kilacraft-AI/wiki/Bukkit-API-Reference#-troubleshooting)
- [Knowledge Base Enhancement Guide - Troubleshooting](https://github.com/axy-yxa/Kilacraft-AI/wiki/Knowledge-Base-Guide#-troubleshooting)
---
## 📊 Document Statistics
| Category | Number of Documents | Total Size |
|----------|--------------------|------------|
| Server Owner Documents | 2 | ~55 KB |
| Developer Documents | 2 | ~58 KB |
| Technical Reference | 8 | ~140 KB |
| **Total** | **12** | **~253 KB** |
---
## 💡 Usage Suggestions
### New Users
1. First read Chapters 1-3 of the [Server Owner's Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide)
2. Complete installation and configuration according to the "Quick Start"
3. Refer to other chapters as needed
### Advanced Users
1. Deeply read the advanced configuration chapter of the [Server Owner's Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Server-Owner-Guide)
2. Learn the [Personality System Configuration Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Personality-System-Guide) to customize AI behavior
3. Use the [Knowledge Base Enhancement Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Knowledge-Base-Guide) to optimize retrieval results
### Plugin Developers
1. Must read the [Skill SPI Integration Document](https://github.com/axy-yxa/Kilacraft-AI/wiki/Skill-SPI-Integration-Guide)
2. Must read the [Plugin Command Mode Detailed Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/Plugin-Command-Mode-Detailed-Guide) (Third-party plugin integration guide)
3. Read [System Architecture Details](https://github.com/axy-yxa/Kilacraft-AI/wiki/System-Architecture-Details) to understand three interaction modes
4. Check the [Bukkit API Reference Manual](https://github.com/axy-yxa/Kilacraft-AI/wiki/Bukkit-API-Reference) to learn about available APIs
5. Check the [Bukkit Event Listener Reference](https://github.com/axy-yxa/Kilacraft-AI/wiki/Bukkit-Event-Listener-Reference) to learn about event integration
6. If developing AFK tasks, read the [AFK Task System Guide](https://github.com/axy-yxa/Kilacraft-AI/wiki/AFK-Task-System-Guide)
---
## 📝 Document Maintenance
- **Last Updated**: 2026-04-12
- **Maintainer**: Zm_Mmm
- **Feedback Channels**: [GitHub Issues](https://github.com/axy-yxa/Kilacraft-AI/issues) | [Gitee Issues](https://gitee.com/zm_mmm/kilacraft-ai/issues)
  If you find document errors or need to add content, please submit an Issue or Pull Request!
---
> **Note**: This document will be continuously maintained with project updates. It is recommended to check for the latest version regularly.