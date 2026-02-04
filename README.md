# Data contract 
This section defines the structure, meaning, and rules of the chatbot dataset.

## Feilds
Each row uses these fields for intent labels and response selection.
- name

    - type: text (string)

    - allowed values: any non-empty label in CamelCase

    - example: roomSearchRequest

- type

    - type: text (string)

    - allowed values: intent, entity, response

    - example: intent

- allowed_values

    - type: text (string)

    - allowed values: free-form list, or none if not used

    - example: intent|entity|response

- example

    - type: text (string)

    - allowed values: any non-empty example row

    - example: User asks to find a study room near the library

## Assumptions


- One row equals one training example.

- Each row maps to one intent.

- The example field shows a real user-style input for that intent.

## Constraints

- No field may be blank.

- Intent labels must stay consistent across the dataset.

-The type value must match the allowed set: intent, entity, or response.

- Field names must match this contract exactly.
