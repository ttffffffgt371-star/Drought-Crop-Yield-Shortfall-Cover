# Drought Crop Yield Shortfall Cover

## Overview

The Drought Crop Yield Shortfall Cover is a decentralized parametric insurance system built on the Stacks blockchain using Clarity smart contracts. This innovative solution provides index-based coverage for agricultural yield shortfalls caused by drought conditions, enabling farmers to receive automated payouts based on objective environmental data rather than traditional claim processes.

## Problem Statement

Traditional crop insurance requires lengthy claim processing, manual assessments, and often results in delays that can financially devastate farmers during drought events. This system eliminates bureaucratic friction by automating payouts based on verifiable environmental indices.

## Solution Architecture

The system consists of three interconnected smart contracts that work together to provide comprehensive drought-based crop yield protection:

### 1. Soil Moisture NDVI Oracle
**Contract:** `soil-moisture-ndvi-oracle.clar`

This contract serves as the primary data source for monitoring agricultural health indicators:
- Ingests SMAP (Soil Moisture Active Passive) satellite soil moisture data
- Tracks NDVI (Normalized Difference Vegetation Index) anomalies indicating crop stress
- Maintains historical baseline data for anomaly detection
- Provides authenticated data feeds to the coverage system

**Key Metrics:**
- Soil moisture percentiles
- NDVI deviation from seasonal norms
- Data quality indicators
- Temporal resolution: Weekly updates

### 2. Rainfall Deficit Attestation
**Contract:** `rainfall-deficit-attestation.clar`

This contract validates precipitation conditions using multiple satellite sources:
- Processes CHIRPS (Climate Hazards Group InfraRed Precipitation with Station data)
- Integrates IMERG (Integrated Multi-satellitE Retrievals for GPM) rainfall estimates
- Calculates seasonal precipitation percentiles
- Issues attestations when rainfall deficits exceed critical thresholds

**Key Features:**
- Multi-source data validation
- Percentile-based threshold detection
- Geographic region mapping
- Temporal aggregation (seasonal/monthly)

### 3. Yield Gap Payouts
**Contract:** `yield-gap-payouts.clar`

This contract manages the insurance coverage and automated payout logic:
- Calculates standardized yield gaps using 5-year baseline comparisons
- Determines payout amounts based on severity of environmental stress
- Manages policy registration and premium collection
- Executes automatic payments when trigger conditions are met

**Payout Structure:**
- Linear scaling based on standardized yield deviation
- Maximum coverage limits per policy
- Minimum threshold requirements to prevent micro-claims
- Transparent calculation methodology

## How It Works

### Coverage Enrollment
1. Farmers register their land parcels with geographic coordinates
2. They select coverage levels and pay premiums in STX
3. The system establishes baseline yield expectations

### Monitoring Phase
1. Oracle contracts continuously ingest environmental data
2. Soil moisture, vegetation health, and rainfall metrics are tracked
3. Deviations from normal conditions are recorded on-chain

### Payout Trigger
1. When multiple indicators show drought stress:
   - Soil moisture drops below critical percentiles
   - NDVI shows significant crop stress
   - Rainfall deficits exceed seasonal norms
2. The yield-gap-payouts contract automatically calculates compensation
3. Payments are distributed without requiring claims filing

## Technical Features

### Decentralization
- No central authority required for payout decisions
- All logic executed transparently on-chain
- Oracle data can be verified and audited

### Automation
- Zero manual claim processing
- Instant payouts when conditions are met
- Reduced administrative overhead

### Transparency
- All calculations visible on blockchain
- Historical data immutably recorded
- Policy terms enforced by code

## Benefits

**For Farmers:**
- Fast, automatic payouts during drought emergencies
- No paperwork or claim documentation required
- Predictable coverage terms
- Lower premium costs due to reduced overhead

**For Insurers:**
- Eliminate moral hazard and adverse selection
- Reduced operational costs
- Scalable coverage deployment
- Objective, verifiable risk assessment

**For the Ecosystem:**
- Increased agricultural resilience
- Data-driven risk management
- Financial inclusion for smallholder farmers
- Climate adaptation infrastructure

## Contract Architecture

```
┌─────────────────────────────────────┐
│  Soil Moisture NDVI Oracle          │
│  - SMAP soil moisture data          │
│  - NDVI anomaly tracking            │
└─────────────┬───────────────────────┘
              │
              │ Data Feed
              ▼
┌─────────────────────────────────────┐
│  Rainfall Deficit Attestation       │
│  - CHIRPS/IMERG precipitation       │
│  - Seasonal percentile calculation  │
└─────────────┬───────────────────────┘
              │
              │ Attestations
              ▼
┌─────────────────────────────────────┐
│  Yield Gap Payouts                  │
│  - Policy management                │
│  - Payout calculation               │
│  - Automatic distribution           │
└─────────────────────────────────────┘
```

## Data Sources

- **SMAP:** NASA Soil Moisture Active Passive satellite mission
- **NDVI:** Vegetation health indices from Landsat/MODIS
- **CHIRPS:** Climate Hazards Group precipitation dataset
- **IMERG:** Global Precipitation Measurement mission

## Security Considerations

- Oracle data authentication mechanisms
- Multi-signature requirements for administrative functions
- Circuit breakers for abnormal conditions
- Rate limiting on payout processing

## Development Status

This project implements core parametric insurance functionality for drought-related agricultural risks. The contracts are designed for clarity, security, and ease of verification.

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for testing
- Basic understanding of Clarity smart contracts

### Installation
```bash
# Clone the repository
git clone <repository-url>
cd Drought-Crop-Yield-Shortfall-Cover

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Testing
```bash
# Execute all contract tests
npm test

# Check individual contract
clarinet check contracts/<contract-name>.clar
```

## Future Enhancements

- Multi-peril coverage expansion (flood, hail, frost)
- Integration with decentralized oracle networks (Chainlink, Redstone)
- Advanced ML models for yield prediction
- Geographic expansion to new agricultural regions
- Mobile application for farmer enrollment

## Contributing

Contributions are welcome! Please ensure all contracts pass `clarinet check` and include appropriate test coverage.

## License

MIT License - See LICENSE file for details

## Contact

For questions or collaboration opportunities, please open an issue on GitHub.

---

**Disclaimer:** This is a prototype system for demonstration and development purposes. Real-world deployment requires additional testing, regulatory compliance, and professional auditing.
