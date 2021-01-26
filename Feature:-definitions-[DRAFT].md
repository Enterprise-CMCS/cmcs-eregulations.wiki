DRAFT

# Description

In scope: words defined in the reg itself.

Out of scope: Lots of words in regs might be useful to explain/define that aren’t formally defined in the reg itself.

# Resources informing this

* Comparative review: [how other eRegs instances do definitions](Comparative-Review#definition-aids)
* Subject matter context below
* [Definitions tag on research quotes](https://dovetailapp.com/projects/02227f1b-b36b-4c64-a603-4e20fd773c42/tags/9d843838-59bf-47e0-aaf2-a913d4f7a0b3#v=ewAiAHEAIgA6ACIAIgB9AA) + [collected insight from research](https://dovetailapp.com/projects/02227f1b-b36b-4c64-a603-4e20fd773c42/insights/5f61ab83-654b-491e-b2fd-c2ef3463d745)

# Problem statement

Readers of CMCS regs need to know what specific terms mean as defined by the regulation that they’re looking at, in order to properly interpret the reg. 

This especially applies when they’re reading an individual section or paragraph that includes terms that were defined much earlier in the reg, they need to know (once within a section) that the term was defined - and an experienced reader may know, but a new reader may not.

Sometimes the reg says for a specific term “as defined by x (part, subpart, section)” to give clear context. Often it doesn’t.

# Feature hypothesis

* **We believe that**: giving people an indication that a term has an official definition within the reg (and what the definition is or how to find it)
* **For**: most people reading regs, especially people who are less familiar with the piece that they're reading (whether they're learning to read regs in general, or whether they're not familiar with that specific piece)
* **Will result in**: more confidence and more accurate interpretations
* **We will know we are right when**: less experienced people can find the definitions + more experienced people consider the definitions accurate

# Decisions

* [Date] The way that eRegs does definitions (precise matching with denylisting specific terms) has too much risk of misleading definitions. We want to at minimum do allowlisting instead.

# Subject matter context

## Why definitions matter to regulations readers

Regulation writers spend a lot of energy on defining specific words as part of their efforts to provide a specific interpretation to people who need to implement them. Sometimes the definitions are counter-intuitive or really subtle and context-specific, so as a reader trying to understand regulations, you need to know the definitions.

In the specific case of CMCS, it does not want ambiguity in how it instructs states, because different interpretations and applications among different states could cause a lot of confusion.

It’s common for a word in the middle of a reg to have been defined in an earlier section, and it can be non-obvious to the reader that this word has a specific definition anywhere, unless it’s specifically taught or shown to the reader to look for definitions.

For example, an experienced reader may print out the list of definitions to have at hand while reading a reg, similar to how they may print out a related reg to cross-reference while reading a reg. This is part of the complex (and often unwieldy) manual cross-referencing involved in reading a reg with existing tooling.

You typically don’t read the definitions section as a whole - you reference it from other sections.