# TT-Explorer

The following is a listed reference for the API in using TT-Explorer, check the TT-Adapter API reference below.

# `TTExplorer`
## Overview
The `TTExplorer` class is responsible for interacting with the model_explorer server, including uploading models, initializing settings, and executing models.

## Initialization
### **`__init__(self, port=8080, url="http://localhost", server=False, config=None)`** 
Initializes the TTExplorer instance.

- Parameters:
  - `port (int)`: The port number for the model_explorer server. Default is 8080.
  - `url (str)`: The base URL for the model_explorer server. Default is `"http://localhost"`.
  - `server (bool)`: Flag to indicate if the server should be created. If this is set to true, ensure an environment where the `ttrt` and `ttmlir` python bindings is used. Default is False.
  - `config (dict)`: Configuration for the model_explorer server. Default is None.

## Methods
### `get_model_path(self, file) -> str`
Uploads a model file to the model_explorer server and returns the temporary path provided by the server.
- Parameters:
  - `file (file-like object)`: The model file to be uploaded.
- Returns:
  - `str`: The temporary path of the uploaded model file.

### **`initialize(self, settings={})`**
Initializes the server-side `TT-Explorer` by assigning a System Descriptor for future operations, **needed** to execute models.

- Parameters:
  - `settings (dict)`: Settings for initialization, currently none. Default is an empty dictionary.
- Returns:
  - `dict`: dict with `system_desc_path` key pointing to server-path to System Descriptor

### **`execute_model(self, model_path: str, settings={})`**
Executes a model on the model_explorer server with the provided settings.

- Parameters:
  - `model_path (str)`: Server path to `ttir` module to be executed, ensure that module has been uploaded first.
  - `settings (dict)`: Settings for execution. Default is an empty dictionary.
    - `"ttir_to_ttnn_options": List[str]` Pipeline options to be fed into `ttir-to-ttnn-backend-pipeline`'s String Parser
    - `"artifact_dir": str(Path)` A valid Server-Path to store artifacts from execution, if this flag is set then artifacts are not automatically deleted after execution is complete.
- Returns:
  - `dict`: Relevant emitted files from Execution
    - `"log_file": str`: Log-File from `ttrt perf` call
    - `"stdout": str`: STDOUT from `ttrt perf` call, utf-8 decoded.
    - `"perf_trace": str`: CSV Performance Trace from module run.

## Example Usage

```py
# Initialize TTExplorer
explorer = TTExplorer(server=True)
# Explorer instance now running on thread on http://localhost:8080
# Make sure you wait until the thread has started the Flask server, you can check by viewing STDOUT.

# Upload a model file
file = open('my-module.mlir', 'r')
model_path = explorer.get_model_path(file)
# Since local==server, the model_path is moved to a tempfile on the same machine

# Initialize the SystemDesc on Machine for execution purposes
explorer.initialize()

# Execute the model, store artifacts permanently in home directory.
resp = explorer.execute_model(model_path, settings={'artifact_dir': '/home/<user>/ttrt-artifacts'})

csv = resp['perf_trace'] # Do with the CSV trace as you would like to view the performance results!
```

# TT-Adapter
The following is a reference for the "REST" API provided by TT-Adapter.