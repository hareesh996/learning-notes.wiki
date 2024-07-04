# Pydantic

pydantic is a 'data validation library' for the python.

* Works with python type annotations. But rather than static type checking, the are actively used at runtime for data validation and conversion.
* Provides built-in methods to serialize/deserialize models to/from JSON, disctionaries, stc.
* LangChain leverages Pydantic to create JSON Scheme describing function.

# Tagging

* We have seen the LLM, given a function description, select arguments from the input text generate a structured output forming a function call.
* More generally, the LLM can _evaluate_ the input text and generate structure output.

![image](https://github.com/hareesh996/learning-notes/assets/10321830/03201aab-01cc-4613-8a63-e2150b63c298)

# Tools and routing

* functions and services an LLM can utilize to extend its capabilities are named "tools" in Langchain
* LangChain has many tools available
    - Search tools
    - Math tools
    - SQL tools

# Agent Basics

## Agents
* are a combination of LLMs and code
* LLMs reason about what steps to take and call for actions.

## Agent loop
* Choose a tool to use
* Observe the output of the tool
* Repeat until a stopping condition is met

## Stopping conditions can be:
* LLM determinsed
* Hardcoded rules
