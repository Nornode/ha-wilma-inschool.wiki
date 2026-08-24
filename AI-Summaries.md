# AI Summaries

This page explains how to summarize long Wilma content with Home Assistant conversation agents and store the result in Wilma text entities.

## Why This Is Needed

Entity state values are limited to 255 characters. AI summaries are often longer than that.

The Wilma integration provides source-specific text entities per student so summaries can be split across multiple states and still exposed as one long value through an attribute.

## Source-Specific Text Entities

For each student, the integration creates these optional text entities (disabled by default):

- `text.wilma_<student>_latest_message_summary_part_1..3`
- `text.wilma_<student>_latest_bulletin_summary_part_1..3`
- `text.wilma_<student>_latest_attendance_summary_part_1..3`

Enable the ones you want in Home Assistant entity settings.

## Blueprints

Use one of these source-specific blueprints:

- `blueprints/automation/wilma/ai_latest_message_summary_to_text.yaml`
- `blueprints/automation/wilma/ai_latest_bulletin_summary_to_text.yaml`
- `blueprints/automation/wilma/ai_latest_attendance_summary_to_text.yaml`

Each blueprint exposes an editable `llm_instructions` input so you can tune the prompt in `conversation.process` without editing Python code.

## Long Summary Storage

The blueprints split the summary into three 255-character chunks:

- part 1: characters `0..254`
- part 2: characters `255..509`
- part 3: characters `510..764`

The integration then exposes the full concatenated summary as an attribute on the part 1 entity.

## Example (Message)

```yaml
alias: Wilma StudentA latest message AI summary
use_blueprint:
  path: wilma/ai_latest_message_summary_to_text.yaml
  input:
    source_entity: sensor.wilma_studenta_latest_message
    language: en
    agent_id: conversation.home_assistant
    llm_instructions: >-
      If the text is longer than 500 characters, return a concise and readable
      summary. Keep the summary under 700 characters.
    summary_part_1: text.wilma_studenta_latest_message_summary_part_1
    summary_part_2: text.wilma_studenta_latest_message_summary_part_2
    summary_part_3: text.wilma_studenta_latest_message_summary_part_3
```

## Template Sensor Using Full Attribute

Use a template sensor to read the long summary from an attribute instead of from a 255-character state.

```yaml
template:
  - sensor:
      - name: "Wilma StudentA latest message summary"
        state: >-
          {{ states('text.wilma_studenta_latest_message_summary_part_1') }}
        attributes:
          summary: >-
            {{ state_attr('text.wilma_studenta_latest_message_summary_part_1', 'summary') | default('', true) }}
```

The `summary` attribute can hold text longer than 255 characters.
