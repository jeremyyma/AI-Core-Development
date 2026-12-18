# Welcome to RAG+ Hana Vector Engine module of AI Developer Foundation Program

If you haven't started the course on Success Map Learning yet, please begin the course ["Retrieval-Augmented Generation (RAG) with Hana Vector Engine" here](https://learning.sap.com/courses/prd-hc-introduction/sap-hana-cloud-vector-engine_318021b1-9784-48e8-9983-472df97ce59e).

## New to Jupyter Notebooks? 

See the [Jupyter Notebook documentation](https://jupyter-notebook.readthedocs.io/en/latest/notebook.html) for a walkthrough of this environment. 

#### Before You Begin
- Click the **Serverless** button at the top-right of this page. Sometimes the label could also be "Unknown"
- Choose **“Serverless”** to begin. This will ensure that all your dependencies are pre-installed.

⚠️ Important: If your session remains idle and expires, you’ll need to click Connect → Serverless again and re-run all cells from the start.

#### How to Run a Cell
1. Click inside any cell to select it.
2. Click on the **Run cell** button at the top-left of the cell to run it. You can also use the **Shift+Enter** shortcut key.
4. The result appears directly below the code.

Run cells from top to bottom, one at a time.

🍃 If you want to productize an AI use case at SAP, you will need to [provision an AI Core service in your BTP subaccount](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/enabling-service-in-cloud-foundry).

> 📘 **SAP Help reference – Introduction to RAG**
>
> - [Grounding (SAP AI Core)](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/grounding)
> - [Vectors, Vector Embeddings, and Similarity Measures](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/vectors-vector-embeddings-and-similarity-measures)
> - [Creating Text Embeddings with SAP AI Core](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/creating-text-embeddings-with-sap-ai-core)

```python
%pip install -q requests hana-ml hdbcli "sap-ai-sdk-gen[all]==5.6.3" cryptography pypdf
```

<details><summary>Output</summary>

```text
ERROR: pip's dependency resolver does not currently take into account all the packages that are installed. This behaviour is the source of the following dependency conflicts.
msal 1.36.0 requires cryptography<49,>=2.5, but you have cryptography 51.0.1 which is incompatible.
Note: you may need to restart the kernel using %restart_python or dbutils.library.restartPython() to use updated packages. A package that was already imported in this session keeps its loaded version until you restart; packages that were not imported yet can usually be imported without a restart.
```

</details>

```python
dbutils.library.restartPython()
```

```python
from hdbcli import dbapi
import hana_ml.dataframe as dataframe
from gen_ai_hub.proxy.langchain.openai import OpenAIEmbeddings
from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client
from langchain.chains import RetrievalQA
from langchain.text_splitter import CharacterTextSplitter
from langchain.text_splitter import TokenTextSplitter
from langchain.document_loaders import TextLoader
from langchain.document_loaders import PyPDFLoader
from langchain_community.vectorstores.hanavector import HanaDB
```

<details><summary>Output</summary>

```text
jwcrypto is not installed. Install it to use credential store features. ModuleNotFoundError: No module named 'jwcrypto'
```

</details>

```python
#This script is used to get the access token for the BTP LLM API
import json
import requests

secret = dbutils.secrets.get(scope="PROD_XGTP_SCOPE", key="LEARNING_GENAIXL")
svcKey = json.loads(secret)
authUrl = svcKey["url"]
clientid = svcKey["clientid"]
clientsecret = svcKey["clientsecret"]
apiUrl = svcKey["serviceurls"]["AI_API_URL"]

# request token
params = {"grant_type": "client_credentials" }
resp = requests.post(f"{authUrl}/oauth/token",
                    auth=(clientid, clientsecret),
                    params=params)

BtpLlmApiUrl = apiUrl
BtpLlmAccessToken = resp.json()["access_token"]
```

```python
print("Keys in svcKey:", list(svcKey.keys()))
print("Auth URL:", authUrl)
print("API URL:", apiUrl)
print("API clientid:", svcKey["clientid"])
print("API clientsecret:", svcKey["clientsecret"])
```

<details><summary>Output</summary>

```text
(output omitted: it contained service-key credentials)
```

</details>

```python
# Set the environment variables for the BTP LLM API
import os 

# Define Keys HERE
env_vars = {    
 "AICORE_AUTH_URL": authUrl,
 "AICORE_CLIENT_ID": clientid,
 "AICORE_CLIENT_SECRET": clientsecret,
 "AICORE_RESOURCE_GROUP": "default",
 "AICORE_BASE_URL": apiUrl
}

os.environ.update(env_vars)
```

# Retrieval-Augmented Generation (RAG) 

In this section, we will explore **Retrieval-Augmented Generation (RAG)**, a powerful technique for combining the strengths of retrieval and generation. RAG uses a combination of information retrieval and language models to generate responses based on retrieved content from external knowledge sources.

## Why is RAG important?

RAG provides a solution for answering complex queries by:
1. Retrieving relevant information from large collections of unstructured data.
2. Generating a coherent and context-aware response based on retrieved content.

Use cases include:
- Question answering systems.
- Document summarization.
- Chatbots that need up-to-date or specific external knowledge.

## Motivating example
Large language models have not likely been trained on specific company information, especially not company internal information. Like in the example below.

```python
from gen_ai_hub.proxy.native.openai import chat
import json


messages = [ {"role": "user", "content": "Can I be reimboursed if I need to cancel my booked business trip because of personal reasons at SAP?  The reason is I lost a tooth and need to see dentist Monday"} ]

kwargs = dict(model_name='gpt-4o-mini', messages=messages)
response = chat.completions.create(**kwargs)
response_dict = response.model_dump()
message_value = response_dict['choices'][0]['message']['content']
message_value
```

<details><summary>Output</summary>

```text
"SAP's reimbursement policies can vary based on internal guidelines and the specific circumstances of your situation. Generally, business travel reimbursement for cancellations due to personal reasons, such as a dental emergency, may not be covered. \n\nIt's best to check your company's travel policy or consult with your HR or finance department for clarification regarding your situation. They can provide specific guidance on whether your situation qualifies for reimbursement and what steps you should take."
```

</details>

## RAG with HANA Vector Engine

_(image omitted: diagram.png)_

This code performs the document split (loaded using PyPDF Loader available with Langchain) in chunks of size 200 & chunk overlap 25. If you wish to use a text file, you can use TextLoader added as import below (for other file types supported, refer - https://python.langchain.com/docs/modules/data_connection/document_loaders/)

split of the text is done and embedding model is initiated using text-embedding-3-large

_(image omitted: image.png)_

```python
#Policy download links- [internal SAP link removed]

from langchain.document_loaders import PyPDFLoader

# Load PDF
loaders = [
    # Multiple documents on purpose - data
    PyPDFLoader("GlobalTravelPolicy (English).pdf"),
    PyPDFLoader("SAP Global Environmental Policy_Internal_ENGLISH.pdf"),
]
docs = []
for loader in loaders:
    docs.extend(loader.load())
```

> 📘 **SAP Help reference – Chunking Strategies**
>
> - [Vectors, Vector Embeddings, and Similarity Measures](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/vectors-vector-embeddings-and-similarity-measures)
> - [Creating Text Embeddings in SAP HANA Cloud](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/creating-text-embeddings-in-sap-hana-cloud)


### Why Split Documents and Maintain Overlaps?

In retrieval-augmented generation (RAG), splitting large documents into smaller chunks is essential for efficient retrieval and better generation. Here's why:

1. **Memory Constraints**: Large documents can be too big to process all at once in memory. Splitting into smaller, manageable chunks ensures the system can handle them efficiently.
2. **Improved Retrieval**: Splitting allows the retrieval engine to match relevant sections more accurately, rather than considering an entire large document.
3. **Maintaining Context with Overlap**: When splitting, overlaps between chunks help preserve context. This is important because the boundary of one chunk might split a coherent idea. The overlap helps ensure that the retrieval engine doesn’t lose important information that might span two chunks.

### Chunking Strategies

We are mentioning three chunking strategies, while acknowledging there could be additional ones that may require your own research and experimentation.

1️. **Fixed-Size Chunking**

* Splits text into fixed-sized chunks based on tokens or characters.
* Positives: Simple and easy to implement.
* Negatives: Often breaks sentences or paragraphs, leading to incomplete context.
    
2️. **Sliding Window Approach**

* Moves a fixed-size window across the text, creating overlapping chunks.
* Positives: Maintains context across chunks.
* Negatives: Introduces redundancy, increasing computational overhead.

3️. **Recursive Splitting**

* Divides text at semantic or structural boundaries like sentences or paragraphs.
* Positives: Preserves meaning by aligning chunks with natural breaks.
* Negatives: Computationally intensive and requires advanced parsing techniques.

Selecting the right chunking strategy is vital for the accuracy in output of LLM-based applications. Fixed-size chunking offers simplicity but may lose meaning. Sliding windows maintain continuity but add redundancy. Recursive splitting ensures semantic integrity but requires careful implementation.

### Exercise: 
### Step 1: Explore Chunking with Overlaps
Let's experiment with chunking and overlaps. Adjust the `chunk_size` and `chunk_overlap` values in the code below and observe how the number of chunks changes.

```python

from langchain.text_splitter import RecursiveCharacterTextSplitter

# Modify the chunk_size and chunk_overlap parameters
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=15000,  # You can change this value
    chunk_overlap=150  # You can change this value
)

splits = text_splitter.split_documents(docs)
len(splits)  # Output the number of chunks
```

<details><summary>Output</summary>

```text
18
```

</details>


## Step 2: Text Splitting with Overlaps

To efficiently search over documents, we need to split them into smaller, manageable chunks. **RecursiveCharacterTextSplitter** is a tool designed to split text while preserving context through overlaps.

Why is splitting important?
1. **Memory efficiency**: Large documents are too big to process all at once.
2. **Better retrieval**: Small chunks enable more accurate and faster retrieval.
3. **Overlaps** help preserve context between chunks, preventing important information from being lost.

### Exercise:
Try adjusting the `chunk_size` and `chunk_overlap` parameters and observe how the number of chunks changes.

```python
# Split
from langchain.text_splitter import RecursiveCharacterTextSplitter
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size = 1500,
    chunk_overlap = 150
)
splits = text_splitter.split_documents(docs)
len(splits)
```

<details><summary>Output</summary>

```text
35
```

</details>

> 📘 **SAP Help reference – Searching and Distance Functions**
>
> - [Similarity Measures](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/similarity-measures)
> - [Performing Similarity Searches](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/performing-similarity-searches)
> - [L2DISTANCE Function](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/l2distance-function-vector)
> - [COSINE_SIMILARITY Function](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/cosine-similarity-function-vector)


### Step 3: Semantic Search and Distance Functions

Semantic search helps in retrieving documents that are semantically similar to a query, not just those with exact keyword matches. Common distance functions used in semantic search are:

1. **L2 (Euclidean) Distance**: Measures the straight-line distance between two points (vectors). It's commonly used in geometric contexts but may not capture similarity well in high-dimensional spaces.
When to use:
	•	Image search and spatial data: L2 distance is often used when the data represents physical space or continuous attributes, such as in image search or geographical location data. In these cases, the exact “distance” between two points in the vector space is meaningful.
2. **Cosine Similarity**: Measures the cosine of the angle between two vectors. This is often used in text retrieval tasks because it focuses on the direction rather than the magnitude of the vectors.
When to use:
	•	Text-based retrieval: Cosine similarity works well in natural language processing tasks, where the direction of the vector (representing the semantics of the text) matters more than its magnitude.
	•	Document clustering: When clustering text documents or searching for documents with similar topics, cosine similarity helps retrieve semantically related information even if the length of the documents varies.

Other possible distance measures include:
- **Manhattan Distance**: Based on the sum of absolute differences.  It works well when comparing structured (tabular) data with features that are unrelated or only loosely related.
- **Jaccard Similarity**: Measures the intersection over union of sets of tokens. Jaccard similarity is ideal for tasks where you compare sets of elements, such as keyword sets, tags, or lists. It measures how similar two sets are based on shared elements.

### Exercise: Compare Distance Metrics
Using the vectors below, calculate the L2 distance and cosine similarity between two text embeddings. Experiment with different metrics and see how the values change.

```python
from gen_ai_hub.proxy.native.openai import embeddings

response = embeddings.create(
    input="Non-compliance with the Global Travel Policy may lead to legal, tax or financial risk, and may even put SAP’s reputation at risk.",
    model_name="text-embedding-3-large"
)
print(response.data)
```

<details><summary>Output</summary>

```text
[Embedding(embedding=[-0.01568603515625, 0.01168060302734375, -0.01099395751953125, 0.022918701171875, 0.02789306640625, 0.022186279296875, -0.0085906982421875, -0.005077362060546875, 0.0008182525634765625, -0.0294952392578125, 0.0310821533203125, 0.01136016845703125, 0.0188751220703125, -0.0347900390625, -0.03369140625, 0.005107879638671875, -0.018280029296875, -0.02978515625, 0.0030994415283203125, 0.01531219482421875, -0.0125579833984375, -0.04107666015625, -0.0163726806640625, 0.0254364013671875, -0.01397705078125, 0.0050506591796875, -0.005031585693359375, 0.025665283203125, 0.01397705078125, 0.01220703125, -0.0238037109375, -0.0013742446899414062, 0.007568359375, -0.0396728515625, 0.00897216796875, 0.0208587646484375, 0.0408935546875, -0.0672607421875, -0.019927978515625, 0.0310516357421875, 0.01432037353515625, -0.01605224609375, 0.03326416015625, 0.031982421875, 0.02911376953125, -0.0258331298828125, -0.016021728515625, 0.0216064453125, -0.040130615234375, 0.022918701171875, -0.0183868408203125, -0.0278472900390625, -0.0020923614501953125, -0.053253173828125, 0.0093841552734375, 0.0001863241195678711, 0.02764892578125, -0.0146484375, 0.00441741943359375, 0.03814697265625, -0.023956298828125, 0.0187225341796875, 0.01062774658203125, 0.004161834716796875, 0.0114593505859375, -0.0205841064453125, 0.0230560302734375, -0.0273895263671875, -0.0078582763671875, -0.034912109375, -0.024322509765625, -0.01189422607421875, -0.013336181640625, 0.0389404296875, 0.0511474609375, -0
... [output truncated: 62123 more characters]
```

</details>

```python
len(response.data[0].embedding)
```

<details><summary>Output</summary>

```text
3072
```

</details>

```python
embedding_model = OpenAIEmbeddings(proxy_model_name='text-embedding-3-large')
```

```python
sentence1 = "The Global Travel Policy is based on SAP’s values, strategies, and principles"
sentence2 = "Do the cows come from Mars or from Vebus or from the lake nearby ?"
sentence3 = "SAP's Cloud Strategy is sound and customer adoption shows they value our company's offerings"
```

```python
from gen_ai_hub.proxy.langchain.openai import ChatOpenAI
from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client

proxy_client = get_proxy_client('gen-ai-hub')
chat_llm = ChatOpenAI(proxy_model_name='gpt-4o-mini', proxy_client=proxy_client, temperature=0.0)
```

```python
embedding1 = embedding_model.embed_query(sentence1)
embedding2 = embedding_model.embed_query(sentence2)
embedding3 = embedding_model.embed_query(sentence3)
```

NumPy's dot product function is a mathematical operation that takes two arrays of the same length and multiplies corresponding elements, followed by adding those products.  In the context of comparing embeddings, it's extremely useful because it can measure the cosine similarity between two vectors when they're normalized. When embeddings (high-dimensional vectors that represent text) are compared, the angle between them can signify the degree of similarity. Smaller angles indicate more similar embeddings and larger angles suggest less similarity. By using the dot product, we effectively measure the cosine of the angle between two embeddings, giving us a quantifiable measure of their similarity. This is key in many natural language processing tasks, such as searching for documents similar to a given query in a large corpus.

```python
import numpy as np
```

```python
np.dot(embedding1, embedding1)
```

<details><summary>Output</summary>

```text
np.float64(1.0001517470908112)
```

</details>

```python
np.dot(embedding1, embedding3)
```

<details><summary>Output</summary>

```text
np.float64(0.4243287334022483)
```

</details>

```python
np.dot(embedding2, embedding3)
```

<details><summary>Output</summary>

```text
np.float64(0.04462970816335954)
```

</details>

Microsoft's Azure API is currently limiting the number of simultaneous calls to 16, therefore we need to process the splits in batches.

### One of the criteria to run the below cells is to have the hana vector engine in a running state otherwise the connection will be refused. 
### If you have not yet set up the HANA Cloud instance, see the SAP Help references below.

> 📘 **SAP Help reference – Setting up Hana Vector Engine**
>
> - [Create an SAP HANA Cloud, SAP HANA Database Instance](https://help.sap.com/docs/hana-cloud/sap-hana-cloud-getting-started-guide/create-sap-hana-cloud-sap-hana-database-instance)
> - [Connecting to an SAP HANA Database in SAP HANA Cloud](https://help.sap.com/docs/hana-cloud/sap-hana-cloud-getting-started-guide/connecting-to-sap-hana-database-in-sap-hana-cloud)
> - [Creating Tables with REAL_VECTOR Columns](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/creating-tables-with-real-vector-columns)

> 📘 **SAP Help reference – RAG Pipeline**
>
> - [Performing Similarity Searches](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/performing-similarity-searches)
> - [Creating Text Embeddings with SAP AI Core](https://help.sap.com/docs/hana-cloud-database/sap-hana-cloud-sap-hana-database-vector-engine-guide/creating-text-embeddings-with-sap-ai-core)
> - [Using the Grounding Module](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/using-grounding-module)


## Step 4: Setting Up the Vector Store

A **vector store** allows us to efficiently store and retrieve document embeddings (dense vector representations of documents).

## Before Running next Cell

Update the `hana_config.json` file (located in the same directory as this notebook) with your HANA credentials:

> `{"hana_user": "your_hana_user_id", "hana_password": "your_hana_password"}`

Replace the placeholder values with your actual HANA user ID and password before executing the next cell.

```python
import json, os

config_path = "hana_config.json"

with open(config_path) as f:
    _config = json.load(f)

os.environ["HANA_USER"] = _config["hana_user"]
os.environ["HANA_PASSWORD"] = _config["hana_password"]
del _config  # don't leave credentials sitting in a variable


HANA_USER_VDB = os.environ["HANA_USER"]
HANA_PASSWORD_VDB = os.environ["HANA_PASSWORD"]

#Define the HANA Cloud host - this host was configured during the HANA Cloud instance creation
# Hint1- This is your SQL Endpoint. But remove ":443" from the SQL Endpoint as port is already hardcoded
# Hint2- In HANA Cloud Central, click on your instance, then click on button "Copy SQL Endpoint" at the top right corner
HANA_HOST = ''
```

Establish the connection to HANA DB

```python
# Use connection settings
connection = dbapi.connect(
    address=HANA_HOST,
    port=443,
    user=HANA_USER_VDB,
    password=HANA_PASSWORD_VDB,
    encrypt='true',
    autocommit=True
)
```

<details><summary>Output</summary>

```text
---------------------------------------------------------------------------
Error                                     Traceback (most recent call last)
File <command-8136247868436675>, line 2
      1 # Use connection settings
----> 2 connection = dbapi.connect(
      3     address=HANA_HOST,
      4     port=443,
      5     user=HANA_USER_VDB,
      6     password=HANA_PASSWORD_VDB,
      7     encrypt='true',
      8     autocommit=True
      9 )

Error: (-10719, "Connect failed (invalid SERVERNODE ':443')")
```

</details>

```python
# Connection Context
conn = dataframe.ConnectionContext(
    address=HANA_HOST,  
    port=443,
    user=HANA_USER_VDB,
    password=HANA_PASSWORD_VDB,
    encrypt='true',
    autocommit=True
)
print(conn)
```

<details><summary>Output</summary>

```text
---------------------------------------------------------------------------
Error                                     Traceback (most recent call last)
File <command-8136247868436676>, line 2
      1 # Connection Context
----> 2 conn = dataframe.ConnectionContext(
      3     address=HANA_HOST,  
      4     port=443,
      5     user=HANA_USER_VDB,
      6     password=HANA_PASSWORD_VDB,
      7     encrypt='true',
      8     autocommit=True
      9 )
     10 print(conn)

File /local_disk0/.ephemeral_nfs/envs/pythonEnv-9ad0848a-508d-4b81-bfb6-295472e98cc9/lib/python3.12/site-packages/hana_ml/dataframe.py:577, in ConnectionContext.__init__(self, address, port, user, password, autocommit, packetsize, userkey, spatialtypes, encrypt, sslValidateCertificate, pyodbc_connection, abap_sql, sslKeyStore, vectoroutputtype, use_credentialstore, credentialstore_servicekey_file, credentialstore_namespace, credentialstore_passwordname, **properties)
    575     self.connection = pyodbc.connect(pyodbc_connection)
    576 else:
--> 577     self.connection = dbapi.connect(
    578         address,
    579         port,
    580         user,
    581         password,
    582         autocommit=autocommit,
    583         packetsize=packetsize,
    584         userkey=userkey,
    585         spatialtypes=spatialtypes,
    586         encrypt=encrypt,
    587         sslValidateCertificate=sslValidateCertificate,
    588         sslKeyStore=sslKeyStore,
    589         vectoroutputtype=vectoroutputtype,
    590         **properties)
    591 self.properties = properties
    592 self._pal_check_passed = False

Error: (-10719, "Connect failed (invalid SERVERNODE ':443')")
```

</details>

Import necessary langchain modules along with assignment of the proxy client as gen-ai-hub & chat_llm model initiation as gpt-4o-mini, which can be changed based on model availability in GENAI Hub

```python
from gen_ai_hub.proxy.langchain.openai import ChatOpenAI
from gen_ai_hub.proxy.core.proxy_clients import get_proxy_client

proxy_client = get_proxy_client('gen-ai-hub')
chat_llm = ChatOpenAI(proxy_model_name='gpt-4o-mini', proxy_client=proxy_client, temperature=0.0)
```

```python
db = HanaDB(
    embedding=embedding_model,
    connection=connection,
    table_name="TRAVEL_AND_ENVIRONMENT_POLICY"
    # vector_column_length=1536
)

# # Delete already existing documents from the table
db.delete(filter={})

# # add the loaded document chunks 
db.add_documents(splits)
```

```python
# take a look at the table
hdf = conn.sql(''' SELECT "VEC_TEXT", "VEC_META", TO_NVARCHAR("VEC_VECTOR") AS "VEC_VECTOR" FROM "TRAVEL_AND_ENVIRONMENT_POLICY" ''')
df = hdf.head(10).collect()
df
```

```python
retriever = db.as_retriever()
```


## Step 5: Building the RAG Pipeline

Now that we have stored our document embeddings in HANA Vector Engine, let's build a simple retrieval-augmented generation pipeline using LangChain.

The process:
1. Input a query.
2. Retrieve relevant documents based on the query.
3. Generate a response based on the retrieved content.

```python
from langchain_core.prompts import ChatPromptTemplate
prompt = ChatPromptTemplate.from_template("""Provide answers based on context provided:

<context>
{context}
</context>

Question: {input}""")
```

create document_chain with chat_llm (defined earlier and prompt

retrieval chain using hana db & document chain

```python
from langchain.chains import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain

document_chain = create_stuff_documents_chain(chat_llm, prompt)
retrieval_chain = create_retrieval_chain(retriever, document_chain)
```

invoke the query

```python
response = retrieval_chain.invoke({"input": "Which are the certified environmental and energy management systems that SAP run?"})
print(response["answer"])
```

```python
response = retrieval_chain.invoke({"input": "How much does SAP intend to reduce its carbon emissions for the rest of 2025?"})
print(response["answer"])
```

```python
response = retrieval_chain.invoke({"input": "what are the key environmental objectives to foster a low-carbon, circular future"})
print(response["answer"])
```

```python
response = retrieval_chain.invoke({"input": "What are the reimbursable expenses? Can I attend a conference that falls on a Sunday?"})
print(response["answer"])
```

```python
response = retrieval_chain.invoke({"input": "Can I book a hotel that is not a SAP preferred hotel?"})
print(response["answer"])
```

> 📘 **SAP Help reference – Limitations of RAG**
>
> - [Grounding (SAP AI Core)](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/grounding)
> - [AI Content Security](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/ai-content-security)


### Limitations of RAG

1. **Not Like SQL Queries**: RAG systems don't behave like traditional SQL queries. SQL is deterministic, meaning that each query gives a precise, exact result from structured data. RAG systems, on the other hand, search over unstructured text and return approximate matches. They are probabilistic and can return different results for the same query.

2. **Hallucinations**: RAG systems can generate information that isn't present in the source documents. This is known as "hallucination." For example, a RAG system might generate details that seem plausible but are not supported by the retrieved documents.

### Example: Hallucination in RAG
Below is an example where the RAG system generates a response that contains hallucinated information.

```python
response = retrieval_chain.invoke({"input": "Can you tell something about ISO 9001 mentioned in SAP policy"})
print(response["answer"])
# Note: There is no mention of ISO 9001 in the policies but it does exist otherwise. So lets see if it may result in hallucination.
```

```python
response = retrieval_chain.invoke({"input": "How does ISO 9001 help SAP Achieve net-zero along SAP's value chain in line with a 1.5°C future by 2030"})
print(response["answer"])
# Note: There is no mention of ISO 9001 in the policies but it does exist otherwise. So lets see if it may result in hallucination.
```

```python
response = retrieval_chain.invoke({"input": "Can you tell something about ISO 12345 mentioned in SAP policy"})
print(response["answer"])
# Note: There is no mention of ISO 12345 in the policies and it does not exist as well. So lets see if it may result in hallucination.
```

```python
response = retrieval_chain.invoke({"input": "my son has the minimum age for driving a car in US and i would like to book a mid sized car for my business trip. Assuming I filled the gas, Is there any additional cost for him to be able to drive"})

print(response["answer"])

## Example of a hallucination
# The response is a partial hallucination because the model infers that the employee’s son can drive the rental car, even though the company policy document does not mention or permit this.
```


## Step 6: Best Practices for RAG

To improve the performance of RAG systems, follow these best practices:
- **Improve document quality**: Ensure that the documents you retrieve from are clean and relevant.
- **Tune chunk sizes**: Experiment with chunk sizes to balance retrieval accuracy and efficiency.
- **Reduce hallucinations**: Implement filtering mechanisms to verify the accuracy of generated responses.


Please remember to complete the Knowledge Check _(internal SAP link removed)_ on Success Map Learning, as this is necessary for recording the completion of the course. Additionally, ensure that you finish and submit the **Hands-on Assignment** on the ML Workbench to qualify for the **Credly Badge** for AI Developer Skills. Thank you!
