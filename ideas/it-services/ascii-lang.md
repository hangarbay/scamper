# ASCII-lang

**A human-readable specification language that lets developers describe software intent once and generate implementations for different programming languages** | *SCAMPER: Adapt structured requirements and pseudocode into a shared, LLM-translated source format, separating what software should do from the target language used to implement it.*

## Customer and problem

Developers who use LLMs to write or port code often describe the same behavior in natural-language prompts, then repeat or revise those prompts for different languages, frameworks, or agents. Unstructured requests can leave edge cases and constraints implicit, while writing a full formal specification can take more effort than the task. The initial customer hypothesis is an individual developer or small team that frequently prototypes across stacks, ports utilities, or asks agents to implement well-bounded features. Whether current prompt templates and tests already solve this well enough remains unknown.

## The offer

ASCII-lang is a lightweight, text-based format for expressing implementation intent independently of a target language. A hybrid document combines structured fields for inputs, outputs, errors, constraints, and examples with a readable pseudocode behavior section. An LLM translates the specification into a selected language and framework, explains any unresolved ambiguity, and can generate tests from the same examples and rules. The specification remains the source of intent; generated code is a proposal to review, not a guarantee of correctness or equivalence across languages.

A sketch:

```text
feature GroupOrders
 target: TypeScript

input:
  orders: List<Order>

output:
  Map<CustomerId, List<Order>>

rules:
  preserve order within each customer group
  do not mutate input
  omit customers with no orders

behavior:
  groups := empty map
  for each order in orders:
    append order to groups[order.customer_id]
  return groups

examples:
  [] => {}
  [A:1, B:2, A:3] => {A: [1, 3], B: [2]}
```

The format should stay small and readable, avoid pretending to be executable or fully formal, and allow prose where the author needs to clarify intent. Translation should surface mismatches such as incompatible target-language types or underspecified behavior rather than silently inventing requirements. A useful workflow would let a developer keep the spec beside a project, generate or update code and tests through an existing coding agent, and review the diff as ordinary code.

## First execution

Talk with 8-12 developers who have recently asked an LLM to implement or port code across languages. Collect a few sanitized examples of prompts that needed follow-up clarification, then draft a minimal syntax for behavior, types, constraints, errors, and examples. Manually translate a small set of representative specs into two substantially different languages with multiple LLMs; compare results against implementations written directly from the original requests. Measure how often the spec exposes ambiguity before generation, preserves edge cases and constraints, and reduces clarification or correction rounds. Test whether developers can author and edit the format without learning a large grammar. Only build a parser, editor integration, or CLI if the manual test shows that the notation itself improves outcomes.

## Path to monetization

Begin with an open specification format and examples that work in existing LLM coding tools. If repeated use is demonstrated, test paid developer tooling such as IDE and agent integrations, versioned spec-to-code workflows, team review and policy features, or managed evaluation across models and target languages. Keep specifications usable with different model providers and make any hosted processing explicit; do not require a proprietary service to read or edit the format.

## Riskiest assumption to test

Does a concise hybrid spec help developers get more faithful, portable implementations from LLMs with fewer clarification and correction rounds than a well-written natural-language prompt, without costing more effort to author and maintain?

## SCAMPER exploration

**Starting point:** developers already combine natural-language prompts, interface definitions, examples, tests, and pseudocode when asking an LLM to implement software. **Adapt** structured requirements and pseudocode into a compact, target-independent notation; **combine** it with LLM translation so one reviewable description can guide generation for multiple programming languages. The central hypothesis is that explicit examples and constraints make intent more portable, not that a new syntax alone improves code quality.

## Validation log

No customer validation has been conducted. The concept and workflow above are hypotheses.
