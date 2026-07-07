# RFC-0000 - OCI Knowledge Architecture

Status: Frozen
Date: 2026-07-07
Scope: Root RFC

## Purpose

Define the root knowledge architecture inherited by Genesis, GAIS, ACP, ATP, OEI, and future OCI domains.

This RFC freezes the architecture. Future repositories should not redesign the method. They should declare their Knowledge Origin and inherit this root model.

## Defines

1. OCI Manifesto: why OCI exists.
2. Knowledge Origins: how knowledge emerges through Creation or Extraction.
3. OEI Constitution: principles every implementation must follow.
4. Knowledge Lifecycle: Reality -> Evidence -> Knowledge -> RFC -> Standard -> Implementation -> Feedback.
5. Knowledge Asset System: DNA, KAR, KCL, Industry DNA, Evidence Registry, and Knowledge Graph relationships.

## Knowledge Architecture

Reality
  -> Knowledge Origin
    -> Genesis Workflow for Creation
    -> Knowledge Mining Workflow for Extraction
  -> Knowledge Graph
  -> RFC
  -> Open Standards
  -> Reference Implementation
  -> Evidence
  -> Knowledge Evolution

## Knowledge Commit

A commit is not only a source-control event. It is a Knowledge Commit when it records:

- New Evidence
- New or updated Knowledge Asset
- Related RFC
- DNA update
- Confidence change, for example KCL4 -> KCL5

## Unified Numbering

OCI-aligned repositories SHOULD use globally readable IDs:

- KA-000001 for Knowledge Assets
- RFC-000001 for RFCs
- DNA-000001 for DNA entries
- EV-000001 for Evidence
- STD-000001 for Standards

Repository-local prefixes may be retained during transition, but every new root asset should map to the unified system.
