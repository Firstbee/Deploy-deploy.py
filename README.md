import json
worker = "0xYOUR_WORKER_ADDRESS"
brief = "Write an 800-word explainer on GenLayer consensus for developers."
rubric = json.dumps(["Explains Optimistic Democracy correctly",
 "Explains Equivalence Principle with example","Under 1000 words","No major factual errors"])
print(worker, brief, rubric)
# Deploy in GenLayer Studio: studio.genlayer.com
# Paste semantic_escrow.py, enter worker, brief, rubric above
