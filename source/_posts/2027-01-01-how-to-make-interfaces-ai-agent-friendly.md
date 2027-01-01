---
layout: post
title: "How to make interfaces AI agent-friendly"
kind: article
created_at: 2027-01-01 10:00 -0800
description: What I learned about designing command-line tools that AI agents can use without being misled.
author: Priyanga P Kini
table_of_contents: true
---

Ask an AI agent how many coffee shops are in Brooklyn, and it may give you a confident number. But what if the tool it used only returned the first page of results, and never said so?

The agent has no way to know. Neither do you.

The fundamental problem is that AI agents cannot reliably fill in the gaps that people bridge with context, convention, and intuition. Agents act on what the interface exposes, so they have to guess at hidden assumptions, ambiguous inputs, and unclear outputs.

That is how a command can run successfully and still produce a wrong answer.

A wrong filter can produce a plausible zero. An inferred context can silently resolve to the wrong result. An error can explain what failed without explaining how to recover.

Designing tools with AI agents as their users is the right mental model. The interface needs to help the agent discover available actions, provide the right inputs, interpret the result, and choose the next step.

## The Contract Problem

Consider a command-line interface (CLI), a tool you run by typing commands, designed to query complex geospatial data. Combined with an agent’s natural-language abilities, it lets anyone ask the coffee shop question in plain language.

The user does not need to know GIS, spatial databases, query syntax, or the tool’s internal data model. The agent translates the question into tool calls.

That translation only works when the agent understands the tool’s contract:

- What does the tool do?
- Which commands are available?
- Which inputs are required?
- What values are valid?
- What does the output mean?
- Is the result complete?
- What should happen when the request fails?

When people use a new tool, they fill in many of these gaps through documentation, examples, conventions, and intuition. An agent can't be relied on to notice what the interface leaves out.

## A Successful Command Can Still Mislead

The most important failure mode I found was not a command that crashed. It was a command that succeeded while giving the agent an incomplete or misleading picture.

