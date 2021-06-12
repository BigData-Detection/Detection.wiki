# What is Misuse Detection?
 It is a method of detecting corresponding patterns for an attack that is already known. Misuse detection is intended to be implemented through classification. Classification is a supervisor learning process that identifies categories of existing data and predicts categories of input data. Classification models identify network information and its relationship to attack types, classify input data whether it is an attack or not, and analyze what kind of attack it is.

## Architecture
![misuse](https://user-images.githubusercontent.com/65495429/121763425-f90eac80-cb76-11eb-842f-0f3e293e5541.jpg)

## Characters
- Determining patterns (signatures) based on analysis results of specific attacks.
- Exploiting known intrusion behaviors to detect intrusion and considering intrusion if consistent with a given model.

## Advantages
- Low false detection rate
- Low-Moon System (Inference-Based, Knowledge Base)
- Trojans can detect backdoor attacks

## Disadvantages
- Need continuous attack pattern update for new attack detection
- Undetectable for new attacks that are not in pattern

## kind
- Expert Systems
- Neural network
- Analyze Signature
- Patriot
- Pre-Commercial Analysis
- Genetic Algorithms
- Knowledge Base