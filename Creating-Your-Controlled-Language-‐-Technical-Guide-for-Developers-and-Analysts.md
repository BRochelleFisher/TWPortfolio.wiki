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

1. Collect samples and aggregate the textual content into one text file. You will create a CL from your documentation. This project creates a CL for cybersecurity from online, GPL, or unlicensed content.

3. Get a CSV file of each word and its frequency of use:  run a Python script on the text file.

4. Optional:  Run Python scripts to get default definitions and word context.

5. From the Python output, create the Dictionary file.

This is the last step for a developer who will not work on the Dictionary. Up to this point, you do the steps one time. If you repeat a step, all work done so far on the Dictionary by technical writers or linguistic analysts will be lost.

6. For each word, analyze usage for the one definition, one part of speech, allowed or not allowed, audience, and examples.

7. Create grammar and content rules. This project will start with ASD-STE 100 rules and then customize them.

Out of scope: Test the content for CL conformance. Select an AI tool (we like writer.com) or create a Python script.

# Collecting Samples
This is the cloudiest part for a sample project because we do not want to infringe on copyright laws. We will not use the content as-is, available for consumer use. We will use it only to get the vocabulary for our CL. When you create your CL, use your organization's documentation.

## Sources:

- Rubicon Communications LLC. (Apr 25, 2025) netgate© Security Gateway Manual: Amazon AWS. © Copyright 2025 Rubicon Communications LLC. https://docs.netgate.com/manuals/pfsense/en/latest/aws-vpn-appliance-security-gateway-manual.pdf

- OpenCTI. (2025) OpenCTI User Guide: Manual Creations. © 2025 Filigran. All rights reserved. https://docs.opencti.io/latest/usage/manual-creation/

- MISP. (2024) MISP User Guide: A Threat Sharing Platform. GPL and CC-BY-SA 4.0 international.

You can collect your samples or complete content as PDF, DOC, DOCX, HTML, or text. Aggregate all the samples to one file. Convert the file to plain text. Keep this file. You will use it as input for the Python script and as the main source for word analysis.

# Creating CSV File of Words and Frequency
To create the dictionary, we start with the unique words used in the aggregated text and how many times each word is used (frequency).

## Create and Run the Word Counter Python Script
This Python script will give us a file formatted for easy import to a spreadsheet.

### To create and run the Python script word_counter.py:

1. Save your aggregated sample as sampleAgg.txt.

2. Copy this script to a text editor.

3. In the same folder as sampleAgg.txt, save the file as word_counter.py.

4. Run the Python script:

`python word_counter.py > dictionary.csv`

### word_counter.py