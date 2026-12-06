# Lab 2.5 · Register and call a Python model

[Study note](../05-bring-your-own-model.md) · [Practice setup](../../setup.md) · [Domain labs](readme.md)

**Goal** · Train a tiny third-party text classifier and call its registered version from Snowflake. This models ticket routing with scikit-learn. It teaches the deployment lifecycle without requiring an LLM download or GPU.

Create a Python notebook in the lab schema with a warehouse runtime, or another Snowflake Python environment with an active Snowpark session. Add `snowflake-ml-python`, `scikit-learn` and `pandas`. Your role needs CREATE MODEL on the schema and warehouse USAGE. Run the registration cell once per fresh model version.

~~~python
import pandas as pd
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from snowflake.ml.registry import Registry
from snowflake.snowpark.context import get_active_session

session = get_active_session()
train = pd.DataFrame({"BODY": ["parcel late", "parcel missing", "charge twice", "charge wrong"]})
labels = ["delivery", "delivery", "billing", "billing"]
model = Pipeline([
    ("text", ColumnTransformer([("words", CountVectorizer(), "BODY")])),
    ("classifier", LogisticRegression(random_state=0))
]).fit(train, labels)

reg = Registry(session=session, database_name="GENAI_STUDY_DB", schema_name="LAB")
version = reg.log_model(model, model_name="LAB_TICKET_ROUTER", version_name="V1",
                        sample_input_data=train)
~~~

Use a second cell to compare the local and registered versions on the same input.

~~~python
probe = pd.DataFrame({"BODY": ["parcel missing", "charge twice"]})
print(model.predict(probe))
print(version.run(probe, function_name="predict"))
~~~

**Check** · Both paths should give `delivery` then `billing`. If registration fails, inspect supported package versions and the input column signature. For practice with a changed version, add one labeled row, refit and register as `V2`.

**Container extension** · In Snowsight, use `SHOW COMPUTE POOLS;` and `SHOW IMAGE REPOSITORIES;` to inspect what your role can see. For an actual deployment, follow the [Snowflake service tutorial](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/tutorials/tutorial-1) through image upload, service creation, endpoint check and teardown. The tutorial creates separately billed infrastructure.

**Cleanup** · Run `DROP MODEL GENAI_STUDY_DB.LAB.LAB_TICKET_ROUTER;` after comparing the predictions. Shut down the notebook runtime when finished.
