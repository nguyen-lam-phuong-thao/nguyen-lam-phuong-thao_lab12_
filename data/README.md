# Data Flow

Thu muc `data/` duoc chia thanh 3 nhom:

- File input:
  - `cafes.jsonl`
- File sinh ra tu pipeline:
  - `cafes.json`
- Runtime log:
  - `feedback.jsonl`

Quy trinh dung:

1. `python scripts/supabase_cafes.py`
2. `python scripts/preprocess_cafes.py`
3. `python scripts/validate_data.py`

`tests/fixtures/` moi la noi chua sample data cho test. Khong dung sample runtime data trong `data/`.
