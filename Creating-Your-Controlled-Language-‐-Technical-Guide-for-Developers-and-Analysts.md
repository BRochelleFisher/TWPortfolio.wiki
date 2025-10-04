# Introduction to Controlled Languages# 

A Controlled Language (CL) is a set of rules for grammar, sentence length, and vocabulary. The rules define words and grammar as allowed or not allowed. This enforces consistency on all your documentation and conforms to, or builds, an industry standard for your products.

## Intended Audience
This document is for a developer or technical writer with coding experience. Python installation is a requirement. If you are a linguist or responsible for the content of your organization, but do not have Python, you can share this document with a developer or IT. They can run the scripts, and you can continue with the CL itself when they are done.

## Scope of Project
This is a personal project of Rochelle Fisher, August 2025. The goal is to make a sample of technical writing and a sample of a proprietary CL for cybersecurity.

If you use part, parts, or all of this project for personal use, for profit, or for an organization (non-profit or for-profit), please include a reference to this project or its documentation.

**Reference Example:** `Rochelle Fisher, Sample Cyber Security CL, version 1.0, August 2025`

# Workflow
These are the procedures in this project:

1. **Collect samples.** You will create a CL from your documentation. This project creates a CL for cybersecurity from online, GPL, or unlicensed content.

2. Aggregate the samples to one text file.

3. Get a CSV file of each word and its frequency of use:  run a Python script on the text file.

4. Optional:  Run Python scripts to get default definitions and word context.

5. From the Python output, create the Dictionary file.

This is the last step for a developer who will not work on the Dictionary. Up to this point, you do the steps one time. If you repeat a step, all work done so far on the Dictionary by technical writers or linguistic analysts will be lost.

6. For each word, analyze usage for the one definition, one part of speech, allowed or not allowed, audience, and examples.

7. Create grammar and content rules. This project will start with ASD-STE 100 rules and then customize them.

Out of scope: Test the content for CL conformance. Select an AI tool (we like writer.com) or create a Python script.
