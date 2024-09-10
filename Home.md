Welcome to the tt-explorer wiki! The Wiki will serve as a source for documentation, examples, and general knowledge related to the TT-MLIR visualization project. The sidebar will provide navigation to relevant pages. If this is your first time hearing about the project, take a look at Project Architecture for an in-depth introduction to the tool and motivations behind it :)

# Quick Start 
TT-Explorer is made to be as painless as possible, as such the installation on top of the pre-existing [`tt-mlir`](https://github.com/tenstorrent/tt-mlir) project is as minimal as possible.

1. Build `tt-mlir`
2. Run `source env/activate` to be in `tt-mlir` virtualenv for the following steps
3. Install [`tt-adapter`](https://github.com/vprajapati-tt/tt-adapter) using `pip install -e .` in tt-adapter root directory.
4. Install `tt-explorer` using `pip install -e .` in tt-explorer root directory
5. Run `tt-explorer` in terminal to start tt-explorer instance. (Refer to CLI section in API for specifics)
6. Ensure server has started in `tt-explorer` shell instance (check for message below) 
```sh
Starting Model Explorer server at:
http://localhost:8080
```
7. Start a "server-less" `TTExplorer instance in python by following this script:

```py
# Connect TTExplorer object to running instance
explorer = TTExplorer()

# Load SystemDesc for TTRT
explorer.initialize()

# Upload model to server
f = open("test/ttir/matmul.ttir", "r")
model_path = explorer.get_model_path(f)

# Execute model and read through perf trace
results = explorer.execute_model(model_path)

perf_csv = results["perf_trace"]
```