
---

#  Cache API Full Test Suite (curl)

```bash
# set base url for all calls
export BASE="http://127.0.0.1:8000"
set -euo pipefail

echo "=== 0) health & metrics baseline ==="
curl -s "$BASE/health" | jq
curl -s "$BASE/metrics" | grep -E "cache_hits_total|cache_misses_total" || true

echo "=== 1) clear all keys ==="
curl -s -X DELETE "$BASE/cache/keys" | jq

echo "=== 2) get config ==="
curl -s "$BASE/cache/config" | jq

echo "=== 3) set config (enabled=true, ttl=600, threshold=0.75) ==="
curl -s -X POST "$BASE/cache/config" \
  -H 'Content-Type: application/json' \
  -d '{"enabled":true,"ttl":600,"similarity_threshold":0.75}' | jq

echo "=== 4) verify config ==="
curl -s "$BASE/cache/config" | jq

echo "=== 5) warm embed_only ==="
curl -s -X POST "$BASE/cache/warm" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"sessE","prompts":["embed only prompt"],"mode":"embed_only"}' | jq

echo "=== 6) warm full ==="
curl -s -X POST "$BASE/cache/warm" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"sessW","prompts":["What is a transformer model in NLP?"],"mode":"full"}' | jq

echo "=== 7) process fresh (expect fresh) ==="
curl -s -X POST "$BASE/process_prompt" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"sessF","message":"Brand new unseen question"}' | jq

echo "=== 8) exact hit (expect cached) ==="
curl -s -X POST "$BASE/process_prompt" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"sessF","message":"Brand new unseen question"}' | jq

echo "=== 9) semantic hit (similar to warmed) ==="
curl -s -X POST "$BASE/process_prompt" \
  -H 'Content-Type: application/json' \
  -d '{"session_id":"sessW","message":"Explain transformers used for NLP tasks."}' | jq

echo "=== 10) list keys with pagination ==="
curl -s "$BASE/cache/keys?page=1&page_size=5" | jq
curl -s "$BASE/cache/keys?page=2&page_size=5" | jq

echo "=== 11) export (legacy json) ==="
curl -s "$BASE/cache/export/json" | jq

echo "=== 12) export (rich json) ==="
curl -s "$BASE/cache/export/full" | jq

echo "=== 13) export (csv) ==="
curl -s -o cache_full.csv "$BASE/cache/export/full.csv"
echo "saved -> cache_full.csv"

echo "=== 14) audit views (filter via jq) ==="
curl -s "$BASE/cache/export/full" | jq '[ .[] | {session_id, prompt, response, source, created_at, last_accessed} ]'
curl -s "$BASE/cache/export/full" | jq '[ .[] | select(.session_id=="sessW") ]'

echo "=== 15) metrics after hits ==="
curl -s "$BASE/metrics" | grep -E "cache_hits_total|cache_misses_total" || true

echo "=== 16) strict threshold (0.99) => semantic miss ==="
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"similarity_threshold":0.99}' | jq
curl -s -X POST "$BASE/process_prompt" -H 'Content-Type: application/json' \
  -d '{"session_id":"sessW","message":"Explain transformers used for NLP tasks."}' | jq

echo "=== 17) lenient threshold (0.70) => semantic hit ==="
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"similarity_threshold":0.70}' | jq
curl -s -X POST "$BASE/process_prompt" -H 'Content-Type: application/json' \
  -d '{"session_id":"sessW","message":"Explain transformers used for NLP tasks."}' | jq

echo "=== 18) ttl demo (ttl=3s; key expires) ==="
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"ttl":3}' | jq
curl -s -X POST "$BASE/cache/warm" -H 'Content-Type: application/json' \
  -d '{"session_id":"ttltest","prompts":["short ttl key"],"mode":"full"}' | jq
sleep 4
curl -s "$BASE/cache/keys?page=1&page_size=1000" | jq '.keys | map(select(.key|contains("ttltest")))'

echo "=== 19) restore ttl=600 ==="
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"ttl":600}' | jq

echo "=== 20) disable cache => fresh both times ==="
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"enabled":false}' | jq
curl -s -X POST "$BASE/process_prompt" -H 'Content-Type: application/json' \
  -d '{"session_id":"sessD","message":"Cache should be disabled now"}' | jq
curl -s -X POST "$BASE/process_prompt" -H 'Content-Type: application/json' \
  -d '{"session_id":"sessD","message":"Cache should be disabled now"}' | jq

echo "=== 21) re-enable cache ==="
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"enabled":true}' | jq

echo "=== 22) error cases ==="
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"ttl":0}' | jq
curl -s -X POST "$BASE/cache/config" -H 'Content-Type: application/json' -d '{"similarity_threshold":1.5}' | jq
curl -s -X POST "$BASE/process_prompt" -H 'Content-Type: application/json' -d '{"session_id":"err1"}' | jq

echo "=== 23) final metrics ==="
curl -s "$BASE/metrics" | grep -E "cache_hits_total|cache_misses_total" || true

echo "=== DONE ==="
```

---

#  Reference Commands

* **get config**

  ```bash
  curl -s $BASE/cache/config | jq
  ```

* **set config**

  ```bash
  curl -s -X POST $BASE/cache/config \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"ttl":600,"similarity_threshold":0.8}' | jq
  ```

* **warm prompts**

  ```bash
  curl -s -X POST $BASE/cache/warm \
    -H 'Content-Type: application/json' \
    -d '{"session_id":"s1","prompts":["q1","q2"],"mode":"full"}' | jq
  ```

* **process prompt**

  ```bash
  curl -s -X POST $BASE/process_prompt \
    -H 'Content-Type: application/json' \
    -d '{"session_id":"s1","message":"your question"}' | jq
  ```

* **list keys (paginated)**

  ```bash
  curl -s "$BASE/cache/keys?page=1&page_size=100" | jq
  ```

* **export rich json**

  ```bash
  curl -s $BASE/cache/export/full | jq
  ```

* **export rich csv**

  ```bash
  curl -s -o cache_full.csv $BASE/cache/export/full.csv
  ```

* **clear all keys**

  ```bash
  curl -s -X DELETE $BASE/cache/keys | jq
  ```

---