Suppose a query returns a list of [places](https://docs.overturemaps.org/guides/places/#what-is-a-place). The tool applies a result limit and returns the first few items. If the output does not say that the list was truncated, the agent may treat those items as the complete answer.

The command succeeded. The output is valid. The agent is still wrong.

A similar problem happens with filters. A query may return zero results because the agent searched the wrong field or used a value that exists elsewhere in the data. An unexplained zero looks like a legitimate answer:

> There are no coffee shops in Brooklyn.

The actual problem may be:

> The value exists, but it was searched against the wrong field.

The tool needs to expose enough information for the agent to distinguish these cases.

## Discoverability Is Part of the Interface

When I start using a new CLI tool, I usually build a mental model of it.

I read an overview, review the available commands, look at examples, search the documentation, and see how others use the tool. Over time, these activities become a learned workflow.

Agents need the same information in an accessible form.

Command names are an important part of this. A task-oriented command is easier to discover than a generic command whose purpose is hidden behind flags.

If a user asks for coffee shops in Brooklyn, commands named around concepts such as `find`, `place`, and `category` give the agent useful signals. The command vocabulary becomes part of the interface’s discoverability.

Tools can also expose discovery commands that let the agent inspect available commands, supported fields, valid categories, resource types, schemas, example values, and sample output.

A sample-output command is particularly useful for complex data. The agent can inspect the shape of the response before attempting to filter or transform it.

For a nested JSON response, the agent needs to know whether the relevant value is located at:

`place.category.name`

or:

`properties.categories[].label`

People often inspect a sample instinctively. Giving the agent an explicit way to do the same improves its ability to form correct queries.

## Surface the Tool’s Assumptions

Tools frequently make assumptions to make ordinary input convenient.

A user may provide an abbreviation, an incomplete place name, or a natural-language category. The tool may resolve that input to one of several possible values.

That resolution is useful, but it is also a decision.

If the tool silently maps an ambiguous input to one interpretation, the agent cannot tell whether the result is based on the user’s intended value. It sees only the final output.

Drew Breunig's [botmap design notes](https://github.com/dbreunig/botmap/blob/main/designing_cli_interfaces_for_data_products.md) describe a good example. An agent searched for Target stores in "Alameda, CA". The tool picked Alameda County in Saskatchewan, Canada, and returned zero stores. The agent blamed its query, not the place.

The tool should communicate the assumption. For example, an illustrative message:

```text
"Alameda, CA" matched more than one place.
Using: Alameda County, Saskatchewan, Canada.
Also matched: Alameda, California, United States.
To choose California, retry with "Alameda, US-CA".
```

The agent can then continue, ask for clarification, or retry with a more specific value.

A hidden assumption creates a debugging gap. An explicit assumption gives the agent a point to inspect.

## Keep Data and Diagnostics Separate

A small interface decision can have a large effect on reliability: keep machine-readable output separate from diagnostics.

Results should be written to standard output. Warnings, explanations, and errors should be written to standard error.

This gives the agent two distinct channels:

- `stdout`: the data to parse
- `stderr`: what happened and what to do next

Without that separation, a warning can become indistinguishable from a result. A parser may treat an error message as data, or the agent may fail to recognize that a successful-looking response contains an important warning.

## Errors Should Include a Recovery Path

An error that says what went wrong is useful. An error that also says what to do next is much more useful.

Compare these illustrative messages:

```text
No results found.
```

with:

```text
No results found for field "region".
The value "Brooklyn" exists under field "place".
Retry using the "place" filter.
```

The second response gives the agent a path forward.

In one experiment, I made the tool check whether a zero-result filter used a value that existed under another field. It then named the correct field and explained how to retry, and wrong-field failures dropped to zero.

This pattern also applies to invalid values, unsupported combinations, missing arguments, permission failures, timeouts, rate limits, and partial results.

## Make Incomplete Results Explicit

When a result is partial, the output should communicate that truncation occurred, how many results were returned, whether more results exist, how to request them, and whether the current result can safely answer the user’s question.

An illustrative example:

```text
Returned 100 of 1,842 matching records.
The result is incomplete.
Use pagination or increase the limit to retrieve the remaining records.
```

A warning like this cut truncation failures in my experiments.

## Ship Context Alongside the Tool

Documentation is useful, but agents benefit when relevant operating instructions are available alongside the tool.

A compact skill or instruction file can explain what the tool is for, which commands to use for common tasks, how to inspect the schema, how to interpret output, how to handle partial results, and how to recover from common errors.

This context gives the agent a starting mental model.

The tool can also expose documentation through a command, similar to a man page.

## What I Tested

I used [botmap](https://github.com/dbreunig/botmap), a CLI for querying map data, as the testbed. The experiment code and evaluation loop are available in [nilenso/autoresearch](https://github.com/nilenso/autoresearch).

Each attempt ran in an isolated directory. The agent received a question and shell access, but the commands were not prescribed. Discovering how to use the tool was part of the test.

A command logger recorded arguments, outputs, exit codes, execution duration, and the agent’s transcript.

I explored two optimization loops. The first was an [autoresearch loop](https://github.com/karpathy/autoresearch): an agent inspects failures, proposes a change to the tool, tests it, and repeats. The second used GEPA's [optimize_anything](https://arxiv.org/pdf/2605.19633), an optimizer that proposes changes to text, such as instructions or code, using scores and written feedback from an evaluator. For each proposed change, the evaluator applied it and ran the question attempts.

The evaluation itself required care.

Counting command errors alone can reward a tool for silently returning misleading data. Adding a useful warning may increase the number of visible failures because the evaluator can now see a problem that was previously hidden.

The useful measurements were broader:

- Was the final answer correct?
- Did the agent recognize the problem?
- Did it recover?
- Did it choose the right next action?
- How much time and context did recovery consume?

## The Mental Model to Keep

A tool interface is a contract.

When designing a tool, ask what the agent can know after every command.

Can it tell whether the result is complete? Can it identify the assumptions that shaped the result? Can it distinguish data from diagnostics? Can it determine what to try next if it fails?

The strongest improvements in my experiments came from making existing information visible: disclosing incomplete output, explaining detectable query mistakes, and providing a usable recovery path.

Agent-friendly interfaces do not require the tool to predict every possible agent mistake. They require the tool to expose enough of its contract for the agent to inspect what happened and choose the next correct action.
