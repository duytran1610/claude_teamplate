---
name: 20-readme-management
description: Workflow for creating and updating SEO-compliant README documentation with Mermaid support
---

# README Management Guide

## Prompt Purpose
This document enables creation and maintenance of complete, detailed README files synchronized with code changes. The process encompasses creating complete and professional README files, automatically updating README when code changes occur, ensuring README always synchronizes with codebase, providing comprehensive documentation for developers, and creating README files that are easy to read and understand with clear structure.

## Standard README Structure
Organize README files following comprehensive structure covering all necessary information for users and developers.

Begin with project title as main heading followed by brief one to two sentence description. Include badges displaying license, Python version, build status, and other relevant metrics using shield.io or similar badge service.

Include table of contents with links to all major sections enabling easy navigation. List sections including introduction, features, installation, usage, project structure, examples, license, and contact.

Structure introduction section with three components. Describe problem by explaining three to five issues the project solves with specific examples using problem indicators. Describe solution explaining how project addresses each problem with specific benefits using solution indicators. List technologies specifying Python version, main framework, UI framework, database if applicable, and models or LLMs if applicable.

Organize features section into core features listing main capabilities with detailed descriptions and sub-features, advanced features highlighting sophisticated capabilities, and coming soon section listing planned features marked as in progress or planned.

Structure installation section with step-by-step instructions. Begin with cloning repository using git clone command. Create virtual environment using venv module. Activate virtual environment with platform-specific commands for Windows versus macOS and Linux. Install dependencies from requirements.txt file with separate GPU requirements if applicable. Download pretrained models if needed using download script or manual download instructions. Initialize database if applicable using migration scripts or database initialization commands. Verify installation by running verification script.

Organize usage section with quick start covering multiple methods. For GUI application using PyQt5, provide command to run main application with optional configuration parameters. For web interface using Gradio or Streamlit, provide command to run web application with custom port option and browser access URL. For CLI, provide command-line usage with input and output parameters and help option.

Include usage examples demonstrating common use cases with complete code showing imports, initialization, processing, and results retrieval.

Document project structure with directory tree showing all folders and files with descriptions explaining purpose of each major directory and file. Describe main modules and resources.

Provide comprehensive examples section demonstrating real-world usage scenarios. Show basic example for simple use case, and intermediate example using multiple components.

Include license section specifying project license with link to full license text.

Add contact section with the following information:
- Tác giả: `ntd237`  
- Email: `ntd237.work@gmail.com`  
- GitHub: `https://github.com/ntd237`

## README Update Process
Maintain README synchronization with codebase through systematic update process.

Update README when adding new features by updating features section with new capabilities and adding example usage demonstrating new feature.

Update README when adding or removing dependencies by updating installation instructions with new steps and updating requirements.txt documentation.

Update README when project structure changes by updating project structure section with new directories or files, explaining new folders or files purposes, and updating module descriptions.

Update README when fixing bugs.

Update README when refactoring code by updating code examples with refactored usage and updating explanations to match new implementation.

Follow update template by marking section being updated with update date and person, documenting reason for update, describing detailed changes, adding updated content, and marking end of update.

Complete README update checklist ensuring last updated date. Verify features are complete with all features listed, descriptions accurate and current. Confirm installation instructions are accurate with complete and correct steps, correct dependency versions, and testing on clean environment. Verify examples work with all code examples executable, correct paths, and correct imports. Confirm project structure is accurate with tree structure reflecting current state, correct folder and file descriptions, and new modules explained. Ensure links working with internal links functional, external links accessible, and images loading correctly. Verify formatting consistent with correct Markdown syntax, properly formatted code blocks, and aligned sections.

## New README Checklist
When creating README for new project, ensure inclusion of all essential and recommended sections.

Essential sections that are mandatory include title with concise description, badges showing license, version, and build status, table of contents, introduction explaining problem, solution, and technologies, features section, step-by-step installation instructions, usage section with quick start and examples, project structure, license specification, and contact information.

Perform quality checks ensuring no broken links, no typos or grammar errors, all code examples tested and working, correct paths, images loading properly, consistent formatting throughout, Vietnamese language for comments and explanations, and professional tone maintained.

## Best Practices
Follow established guidelines for creating effective README documentation.

Do maintain clarity and conciseness by using simple explanations that are easy to understand. Do ensure structure with logical organization and easy navigation. Do keep content up-to-date by always synchronizing with code. Do provide examples with working demonstrations of functionality. Do make content searchable for good SEO and search functionality. Do ensure accessibility making content readable for all skill levels.

Do not allow outdated content that does not match current code. Do not make README too long overwhelming readers with excessive detail. Do not make README too short missing important information. Do not omit examples providing only theory without practice. Do not include broken links that do not work. Do not use poor formatting making content hard to read and messy. Do not overuse jargon making content overly technical and difficult to understand.
