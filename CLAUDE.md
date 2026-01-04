# CLAUDE.md - CTAREC Processor Development Guide

This document provides guidance for AI assistants (like Claude) working on the CTAREC Processor codebase.

## Project Context

**IMPORTANT**: This is a **fork** of an existing agent document processor that has been completely adapted for CTAREC (Recaudator Agent) documents. Many design decisions reflect migration from the original structure to CTAREC-specific requirements.

### What is CTAREC?

CTAREC refers to "Recaudator Agent" documents - specialized forms used by collection agents. This processor extracts, validates, and manages data from these PDF forms.

## Document Structure

### CTAREC Field Schema (8 Fields)

The CTAREC document has been streamlined to **8 clean fields**:

1. **Field 1**: [Document-specific field - to be documented based on actual structure]
2. **Field 2**: [Document-specific field]
3. **Field 3**: [Document-specific field]
4. **Field 4**: [Document-specific field]
5. **Field 5**: [Document-specific field]
6. **Field 6**: [Document-specific field]
7. **Field 7**: [Document-specific field]
8. **Field 8**: [Document-specific field]

> **Note**: The exact field definitions should be documented based on the actual CTAREC form specifications. Update this section with specific field names, types, and purposes.
### Document Layout

- **Format**: PDF with table structure
- **Table Layout**: Custom CTAREC format (different from original project)
- **Data Organization**: Rows and columns specific to Recaudator Agent requirements

## Key Changes from Original Project

### 1. Data Models (`models.py` or equivalent)

```python
# Original project had different field structure
# CTAREC adaptation: 8 clean fields with specific validation rules

class CTARECRecord:
    # All 8 fields defined here
    # Validation rules specific to CTAREC requirements
    # Type definitions matching document specifications
```

**Changes Made**:
- Removed legacy fields from original project
- Added CTAREC-specific field definitions
- Updated type annotations for new structure
- Simplified data model for improved performance

### 2. PDF Extraction Logic

**Original**: Generic table extraction for previous document type
**CTAREC Adaptation**: Specialized extraction for CTAREC table structure

Key considerations:
- Table headers may differ from original format
- Cell positioning and alignment specific to CTAREC layout
- Pattern recognition updated for new document format
- Error handling for CTAREC-specific edge cases

### 3. Validation System

**Updated validation rules for all 8 fields**:
- Field-specific validation logic
- Data type checks (strings, numbers, dates, etc.)
- Format validation (patterns, ranges, constraints)
- Cross-field validation rules
- Error messages tailored to CTAREC context

### 4. User Interface

**Changes from original**:
- ✅ **Removed 2 tabs** - streamlined workflow for CTAREC processing
- ✅ **Updated column definitions** - match 8-field structure
- ✅ **Rebranded to "CTAREC Processor"**
- ✅ **Simplified data entry forms**
- ✅ **Removed unused features** from original project

**Current GUI structure**:
- [Remaining tab 1]: [Purpose]
- [Remaining tab 2]: [Purpose]
- Main data grid with 8 columns matching field structure

## Development Guidelines

### When Working on This Codebase

1. **Always remember this is CTAREC-specific**: Don't add features from the original project unless specifically requested
2. **Maintain the 8-field structure**: Any changes should respect this core design
3. **PDF extraction is CTAREC-specific**: Pattern matching and table parsing are tuned for this document type
4. **Validation is strict**: CTAREC documents require specific validation rules - don't relax them without reason
5. **Keep it simple**: The 2-tab removal was intentional - maintain the streamlined interface

### Code Organization

```
agent-ctarec-processor/
├── models.py              # 8-field CTAREC data models
├── pdf_extractor.py       # CTAREC-specific PDF extraction
├── validators.py          # Validation rules for 8 fields
├── gui/
│   ├── main_window.py     # Simplified 2-tab interface
│   ├── data_grid.py       # 8-column data display
│   └── forms.py           # CTAREC data entry forms
├── utils/
│   └── helpers.py         # CTAREC-specific utilities
└── main.py                # Application entry point
```

> **Note**: Actual structure may vary - update based on real codebase organization
### Common Tasks

#### Adding a New Field

**IMPORTANT**: The 8-field structure is intentional. Adding fields requires:
1. Update data models
2. Update PDF extraction patterns
3. Add validation rules
4. Update GUI column definitions
5. Update database schema (if applicable)
6. Update export formats

**Consider**: Is this field truly necessary, or can it be handled within existing fields?

#### Modifying PDF Extraction

When updating extraction logic:
- Test with real CTAREC PDF samples
- Verify all 8 fields are extracted correctly
- Check edge cases (missing data, malformed tables, etc.)
- Ensure backward compatibility with existing CTAREC documents
- Update extraction patterns carefully - they're tuned for CTAREC layout

#### Updating Validation Rules

Validation changes require:
- Clear understanding of CTAREC business rules
- Testing with valid and invalid data samples
- User-friendly error messages in Spanish (if applicable)
- Documentation of new validation logic

### Testing Considerations

- **PDF Samples**: Always test with real CTAREC documents
- **Field Coverage**: Ensure all 8 fields are tested
- **Validation**: Test both valid and invalid data for each field
- **GUI**: Verify 2-tab interface works correctly
- **Export**: Test all export formats with CTAREC data

## Migration History

### Completed Migrations

✅ **Data models** completely updated for 8 clean fields
✅ **PDF extraction logic** adapted to new table structure
✅ **Validation system** updated for new fields
✅ **GUI structure** - removed 2 tabs, updated column definitions
✅ **App branding** changed to "CTAREC Processor"

### Key Commits

- `1d4bf65` - feat: adapt project to CTAREC document structure
- `d111915` - docs: add migration progress tracking document

## Troubleshooting

### Common Issues

1. **PDF extraction fails**: Verify CTAREC table structure hasn't changed in source documents
2. **Validation errors**: Check if CTAREC business rules have been updated
3. **GUI display issues**: Ensure 8-column layout is properly configured
4. **Missing data**: Verify extraction patterns match current CTAREC PDF format

### When Adding Features

**Ask yourself**:
- Is this CTAREC-specific or a leftover from the original project?
- Does this fit the streamlined 8-field model?
- Will this complicate the intentionally simplified 2-tab interface?
- Is this addressing actual CTAREC requirements?

## Resources

- **CTAREC Document Samples**: [Location of sample PDFs]
- **Field Specifications**: [Link to CTAREC field definitions]
- **Validation Rules**: [Link to business rules document]
- **Original Project**: [Link to original repository - if available]

## Contact & Support

For questions about CTAREC-specific requirements or business logic, consult:
- [Contact person/team for CTAREC specifications]
- [Documentation repository]

---

**Remember**: This is a specialized fork. Features from the original project may not apply. Always prioritize CTAREC-specific requirements and maintain the simplified, 8-field structure.