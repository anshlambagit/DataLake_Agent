# FedEx Data Lake Agent

An end-to-end, multi-agent data lake assistant built with **Python, LangChain, LangGraph, Amazon S3, and Tavily**.

Video URL : [Watch the FULL Video](https://youtu.be/8g0LnGTtIBA)

<img src = "Architecture.png" alt="Architecture Diagram" width="600">

The system uses a main routing agent to classify a natural-language request and delegate it to one of three specialized sub-agents:

- **Data Lake Developer Agent** - manages AWS S3 buckets, folders, and files.
- **Insights Analyst Agent** - analyzes data with files with Python and Pandas.
- **Webber Agent** - retrieves and summarizes current information from the web.

```mermaid
flowchart LR
    U[User query] --> R[Router agent]
    R -->|datalake| D[Data Lake Developer]
    R -->|analyst| I[Insights Analyst]
    R -->|web| W[Webber]
    D --> AWS[(Amazon S3)]
    I --> Local[(uploads directory)]
    W --> Tavily[Tavily Search]
    D --> O[Response]
    I --> O
    W --> O
```

---

## Architecture

```text
FedEx_DataLake_Agent/
├── agents/
│   ├── main_agent.py             # Router and top-level LangGraph
│   ├── datalakedev_agent.py      # AWS S3 operations and tools
│   ├── insightsanalyst_agent.py  # Python/Pandas analysis tools
│   └── webber_agent.py           # Web search tools
├── models/
│   └── agent_schemas.py          # Pydantic/LangGraph state models
├── utils/
│   ├── llm_utils.py              # MiniMax/OpenAI-compatible LLM setup
│   ├── web_utils.py              # Tavily web search helper
│   ├── datalakeutils.py          # Storage abstract interface
│   └── awsdatalake.py            # AWS S3 implementation
├── data/
│   ├── orders.csv
│   ├── products.csv
│   ├── stores.csv
│   └── downloads/                # Download destination examples
├── uploads/
│   ├── products.csv
│   └── stores.csv
├── Logs/
│   └── *.png                     # Generated agent graph images
├── pyproject.toml
└── uv.lock
```
---

## Features

### Main routing agent

- Accepts a natural-language request.
- Uses an LLM to classify the request as `datalake`, `analyst`, or `web`.
- Invokes only the relevant sub-agent.
- Preserves the LangGraph message state and returns the sub-agent result.

### Data Lake Developer Agent

The AWS S3 sub-agent can:

- Create and list buckets
- Upload and download files
- Copy or move objects
- Permanently delete files
- Create logical folders using S3 object prefixes
- List files recursively or within a prefix
- Check whether an object exists
- Retrieve S3 object metadata
- Protect existing destinations unless `overwrite=True`

Object keys are normalized to prevent path traversal and accidental use of empty or parent-directory paths.

### Insights Analyst Agent

The analyst sub-agent can execute Python code to:

- Read CSV files from the `uploads/` directory
- Analyze data with Pandas
- Calculate totals, averages, counts, and distributions
- Filter, sort, and group records
- Generate printed analysis or computed expressions

### Webber Agent

The web sub-agent uses the Tavily Search API to fetch current search results for questions such as recent news, market updates, or public facts.

---



## Technology Stack

| Area | Technology |
|---|---|
| Language | Python 3.12+ |
| Agent orchestration | LangGraph |
| LLM tool integration | LangChain |
| LLM provider | MiniMax via an OpenAI-compatible API |
| Data analysis | Pandas |
| Data lake | Amazon S3 through boto3 |
| Web search | Tavily |
| Configuration | python-dotenv |
| Data models | Pydantic |
| Environment/package management | uv |

---

## Prerequisites

- Python 
- [uv](https://docs.astral.sh/uv/) or pip
- An AWS account and S3 permissions
- AWS access credentials
- A MiniMax API key
- A Tavily API key

For AWS operations, the identity associated with your credentials needs the required S3 actions, for example:

- `s3:CreateBucket`
- `s3:ListAllMyBuckets`
- `s3:ListBucket`
- `s3:GetObject`
- `s3:PutObject`
- `s3:DeleteObject`

Use least-privilege IAM permissions and avoid real write/delete operations during initial testing.

---

## Installation

Clone the repository and enter the project directory:

```powershell
git clone <repository-url>
cd FedEx_DataLake_Agent
```

### Option 1: uv

```powershell
uv sync
```

Run commands through the project environment:

```powershell
uv run python -m agents.main_agent
```

### Option 2: virtual environment and pip

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -e .
python -m agents.main_agent
```

---

## Environment Configuration

Create a `.env` file in the project root:

```dotenv
MINIMAX_API_KEY=your_minimax_api_key
TAVILY_API_KEY=your_tavily_api_key

AWS_ACCESS_KEY=your_aws_access_key
AWS_SECRET_KEY=your_aws_secret_key
AWS_REGION=us-east-1
```

| Variable | Required by | Purpose |
|---|---|---|
| `MINIMAX_API_KEY` | All agents | Connects the LangChain model to MiniMax |
| `TAVILY_API_KEY` | Webber Agent | Sends web search requests |
| `AWS_ACCESS_KEY` | Data Lake Agent | AWS authentication |
| `AWS_SECRET_KEY` | Data Lake Agent | AWS authentication |
| `AWS_REGION` | Data Lake Agent | AWS S3 region |

Keep `.env` out of source control. The repository currently does not ignore `.env` explicitly, so add it to `.gitignore` or configure a secret manager before storing real credentials.

---

## Running the Project

### Interactive main agent

```powershell
uv run python -m agents.main_agent
```

Example prompt:

```text
Enter your query: Upload data/products.csv to the anshagentbucket bucket under raw/products.csv
```

The router sends the request to the Data Lake Developer Agent. Responses are printed to the terminal and can be persisted to `main_agent_response.txt` when using the module's `__main__` block.

### Run an individual sub-agent

```powershell
uv run python -m agents.datalakedev_agent
uv run python -m agents.insightsanalyst_agent
uv run python -m agents.webber_agent
```

Each file contains an example query and can generate a Mermaid graph image.

### Example prompts

**Data lake**

```text
List all buckets.
Create the folder raw/ in the anshagentbucket bucket.
Upload data/stores.csv to anshagentbucket at raw/stores.csv.
Download raw/stores.csv from anshagentbucket to data/downloads/stores.csv.
Copy raw/stores.csv to archive/stores.csv without overwriting an existing file.
Move raw/products.csv to processed/products.csv.
Delete processed/old-products.csv from anshagentbucket.
List the files under raw/ in anshagentbucket.
Get metadata for raw/products.csv in anshagentbucket.
```

**Analysis**

Place a CSV under `uploads/` and ask:

```text
Analyze uploads/products.csv and tell me how many products exist in each category.
Calculate the average value of each numeric column in uploads/stores.csv.
Show the first 10 rows and summarize missing values in uploads/products.csv.
```

**Web search**

```text
What is the latest news about NVIDIA?
Find recent updates about FedEx logistics technology.
Summarize current developments in cloud data lakes.
```

---

## Data Lake Operations

The `AWSDataLake` class implements the shared `DataLakeStorage` interface. Local paths are resolved relative to the project root.

| Operation | Example arguments |
|---|---|
| Upload | `local_path="data/products.csv"`, `bucket="anshagentbucket"`, `destination_path="raw/products.csv"` |
| Download | `bucket="anshagentbucket"`, `source_path="raw/products.csv"`, `local_path="data/downloads/products.csv"` |
| Copy | `source_bucket="..."`, `source_path="raw/products.csv"`, `destination_bucket="..."`, `destination_path="archive/products.csv"` |
| Move | Uses copy followed by delete from the source key |
| Delete | `bucket="anshagentbucket"`, `path="raw/old.csv"` |
| List | `bucket="anshagentbucket"`, `path="raw/"`, `recursive=True` |
| Create folder | S3 creates an object key ending in `/`, such as `raw/` |
| Metadata | `bucket="anshagentbucket"`, `path="raw/products.csv"` |

S3 has no physical folders. Folder operations are modeled with key prefixes ending in `/`.

Overwrite behavior defaults to `False` for uploads and copy/move operations. Set `overwrite=True` only when replacing an existing object is intentional.

---

## Safety and Limitations

This project is a working agent prototype, not a production sandbox.

- The analyst agent executes generated Python code locally. Run it only with trusted prompts and in a controlled environment.
- The Data Lake Agent can perform permanent deletes.
- The agent's router is prompt-based and may misclassify ambiguous requests.
- AWS and Tavily credentials must be kept private.
- AWS bucket names must be globally unique.
- S3 operations depend on network availability and IAM permissions.
- The currently configured model is MiniMax `MiniMax-M4` through `https://api.minimax.io/v1`.
- The project has no automated test suite yet.

For development, prefer a disposable S3 bucket and a dedicated AWS account or IAM role.

---

## Troubleshooting

### `MINIMAX_API_KEY` is missing or requests fail

- Confirm that `.env` is in the project root.
- Verify that `MINIMAX_API_KEY` is set.
- Confirm that the key has access to model `MiniMax-M4`.
- Re-run `uv sync` after dependency changes.

### Tavily search fails

- Confirm `TAVILY_API_KEY` is set.
- Check API usage or billing limits.
- Test the web helper directly:

```powershell
uv run python -m utils.web_utils
```

### AWS operations fail

- Verify `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, and `AWS_REGION`.
- Confirm the IAM principal has the required S3 permissions.
- Verify that the bucket exists and belongs to an accessible account.
- Check that bucket and key names do not contain unsupported characters.
- Set an overwrite value deliberately when a destination already exists.

### A CSV is not found

Use a path relative to the project root, such as:

```text
uploads/products.csv
```

The analyst prompt looks for data in the `uploads/` directory, so keep sample CSV files there unless the generated code is given an explicit project-relative path.

### The wrong sub-agent is selected

The router receives a prompt containing the full incoming message history. Make the request explicit, especially for mixed-purpose queries:

```text
Use the data lake agent to upload data/products.csv to raw/products.csv.
Use the analyst agent to analyze uploads/products.csv.
Use the web agent to search for recent NVIDIA news.
```

---

## Extending the Project

To add a new sub-agent:

1. Create a Pydantic state model in `models/agent_schemas.py`.
2. Add LangChain tools and a LangGraph graph in `agents/`.
3. Add a routing label to `route_node`.
4. Add a node function and conditional edge in `agents/main_agent.py`.
5. Add an example prompt and generated graph documentation.

To replace the configured LLM, update `utils/llm_utils.py`. To replace AWS with another storage provider, extend `DataLakeStorage` and implement the interface in a new backend.

---

## License

Add a license file describing the terms under which this project may be used, modified, and distributed.