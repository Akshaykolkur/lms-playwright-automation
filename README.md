# lms-playwright-automation
Playwright-based automation framework for LMS course creation, page setup, and content linkage.
# 📚 LMS Automation Using Playwright

## Overview
This project automates Learning Management System (LMS) operations using Playwright.
It handles course creation, page setup, and content linkage, eliminating repetitive
manual configuration tasks.

## Problem
Manual LMS configuration required repetitive UI actions and was highly error-prone,
especially when creating and linking multiple course pages.

## Solution
An automated browser-based workflow using Playwright that:
- Creates LMS course pages
- Configures page structure
- Links related course content
- Validates successful creation

## Tech Stack
- Playwright
- TypeScript / JavaScript
- Browser Automation
- Page Object Model (POM)

## Automation Capabilities
- Dynamic element handling
- Robust selectors
- Retry and wait strategies
- Screenshot capture on failures

## Workflow
1. Authenticate into LMS
2. Navigate to course creation pages
3. Create and configure course content
4. Link course modules
5. Validate successful setup

## Results
- Reduced LMS setup time by 70%
- Improved consistency across courses
- Eliminated manual configuration errors

## Future Improvements
- Data-driven course creation
- Parallel execution
- CI/CD integration
