# NeuroSAN Resource Allocation Agent Network
## Participant Details
Name: Chakravarthy Koppolu Hanumath Sri
Employee ID:2461935
mail id: KoppoluHanumathSri.Chakravarthy@cognizant.com

#2 Name: Chintala Jashwanth
Mail ID: chintala.jashwanth@cognizant.com

#3 Name: Boya Lavanya
Mail ID:b.lavanya3@cognizant.com

## Overview

This project is an AI-powered Resource Allocation System built using Neuro-SAN Studio.

The solution automates the process of identifying, evaluating, ranking, and recommending suitable resources for project requirements using a collaborative network of AI agents.

Instead of manually searching for candidates across multiple skill sets and availability constraints, the system intelligently analyzes requirements and recommends the best-fit employees.

---

## Problem Statement

Resource allocation is a time-consuming process in project staffing.

Resource managers must manually:

- Understand project requirements
- Search for suitable employees
- Match skills
- Verify experience
- Check availability
- Rank candidates

This process becomes difficult for large organizations.

---

## Solution

The system uses a specialized Multi-Agent Network built on Neuro-SAN.

Each agent focuses on a single responsibility and collaborates with downstream agents to produce intelligent recommendations.

---

## Agent Architecture

ResourceAllocationCoordinator
|
├── RequirementAnalyzer
|
├── ResourceDiscovery
|
├── SkillMatcher
|
├── ExperienceAssessor
|
├── AvailabilityAssessor
|
├── CandidateRanker
|
└── ResourceRecommendation

---

## Implemented Agents

### Requirement Analyzer
Extracts project requirements and required skills.

### Resource Discovery
Searches potential employees from the employee dataset.

### Skill Matcher
Evaluates skill alignment between requirements and available resources.

### Experience Assessor
Assesses employee experience level.

### Availability Assessor
Checks resource availability.

### Candidate Ranker
Generates ranking scores based on multiple criteria.

### Resource Recommendation
Produces final recommendations.

---

## Custom Tools

The following Neuro-SAN coded tools were developed:

- skill_matcher_tool.py
- resource_search_tool.py
- experience_assessor_tool.py
- availability_assessor_tool.py
- candidate_ranker_tool.py
- resource_recommendation_tool.py

---

## Dataset

Employee dataset contains SAP domain skills including:

- SAP S/4HANA
- SAP ABAP
- SAP Fiori
- SAP MM
- SAP SD
- SAP BW
- SAP SuccessFactors
- SAP BTP

---

## Technology Stack

- Neuro-SAN Studio
- Python
- Mistral LLM
- HOCON Configuration
- JSON Dataset

---

## Installation

```bash
git clone <repository-url>
cd resource-allocation-agent
pip install -r requirements.txt
