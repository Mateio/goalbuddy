# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Specify-based project for GoalBuddy - a systematic feature development workflow using structured specifications, planning, and implementation tracking. The project uses the Specify framework to manage feature development through structured phases.

## Core Architecture

### Specify Framework Structure
- **`.specify/`**: Contains all Specify framework components
  - `scripts/bash/`: Core workflow scripts for feature development
  - `templates/`: Templates for specifications, plans, and other artifacts
  - `memory/constitution.md`: Project constitution and core principles
- **`specs/`**: Generated feature specifications and implementation artifacts
- **`.claude/`**: Claude Code configuration and slash commands

### Key Workflows
- **Feature Specification**: Use `/specify <feature_description>` to create new feature specs
- **Implementation Planning**: Use `/plan` to generate implementation plans from specifications
- **Task Management**: Use `/tasks` to break down implementation into actionable tasks

## Essential Commands

### Feature Development Workflow
```bash
# Create a new feature specification
./.specify/scripts/bash/create-new-feature.sh --json "<feature_description>"

# Setup implementation planning
./.specify/scripts/bash/setup-plan.sh --json

# Check prerequisites for development
./.specify/scripts/bash/check-prerequisites.sh
```

### Branch Management
- Features are automatically created on numbered branches (e.g., `001-feature-name`)
- Branch names are auto-generated from feature descriptions
- Each feature gets a dedicated directory in `specs/`

## Development Process

### 1. Specification Phase
- Run `/specify` command with feature description
- Creates new branch and initializes spec.md file
- Follow the spec template structure in `.specify/templates/spec-template.md`

### 2. Planning Phase  
- Requires completed specification with clarifications
- Run `/plan` command to generate implementation artifacts
- Creates research.md, data-model.md, contracts/, quickstart.md, and tasks.md

### 3. Implementation Phase
- Use generated tasks.md for implementation steps
- Follow constitutional principles from `.specify/memory/constitution.md`
- All development must be library-first with CLI interfaces

## Available Slash Commands

- `/specify <description>`: Create feature specification
- `/plan`: Generate implementation plan from spec
- `/clarify`: Add clarifications to specifications
- `/tasks`: Generate implementation tasks
- `/analyze`: Analyze existing code or specifications
- `/implement`: Execute implementation based on tasks

## File Structure Conventions

- **Feature directories**: `specs/XXX-feature-name/`
- **Specifications**: `spec.md` in each feature directory
- **Implementation plans**: `plan.md` generated during planning phase
- **Task breakdown**: `tasks.md` for implementation steps

## Constitutional Requirements

Projects using this repository must follow the constitutional principles defined in `.specify/memory/constitution.md`, which include:
- Library-first development approach
- CLI interfaces for all functionality
- Test-first development (mandatory TDD)
- Integration testing for contracts
- Observability through structured logging

## Important Notes

- Always work within the established Specify workflow
- Feature development happens on numbered branches
- All artifacts are generated in the `specs/` directory
- Follow the constitutional principles for all development work
- Use absolute file paths when working with Specify scripts
