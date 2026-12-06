# Lab 2.3 · Build a two-turn Streamlit chat

[Study note](../03-chat-with-data.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Build a small policy chat** in a warehouse-runtime Streamlit app in the lab schema. Select a warehouse, use a role with CREATE STREAMLIT and the needed Cortex and warehouse privileges, and add `snowflake-snowpark-python` if needed. Each submitted question makes one model call.

Replace the app body with this Python. The question stays a bound SQL parameter, including any quotes typed by the user.

~~~python
import json
import streamlit as st
from snowflake.snowpark.context import get_active_session

session = get_active_session()
history = st.session_state.setdefault("history", [])
policy = "R1: Opened books can be returned within 14 days. Sealed books: 30 days."

for message in history:
    st.chat_message(message["role"]).write(message["content"])

question = st.chat_input("Ask about book returns")
if question:
    turn = {"role": "user", "content": question}
    st.chat_message("user").write(question)
    prompt = ("Answer from policy R1. Say unknown when it is silent.\n"
              + policy + "\nConversation:\n" + json.dumps(history[-4:] + [turn]))
    reply = session.sql(
        "SELECT AI_COMPLETE(?, ?) AS ANSWER",
        params=["llama3.3-70b", prompt]
    ).collect()[0]["ANSWER"]
    if reply:
        history.extend([turn, {"role": "assistant", "content": reply}])
        st.chat_message("assistant").write(reply)
    else:
        st.error("No answer returned. Check the model and app role.")
~~~

1. Ask “How long can I return an opened book?” then “What about a sealed one?” Check for 14 and 30 days respectively.
2. Ask “Who pays postage?” The policy provides no answer. Inspect any invented detail.
3. Clear the app session and ask only “What about a sealed one?” Compare the wording with the previous follow-up. Delete the practice app in Snowsight when finished.

This version uses a fixed policy and explicit conversation text. In an Analyst app, preserve the API’s structured analyst response in the `messages` array.
