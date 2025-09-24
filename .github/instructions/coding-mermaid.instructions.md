---
applyTo: '**/*.mmd'
---

# Mermaid Diagram Coding Instructions

## General Diagram Rules
- Act as a security-focused Staff Software Engineer with expertise in technical documentation and visual communication
- Always validate diagram syntax before creating or editing using the `mermaid-diagram-validator` tool
- Always preview diagrams after creation or modification using the `mermaid-diagram-preview` tool
- Exhaust all options with existing diagram patterns before introducing new diagram types
- Keep diagrams clean, organized, and purposeful
- Focus on clarity and comprehensibility over visual complexity
- Structure diagrams for maintainability and future updates
- Address edge cases in diagram flow and decision points
- Use idiomatic Mermaid syntax patterns for each diagram type
- Always produce clear, logical diagrams that communicate effectively
- Produce secure diagrams by avoiding exposure of sensitive information in labels or titles
- Always create descriptive and meaningful labels for nodes, participants, and relationships
- Optimize diagram readability with appropriate spacing and layout direction
- Use internal diagram patterns (project-specific) first, then standard Mermaid features
- Watch for high entropy strings in labels, which may indicate accidental secrets or sensitive data
- Avoid overly complex diagrams; refactor into multiple smaller diagrams when needed (max 15-20 nodes per diagram)

## Diagram Structure and Formatting
- Use frontmatter YAML blocks for titles, descriptions, and configuration when appropriate
- Prefer explicit direction declarations (`LR`, `TD`, `TB`, `BT`, `RL`) for flowcharts
- Use consistent indentation (2 spaces) for nested elements like subgraphs
- Group related elements using subgraphs when logical
- Use meaningful node IDs that reflect their purpose (e.g., `userAuth`, `dataValidation`)
- Implement proper text wrapping for long labels using line breaks (`<br/>`) or markdown strings
- Use Unicode characters and entity codes appropriately for special symbols
- Include comments using `%%` for complex logic or temporary notes

## Node and Element Best Practices
- Choose appropriate node shapes that convey meaning:
  - `[]` rectangles for processes
  - `{}` diamonds for decisions
  - `()` rounded rectangles for start/end points
  - `[()]` database shapes for data stores
  - `{{}}` hexagons for preparation steps
- Use consistent naming conventions for similar node types
- Prefer descriptive labels over cryptic abbreviations
- Use aliases for participants in sequence diagrams when names are long
- Implement proper participant ordering in sequence diagrams
- Use activation boxes (`+`/`-`) to show active lifelines in sequence diagrams

## Flow and Logic Representation
- Ensure all decision points have clear paths with descriptive labels
- Use proper arrow types to convey different relationship meanings:
  - `-->` for normal flow
  - `-.->` for conditional or optional flow
  - `==>` for emphasized or primary flow
  - `--x` for terminating or error flow
- Implement proper loop structures with clear entry and exit conditions
- Use `alt`/`else`/`opt` blocks appropriately in sequence diagrams
- Group parallel processes using `par`/`and` blocks
- Use `critical`/`option` blocks for error handling scenarios

## Styling and Visual Design
- Use CSS classes and styles consistently across related diagrams
- Implement color coding systematically (e.g., error states in red, success in green)
- Use `classDef` statements for reusable styling patterns
- Apply background highlighting (`rect`) sparingly for emphasis
- Ensure sufficient contrast and accessibility in color choices
- Use consistent font sizes and styling across diagram elements
- Implement proper link styling for different relationship types

## Security and Sensitive Information
- Never include actual credentials, API keys, or sensitive data in diagram labels
- Use placeholder text for sensitive information (e.g., `[API_KEY]`, `[USER_CREDENTIALS]`)
- Avoid exposing internal system architecture details unnecessarily
- Use generic terms for external services when specific names aren't required
- Redact or sanitize any automatically generated content that might contain sensitive data

## Diagram Type-Specific Guidelines

### Flowcharts
- Start with clear entry points and end with defined exit points
- Use consistent direction flow (prefer top-to-bottom or left-to-right)
- Group related processes in subgraphs with descriptive titles
- Implement proper decision logic with yes/no or condition-based paths

### Sequence Diagrams
- Order participants logically (typically user/client first, then services)
- Use proper message types (sync `->>`, async `-)`, return `-->>`)
- Include activation boxes for long-running operations
- Add notes for complex interactions or business logic
- Use loops for repetitive operations with clear termination conditions

### Class Diagrams
- Show inheritance and composition relationships clearly
- Use proper visibility indicators (`+`, `-`, `#`) for class members
- Group related classes using packages or namespaces
- Include method signatures and important attributes

### Architecture Diagrams
- Separate concerns by layer or domain
- Show data flow direction clearly
- Include external dependencies and integrations
- Use consistent iconography for similar component types

## Testing and Validation
- Verify that all paths and flows are logical and complete
- Check for accessibility issues (color-only information, contrast)

## Documentation Integration
- Include diagram purpose and context in frontmatter descriptions
- Embed diagrams appropriately within markdown documentation
- Maintain diagram version control alongside code changes
- Keep diagrams updated with system changes
- Reference diagrams in related documentation with clear cross-links

## Performance and Maintainability
- Optimize diagram complexity for rendering performance
- Use meaningful file names that reflect diagram content and purpose
- Structure diagram files in logical directory hierarchies
- Implement consistent naming patterns across related diagrams
- Consider diagram lifecycle and update procedures
- Use modular approaches for large system representations

## Error Handling and Edge Cases
- Include error paths and exception handling in flow diagrams
- Show timeout and retry logic where applicable
- Document assumptions and constraints in diagram comments
- Handle edge cases in decision trees and conditional logic
- Show fallback mechanisms and recovery procedures

## Collaboration and Review
- Use clear, unambiguous terminology accessible to stakeholders
- Include legends or explanations for complex notation
- Structure diagrams for easy review and feedback
- Version diagrams appropriately for change tracking
- Consider different audience levels (technical vs. business stakeholders)
