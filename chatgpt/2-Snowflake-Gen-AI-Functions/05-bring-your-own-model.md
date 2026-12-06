# 2.5 Run a third-party model

[Domain index](readme.md) · [Snowflake practice](practice/05-bring-your-own-model.md)

## From a trained model to an inference call

The **Model Registry** stores a named model, its versions, dependencies, input/output signature and supported methods. Log a trained artifact with sample input or an explicit signature. Call a particular version to reproduce an earlier result.

- **Warehouse inference** suits supported models and dependencies that fit a warehouse. A small scikit-learn text classifier is enough to learn the lifecycle.
- **SPCS inference** gives you a container runtime and a CPU or GPU compute pool. Use it for heavier models or custom dependencies. A stored model version and a running service have different lifecycles.
- **Training or fine-tuning** produces model artifacts. Logging records them and serving exposes inference. Track the base model, dataset version and held-out evaluation before promoting a fine-tuned version.

## What each container object does

| Object | Job |
| --- | --- |
| Docker image | Packages model code, dependencies and an entry point. Build for Snowflake’s supported platform. |
| Image repository | Stores the image in Snowflake. Push it using the repository URL and a Snowflake-authenticated client. |
| Service specification | YAML identifies the image, resource requests and endpoint port. The container must actually listen on that port. |
| Compute pool | Supplies nodes of the chosen instance family. A GPU image needs a compatible pool and region. |
| Service | Starts containers from the specification on the pool. Inspect container status and logs before calling its endpoint or service function. |

## Read a container specification

This illustrative service fragment assumes you already pushed a model server image and it listens on port 8080. The leading path identifies the Snowflake database, schema and image repository.

~~~yaml
spec:
  containers:
    - name: predictor
      image: /genai_study_db/lab/model_images/router:v1
  endpoints:
    - name: predict
      port: 8080
~~~

An operator creates the image repository, pushes the image, then creates the service **in a compute pool** using this specification. Pin an image tag so the service version can be traced to the model artifact.

**Example** · A prediction works locally but the deployment never becomes ready. Check the image path, startup logs, memory request and port before changing the trained weights. A pool can incur compute charges while it has active nodes.

**Snowflake documentation** · [Model Registry](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/overview) · [Custom model types](https://docs.snowflake.com/en/developer-guide/snowflake-ml/model-registry/bring-your-own-model-types) · [Snowpark Container Services](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/overview)
