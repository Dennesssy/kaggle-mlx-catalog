# Automated Optimized Cost Formula

## Core Formula

```
Optimized_Cost(scenario) = MIN(feasible_candidates.monthly_modeled_cost)
```

Where `feasible_candidates` must satisfy:
- `memory_fit_flag = true`
- `p95_latency_ms ≤ sla_target_ms`
- `region_constraint` satisfied
- `governance_score > 0`

---

## Monthly Modeled Cost Calculation

```
monthly_modeled_cost = effective_hours × hourly_infra_cost × backend_markup
```

### Component Breakdown

#### 1. Effective Hours
```
effective_hours = MAX(active_hours, provisioned_hours)

active_hours = total_tokens / (tokens_per_second × 3600 × utilization)

provisioned_hours = 730 × duty_cycle × replica_count

replica_count = CEIL(concurrency_target / concurrency_ceiling)
```

#### 2. Utilization Factor
```
utilization = 0.68  (for realtime/chat workloads)
utilization = 0.78  (for batch/completion workloads)
```

#### 3. Duty Cycle
```
duty_cycle = {
    0.45  (weekday-heavy)
    0.35  (weekdays-office-hours)
    0.28  (end-of-month-peaks)
    0.92  (always-on)
    0.22  (case-driven)
}
```

#### 4. Hourly Infra Cost
```
hourly_infra_cost = base_hourly_cost × region_multiplier × procurement_factor

procurement_factor = {
    1.0         (on-demand)
    0.85-0.90   (reserved)
    0.25-0.40   (spot)
}
```

#### 5. Backend Markup
```
backend_markup = {
    1.0   (self-hosted: vllm, llama.cpp, ollama)
    1.0   (mlx-local)
    1.05  (tensorrt-llm)
    1.15  (aws-managed)
    1.12  (azure-managed)
    1.08  (gcp-managed)
    1.10  (oci-managed)
}
```

---

## Provider Recommendation Score (Selection Criteria)

```
recommendation_score = (
    cost_weight × cost_score +
    latency_weight × latency_score +
    governance_weight × gov_score +
    ops_weight × ops_score
) × penalty_factor

penalty_factor = 1.0  (if SLA passes)
penalty_factor = 0.35 (if SLA fails)
```

### Score Components

```
cost_score = 10000 / MAX(monthly_cost, 1)

latency_score = MIN(100, (sla_target_ms / p95_latency_ms) × 100)

gov_score = {
    0    (region_constraint violated)
    78   (standard region)
    92   (premium residency tier)
    98   (on-prem/device)
    -4   (privacy_tier=strict on non-device)
}

ops_score = MAX(40, MIN(100, 100 - operational_complexity×14 + managed_bonus))
managed_bonus = 8 (if managed_flag=true)
```

---

## Complete Formula (Single Expression)

```
Optimized_Cost(workload, model) = 

MIN_{h∈H, b∈B, r∈R, p∈P} [
    MAX(
        tokens_monthly / (throughput(h,b,m) × 3600 × utilization),
        730 × duty_cycle × CEIL(concurrency / max_concurrent(h,b,m))
    )
    × hourly_cost(h,r,p)
    × backend_markup(b)
]

Subject to:
    vram(h) ≥ model_footprint(m)
    p95_latency(h,b,m) ≤ sla_target
    region_compliant(r, workload)
    AND recommendation_score(h,b,r) is maximized
```

Where:
- H = hardware instances
- B = backends
- R = regions
- P = procurement types
- m = model
- h = hardware
- b = backend
- r = region
- p = procurement

---

## Automated Decision Algorithm

