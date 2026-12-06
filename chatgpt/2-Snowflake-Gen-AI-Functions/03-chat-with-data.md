# 2.3 Build a conversation with data

[Domain index](readme.md) · [Snowflake practice](practice/03-chat-with-data.md)

## What changes on turn two?

A user asks “How many refunds were there in April?” and follows with “And in May?” The second question supplies a month. The earlier turn supplies the metric. The app must retain that context and pass it to the service.

1. **Capture** the new message and its role. Keep a history per user session.
2. **Send** the relevant conversation, semantic view or supporting passages. Trim old turns as the context grows.
3. **Render** the answer appropriate to the service. Analyst can return explanatory text, a SQL statement or suggestions for an ambiguous question. Review SQL before execution and display which metric or source it used.

## Which interface fits?

| Interface | What you control |
| --- | --- |
| Streamlit in Snowflake | Python app, session state, input widgets, history and display. Check which role the app executes under. |
| Analyst REST API | Send `POST /api/v2/cortex/analyst/message` with a `messages` array and semantic view. Include earlier user and analyst turns for follow-ups. |
| Cortex Agent / Snowflake Intelligence | Configure tools, descriptions and instructions. Give consumers access to the agent and needed tools. |

**One-turn Analyst request body** · Replace the object name with a semantic view your role can use. The response has typed content blocks. An app should handle a clarification before trying to execute SQL.

~~~json
{
  "semantic_view": "GENAI_STUDY_DB.LAB.LAB_SALES",
  "messages": [{"role": "user", "content": [{"type": "text", "text": "What are net sales by region?"}]}]
}
~~~

**Snowflake documentation** · [Streamlit in Snowflake](https://docs.snowflake.com/en/developer-guide/streamlit/about-streamlit) · [Analyst REST API](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst/rest-api) · [Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents)
