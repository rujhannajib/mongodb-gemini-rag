# Workshop Prerequisites

Complete these steps before the workshop. You will need a Gemini API key, a MongoDB Atlas M0 cluster, and an Atlas Model API Key for Voyage AI.

## 1. Prepare VS Code and Python

Install [VS Code](https://code.visualstudio.com/) and add the **Python** (`ms-python.python`) and **Jupyter** (`ms-toolsai.jupyter`) extensions. Install Python and `uv` by following the [Python + uv guide](python-uv-setup.md).

## 2. Create a Gemini API key

Sign in to [Google AI Studio](https://aistudio.google.com/app/apikey), choose **Create API key**, and copy the key. The notebook uses the Gemini Developer API through this key.

## 3. Create an Atlas cluster and database user

1. Create or sign in to a [MongoDB Atlas account](https://www.mongodb.com/cloud/atlas/register), then create a project.
2. Create a cluster and select the **M0** free tier. See [Atlas cluster setup](https://www.mongodb.com/docs/atlas/create-connect-deployments/).
3. In **Security > Network Access**, [add your current IP address](https://www.mongodb.com/docs/atlas/security/ip-access-list/).

   > Your IP address can change on the event Wi-Fi. If the connection fails, you can temporarily allow access from anywhere (`0.0.0.0/0`) for the workshop. Delete that entry afterward, and avoid it in real projects.
4. In **Security > Database Access**, use a database user that can read and write to any database. For this workshop, you can use the default admin user that Atlas creates with your cluster, or create a user with the **Read and write to any database** built-in role. See [database access setup](https://www.mongodb.com/docs/atlas/security-add-mongodb-users/).

   > Use this broad permission only for the workshop. In real projects, grant each user the least privilege it needs, such as `readWrite` on a single database.
5. In the cluster's **Connect** menu, choose **Drivers** and copy the Python connection string. Replace the username and password placeholders with the database user's credentials.

URL-encode special characters in the username or password before adding them to the URI.

## 4. Create a Voyage Model API Key in Atlas

In Atlas, open **Model API Keys** under **Services** and create a key linked to the project you created above. Copy the key when Atlas displays it. The Voyage Model API Key is separate from the MongoDB database user's credentials and connection string. See [Voyage Model API Key setup](https://www.mongodb.com/docs/voyageai/management/api-keys/).

Atlas currently lists **200 million free tokens** for `voyage-4-lite`. See the [Embedding and Reranking API pricing](https://www.mongodb.com/docs/voyageai/management/billing/) for current allowances and rates.

## 5. Configure the Python environment and keys

From the repository root, run:

```bash
uv sync
cp .env.example .env
```

On Windows PowerShell, replace the copy command with:

```powershell
Copy-Item .env.example .env
```

Add your values to the `.env` file in the repository root:

```dotenv
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-3.5-flash-lite
VOYAGE_API_KEY=your-atlas-model-api-key
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>/?retryWrites=true&w=majority
```

Keep `.env` on your computer. Do not commit API keys or database credentials.

`GEMINI_MODEL` is optional. The notebook defaults to `gemini-3.5-flash-lite` when this variable is unset. To use a different Gemini model, set `GEMINI_MODEL` to another model name that your API key can access, such as `gemini-3.8-flash`. Model availability changes over time and can differ by account, so if you get a `404 NOT_FOUND` error, choose another model.

## 6. Select the notebook kernel

Open `rag_pipeline.ipynb` in VS Code and select the Python environment at `.venv`. If it does not appear in the kernel list, use **Python: Select Interpreter** in the Command Palette to select that environment, then choose it as the notebook kernel.

You can also launch Jupyter Lab from the repository root:

```bash
uv run jupyter lab
```

## Readiness check

Before the workshop, confirm that:

- The Atlas cluster is running and your current IP address is on the project's network access list.
- The database username and password in `MONGODB_URI` work.
- The `.env` file contains `GEMINI_API_KEY`, `VOYAGE_API_KEY`, and `MONGODB_URI`. `GEMINI_MODEL` is optional.
- `uv sync` completes and VS Code can run a notebook cell with the `.venv` kernel.

## Troubleshooting

### `bad auth : authentication failed`

Atlas reached your cluster, so the network access list is not the problem. The username or password in `MONGODB_URI` does not match the database user. Check that:

- The username matches the entry in **Security > Database Access**, including capitalization.
- The password in the URI is the current password. If unsure, use **Edit > Edit Password** to set a new one with letters and numbers only, then update `.env`.
- The URI has no `<` or `>` placeholder characters, quotation marks, or extra spaces.

### `ServerSelectionTimeoutError` or connection timeout

Your current IP address is probably missing from **Security > Network Access**. Add it, wait for the status to become active, and try again. Your IP address can change when you switch networks.