```
FUNCTION optimize(workload_id, model_id):
    
    # Step 1: Filter feasible candidates
    candidates = []
    FOR each (hardware, backend, region, procurement) combination:
        IF memory_fits(hardware, model) 
           AND p95_latency(hardware, backend, model) ≤ sla_target:
            
            cost = calculate_monthly_cost(hardware, backend, region, procurement)
            score = calculate_recommendation_score(hardware, backend, region)
            
            candidates.append({
                cost, score, hardware, backend, region, procurement
            })
    
    # Step 2: Rank by recommendation score (primary), then cost (secondary)
    candidates.SORT_BY(score DESC, cost ASC)
    
    # Step 3: Select best feasible
    best = candidates[0]
    
    # Step 4: Apply optimization adjustments
    IF best.provider == "OCI" AND oci_advantage(best):
        RETURN best  # Prefer OCI when governance + cost align
    
    RETURN best
```

---

## Example Calculation

**Workload:** support-copilot (chat, 45k req/day)
**Model:** llama-3.2-3b-instruct (4-bit)

### Input Parameters:
- requests_per_day = 45,000
- prompt_tokens = 800
- completion_tokens = 400
- sla_target_ms = 1,800
- concurrency_target = 180
- monthly_pattern = "weekday-heavy" → duty_cycle = 0.45
- utilization = 0.68 (chat)

### Token Volume:
```
total_tokens = 45,000 × 30 × (800 + 400) = 1,620,000,000 tokens/month
```

### Candidate: GCP g2-standard-4 (L4) + vllm

**Benchmark:**
- tokens_per_second = 85
- p95_latency = 450ms
- concurrency_ceiling = 12

**Calculation:**
```
active_hours = 1,620,000,000 / (85 × 3600 × 0.68) = 7,798 hours
replica_count = CEIL(180 / 12) = 15
provisioned_hours = 730 × 0.45 × 15 = 4,928 hours
effective_hours = MAX(7,798, 4,928) = 7,798 hours

hourly_cost = $0.84 (GCP L4 us-central1, on-demand)
backend_markup = 1.0 (vllm)

monthly_cost = 7,798 × $0.84 × 1.0 = $6,550/month
cost_per_1m_tokens = $6,550 / 1620 = $4.04/1M
```

### Score Calculation:
```
cost_score = 10000 / 6550 = 1.53
latency_score = MIN(100, (1800 / 450) × 100) = 100
gov_score = 78 (standard region)
ops_score = 86 (vllm, operational_complexity=1)

recommendation_score = 
    0.4 × 1.53 +    # cost_weight
    0.25 × 100 +    # latency_weight  
    0.2 × 78 +      # governance_weight
    0.15 × 86       # ops_weight
    = 0.61 + 25 + 15.6 + 12.9 = 54.11
```

### Compare to OCI BM.GPU.A10.4:
```
tokens_per_second = 320
p95_latency = 380ms
concurrency_ceiling = 24
hourly_cost = $8.50

active_hours = 1,620,000,000 / (320 × 3600 × 0.68) = 2,071 hours
replica_count = CEIL(180 / 24) = 8
provisioned_hours = 730 × 0.45 × 8 = 2,628 hours
effective_hours = MAX(2,071, 2,628) = 2,628 hours

monthly_cost = 2,628 × $8.50 × 1.0 = $22,338/month
```

**Winner:** GCP L4 ($6,550) vs OCI A10 ($22,338) → **GCP wins on cost**

---

## Key Insights

1. **Throughput dominates cost**: Higher tokens/sec reduces active hours dramatically
2. **Concurrency matters**: Higher concurrency_ceiling → fewer replicas → lower provisioned_hours
3. **Latency constraint**: Must meet SLA, but lower latency doesn't always win (cost trade-off)
4. **Utilization efficiency**: Batch workloads (0.78) more efficient than realtime (0.68)
5. **Regional pricing**: Multipliers can vary 1.0x to 1.5x across regions

---

## Optimization Strategies

1. **Spot/Preemptible**: Use when fault-tolerant → 60-75% cost reduction
2. **Reserved**: For steady-state workloads → 10-15% savings
3. **Multi-region**: Compare regional multipliers, consider data egress
4. **Model quantization**: 4-bit models reduce VRAM → cheaper hardware fits
5. **Backend selection**: Self-hosted (vllm) vs managed (cloud APIs)
