# Vision — Diagram Editor, Stage 1

> Product concept and requirements. Based on the project's Terms of Reference.

## Contents

- [1. Domain Glossary](#1-domain-glossary)
- [2. Functional Requirements](#2-functional-requirements)
- [3. Non-Functional Requirements](#3-non-functional-requirements)
  - [3.1 Usability Requirements](#31-usability-requirements)
  - [3.2 Operating Environment Requirements](#32-operating-environment-requirements)
  - [3.3 Application Infrastructure Requirements](#33-application-infrastructure-requirements)

---

## 1. Domain Glossary

*Terms used throughout this document and in the project's Terms of Reference.*

| Term | Definition |
|---|---|
| **Diagram** | A graphical representation of a structure or process, made up of components and the connections between them (a UML class diagram, an activity diagram, a flowchart, etc.). |
| **Block (component)** | The basic graphical element of a diagram, representing a domain entity — a class, an action, a state, etc. |
| **Connector (link)** | A graphical element joining two blocks and representing the relationship between them. |
| **Port** | A point on a block's boundary that a connector can attach to. |
| **Inflection point** | An intermediate point on a connector's line that lets its path be reshaped without changing the blocks it connects. |
| **Schema** | A set of rules defining which component types are allowed, how many ports a block may have, and which connectors are compatible with which blocks. |
| **Strict mode** | An editing mode in which an active schema is enforced, and violating it is not allowed. |
| **Free mode** | An editing mode with no schema, where no constraints are checked. |
| **WYSIWYG** | "What You See Is What You Get" — an interface principle where the diagram as shown during editing matches its final appearance. |
| **Component style** | The set of visual properties of a block or connector: border, background, font, line type. |
| **User-defined component** | *(Stage 2)* A set of blocks and/or connectors defined by a user and available to share with other users. |
| **Concurrent editing** | *(Stage 2)* Multiple users working on the same diagram at the same time. |
| **Operational Transformation (OT)** | *(Stage 2)* An algorithmic approach to reconciling concurrent edits made by different users to the same document. |

## 2. Functional Requirements

*Requirements are derived from the project's Terms of Reference, "Stage 1" section.*

1. **FR-1.** The application must implement the WYSIWYG principle when editing diagrams.
2. **FR-2.** The application must support multiple predefined sets of components, including blocks and connectors.
3. **FR-3.** The user must be able to resize diagram components.
4. **FR-4.** The user must be able to configure component styles, including borders, backgrounds, fonts, and line types.
5. **FR-5.** Blocks must provide connection ports to which connectors can be attached.
6. **FR-6.** Connectors must support inflection points that allow the user to reshape their paths without changing the blocks they connect.
7. **FR-7.** The application must support multiple schemas. Each schema must define constraints on:
   - the permitted component types;
   - the permitted number of ports per block;
   - the compatibility of connectors and blocks.
8. **FR-8.** The application must support a strict editing mode in which the active schema is enforced, and the application must prevent actions that violate its constraints.
9. **FR-9.** The application must support a free editing mode in which no schema is required and no constraints are checked.

## 3. Non-Functional Requirements

### 3.1 Usability Requirements

- The editor's interface must follow the WYSIWYG principle: the diagram as shown during editing must match its final appearance.
- In strict mode, the application must clearly and immediately notify the user of an attempt to violate the active schema's constraints (e.g., an invalid connection or exceeding the allowed number of ports).
- Core editing operations — creating a block, creating a connection, resizing, changing style — must be performed through direct manipulation of the diagram (drag-and-drop, resize handles, etc.), without requiring separate dialog boxes.
- Using the application must not require the user to have knowledge beyond the diagram notation itself (UML, etc.); the specifics of the editor should be learnable on their own thanks to an intuitive interface.

### 3.2 Operating Environment Requirements

> The Terms of Reference do not specify a target platform — the items below need to be filled in by the team during design.

- **[TBD]** Target platform: desktop application / web application / cross-platform solution.
- **[TBD]** List of supported operating systems and their minimum versions (e.g., Windows 10+, Ubuntu 20.04+, macOS 12+), or a list of supported browsers if a web architecture is chosen.
- **[TBD]** Minimum hardware requirements (RAM, screen resolution, etc.).

### 3.3 Application Infrastructure Requirements

- In Stage 1, the application must work without dedicated server infrastructure: diagrams, schemas, and component sets are stored locally, in files on the user's disk.
- The storage format for diagrams and schemas must be structured (e.g., a text-based format built on XML/JSON) to allow the Stage 2 extension without breaking backward compatibility.
- Stage 2 (multi-user editing) will require server infrastructure that provides:
  - storage and synchronization of diagram state across clients;
  - application of Operational Transformation to reconcile concurrent edits;
  - storage and distribution of user-defined component sets across users.
- **[TBD]** The specific technology stack (language, framework, database if needed) — to be decided by the development team; not specified in the Terms of Reference.