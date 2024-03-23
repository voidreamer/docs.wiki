requirements.txt:
```
fastapi
uvicorn
```

main.py:
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class BudgetEntry(BaseModel):
    id: int
    category: str
    amount: float
    description: str

budget_entries = []

@app.get("/")
def read_root():
    return {"message": "Welcome to the Budget App!"}

@app.post("/entries")
def create_entry(entry: BudgetEntry):
    budget_entries.append(entry)
    return entry

@app.get("/entries")
def read_entries():
    return budget_entries

@app.get("/entries/{entry_id}")
def read_entry(entry_id: int):
    for entry in budget_entries:
        if entry.id == entry_id:
            return entry
    raise HTTPException(status_code=404, detail="Entry not found")
```

Dockerfile:
```
FROM python:3.9

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]
```

build docker container:

```
docker build -t budget-app .
docker run -d --name budget-container -p 8000:80 budget-app
```