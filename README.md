# Quantum Random Oracle

**Quantum Bridge Labs** - True quantum random number generation from OriginQ Wukong 72Q hardware

## Overview

The Quantum Random Oracle provides cryptographically secure random numbers generated using quantum mechanics. It leverages the OriginQ Wukong 72-qubit quantum computer to create true quantum entropy through Hadamard gate measurements.

## How It Works

1. **Quantum Circuit**: Apply Hadamard gates to all 72 qubits on the Wukong processor
2. **Measurement**: Measure all qubits simultaneously across 1000 shots
3. **Extraction**: Extract raw quantum bits from measurement results
4. **Caching**: Maintain a pool of ~72,000 quantum random bits for fast access
5. **Distribution**: Convert raw bits to requested formats (bytes, integers, UUIDs, etc.)

## Installation

1. Ensure Python 3.10+ is installed
2. Install PyQPanda: `pip install pyqpanda`
3. Set up OriginQ API key in `~/.openclaw/.originq_env`:
   ```
   ORIGINQ_API_KEY=your_api_key_here
   ```
4. Run the server: `python server.py`

## API Endpoints

### Random Bytes
```
GET /api/v1/random/bytes?n=32
```
Returns `n` random bytes as hex string (max 1024 bytes)

**Example Response:**
```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440000",
  "bytes": "a1b2c3d4e5f6...",
  "length": 32
}
```

### Random Integer
```
GET /api/v1/random/int?min=0&max=100
```
Returns random integer in specified range

**Example Response:**
```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440001",
  "value": 42,
  "min": 0,
  "max": 100
}
```

### Random UUID
```
GET /api/v1/random/uuid
```
Returns quantum-generated UUID v4

**Example Response:**
```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440002",
  "uuid": "123e4567-e89b-12d3-a456-426614174000"
}
```

### Quantum Coin Flip
```
GET /api/v1/random/coin
```
Returns quantum coin flip result

**Example Response:**
```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440003",
  "result": "heads"
}
```

### Quantum Dice Roll
```
GET /api/v1/random/dice?sides=6&count=1
```
Returns quantum dice roll(s)

**Example Response:**
```json
{
  "request_id": "550e8400-e29b-41d4-a716-446655440004",
  "rolls": [4],
  "sides": 6,
  "total": 4
}
```

### Entropy Proof
```
GET /api/v1/random/proof/{request_id}
```
Returns verification proof for entropy source

### Health Check
```
GET /health
```
Returns system status and quantum backend information

## Technical Details

- **Port**: 3811 (bound to 127.0.0.1 only)
- **Backend**: OriginQ Wukong 72Q quantum computer
- **Fallback**: Classical CSPRNG when quantum hardware unavailable
- **Cache**: Maintains minimum 10,000 random bits
- **Batch Size**: 72 qubits × 1000 shots = ~72,000 bits per quantum call
- **Dependencies**: PyQPanda + Python standard library only

## Security Notes

- All random numbers are generated from quantum mechanical processes
- Fallback to cryptographically secure classical random when quantum unavailable
- No personal information collected or stored
- All endpoints return unique request IDs for audit trails

## Usage Examples

```bash
# Get 16 random bytes
curl "http://127.0.0.1:3811/api/v1/random/bytes?n=16"

# Roll a 20-sided die
curl "http://127.0.0.1:3811/api/v1/random/dice?sides=20"

# Generate random number between 1-100
curl "http://127.0.0.1:3811/api/v1/random/int?min=1&max=100"

# Flip a quantum coin
curl "http://127.0.0.1:3811/api/v1/random/coin"

# Check system health
curl "http://127.0.0.1:3811/health"
```

## License

Quantum Bridge Labs - Research and development tool for quantum random number generation.

---

For support or questions about quantum entropy generation, contact Quantum Bridge Labs.