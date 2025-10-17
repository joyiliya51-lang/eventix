## Overview

Eventix is a fraud-proof smart contract system for event ticketing built on the Stacks blockchain using Clarity. The system prevents ticket fraud, scalping, and counterfeiting by leveraging blockchain technology to create verifiable, non-transferable or controlled-transfer event tickets.

## 🎯 Features

### Core Functionality
- **Event Creation**: Event organizers can create events with customizable parameters
- **Ticket Minting**: Unique NFT tickets with fraud-proof verification
- **Attendance Verification**: Secure check-in system using blockchain verification
- **Revenue Management**: Automatic revenue collection and distribution
- **Refund System**: Transparent refund mechanism for cancelled events

### Fraud Prevention
- **Unique Ticket IDs**: Every ticket has a cryptographically unique identifier
- **Ownership Verification**: Blockchain-based proof of ticket ownership
- **Transfer Controls**: Optional restrictions on ticket transfers to prevent scalping
- **Duplicate Prevention**: Cryptographic prevention of ticket duplication
- **Real-time Verification**: Instant verification at venue entrances

## 🏗️ Architecture

The system consists of two main smart contracts:

### 1. Event Manager Contract (`event-manager.clar`)
- Creates and manages events
- Handles event metadata and configuration
- Manages ticket sales and revenue
- Controls event status (active, sold-out, cancelled)
- Implements refund logic

### 2. Ticket NFT Contract (`ticket-nft.clar`)
- Mints unique NFT tickets for events
- Manages ticket ownership and transfers
- Handles attendance verification
- Implements anti-fraud mechanisms
- Tracks ticket usage status

## 📋 Smart Contract Functions

### Event Manager Functions
- `create-event`: Create a new event with specified parameters
- `purchase-ticket`: Buy tickets for an event
- `cancel-event`: Cancel an event and enable refunds
- `withdraw-revenue`: Withdraw collected revenue (organizer only)
- `get-event-info`: Retrieve event details
- `check-event-status`: Get current event status

### Ticket NFT Functions
- `mint-ticket`: Mint a new ticket NFT
- `verify-ticket`: Verify ticket authenticity and ownership
- `check-in`: Mark ticket as used for event entry
- `transfer-ticket`: Transfer ticket to another user (if allowed)
- `get-ticket-info`: Retrieve ticket details
- `is-ticket-used`: Check if ticket has been used

## 🔒 Security Features

1. **Principal-based Access Control**: Only authorized users can perform sensitive operations
2. **Event State Management**: Proper state transitions prevent invalid operations  
3. **Timestamp Validation**: Events can only be accessed within valid time windows
4. **Ownership Verification**: Cryptographic proof of ticket ownership
5. **Usage Tracking**: Prevents double-spending of tickets
6. **Revenue Protection**: Secure withdrawal mechanisms for event organizers

## 🚀 Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for testing
- Node.js and npm (for running tests)

### Installation
1. Clone the repository
2. Navigate to the project directory
3. Run `clarinet check` to verify contract syntax
4. Run `clarinet test` to execute test suite

### Usage Example

```clarity
;; Create an event
(contract-call? .event-manager create-event
    "Concert 2024"
    "Amazing concert event"
    u1000000  ;; ticket price in micro-STX
    u500      ;; max tickets
    u1735689600  ;; event timestamp
)

;; Purchase a ticket
(contract-call? .event-manager purchase-ticket u1)

;; Verify ticket at venue
(contract-call? .ticket-nft verify-ticket u1 'SP1ABC...)
```

## 🧪 Testing

The project includes comprehensive tests covering:
- Event creation and management
- Ticket purchasing and verification
- Fraud prevention mechanisms
- Edge cases and error conditions
- Access control and permissions

Run tests with:
```bash
clarinet test
```

## 🛠️ Development

### Contract Structure
```
contracts/
├── event-manager.clar    # Main event management logic
└── ticket-nft.clar      # NFT ticket implementation
```

### Key Data Structures
- **Events**: Store event metadata, pricing, and status
- **Tickets**: NFT tokens with event association and usage tracking
- **Revenue**: Track payments and enable secure withdrawals

## 📊 Business Model

### Revenue Streams
1. **Ticket Sales**: Primary revenue from ticket purchases
2. **Service Fees**: Optional platform fees
3. **Premium Features**: Enhanced event management tools

### Cost Benefits
- **Reduced Fraud**: Eliminate counterfeit tickets
- **Lower Processing Fees**: Blockchain-based payments
- **Automated Operations**: Smart contract automation reduces manual work
- **Transparent Accounting**: Immutable financial records

## 🌟 Use Cases

1. **Concerts & Festivals**: Large-scale music events
2. **Sports Events**: Stadium and arena events  
3. **Conferences**: Professional and academic conferences
4. **Theater Shows**: Drama, comedy, and musical performances
5. **Private Events**: Exclusive gatherings and parties

## 🔮 Future Enhancements

- **Dynamic Pricing**: AI-powered ticket pricing
- **Loyalty Programs**: Reward frequent attendees
- **Secondary Market**: Controlled resale marketplace
- **Mobile Integration**: QR code generation and scanning
- **Analytics Dashboard**: Event performance metrics

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines and submit pull requests for any improvements.

## 📞 Support

For questions and support:
- GitHub Issues: Report bugs and request features
- Documentation: Comprehensive guides and API reference
- Community: Join our Discord for discussions

---

Built with ❤️ using Clarity and Stacks blockchain technology.