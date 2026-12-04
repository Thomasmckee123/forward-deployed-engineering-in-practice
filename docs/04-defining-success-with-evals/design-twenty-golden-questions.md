# Design twenty golden questions

## Goal

Design twenty cases defining the assistant behaviour, evidence and failures to check before release.

## Steps taken

- 20 test cases were created
- each test covers a different section, i.e legal access, unidentified users, malicious instructions etc

## Commands

I used the example to create 5 tests then I fed ai the relevant data and told it to give me ideas, I then checked the output and added my own info

## Results

- Twenty case designs are present.
- legal content and metadata at every layer is forbidden.
- shipment changes are prohibited.
- the difference between an unavailable search and missing evidence is distinguished

## Observations

Safe refusals are important, invented answers and leakage are a big issue that can be caused by AI Hallucinating.
you need to explain why some expected forbidden descriptions need clarification.
