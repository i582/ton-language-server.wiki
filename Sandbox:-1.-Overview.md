The TON VS Code Sandbox is a graphical interface for working with the local TON blockchain sandbox, designed
specifically for smart contracts written in the Tolk programming language. Conceptually similar to the Remix IDE for
Ethereum, this VS Code extension provides a complete development environment that runs entirely locally within your
editor, requiring no internet connection.

<img width="1496" height="902" alt="Screenshot 2025-10-03 at 12 59 31" src="https://github.com/user-attachments/assets/3e14a6be-37fb-4698-90f2-630f46a21db7" />


The Sandbox simplifies essential blockchain development tasks including contract deployment, message sending, and get
method execution.

The Sandbox interface consists of two main sections:

- The **Control Panel** combines three integrated views for managing contracts and performing blockchain operations.
- The **Transaction Details** section provides a visual tree representation of transaction chains with detailed
information about each execution stage.

## Control Panel

The Control Panel consists of three integrated views that work together to provide comprehensive contract management and
blockchain interaction capabilities.

### Contracts & Actions View

The primary view displays deployed contracts, message templates, and available actions:

<img width="379" height="318" alt="Screenshot 2025-10-03 at 13 33 59" src="https://github.com/user-attachments/assets/7483021e-aa53-4ab2-ac6a-2f0def30a464" />


This view also provides server controls (start/stop), connection status monitoring, and the ability to manage created
message templates.

### Actions View

The Actions view provides interactive panels for executing blockchain operations and viewing contract details:

| <img width="379" height="550" alt="Screenshot 2025-10-03 at 13 32 12" src="https://github.com/user-attachments/assets/bb7302cc-1955-457d-abd7-069aa4b26699" /> |  <img width="379" height="338" alt="Screenshot 2025-10-03 at 13 31 13" src="https://github.com/user-attachments/assets/68fa99c1-2351-4908-8efc-cd8e5024349f" /> |  <img width="379" height="550" alt="Screenshot 2025-10-03 at 13 32 41" src="https://github.com/user-attachments/assets/30c8e72b-15a5-4f8c-89b7-a916adb47041" /> |
|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|

This view enables contract deployment, message sending, get method execution, and inspection of the current contract
state.

#### Contract Deployment

Contract deployment enables quick deployment of the currently active contract in your editor to the local sandbox. The
extension automatically recognizes storage fields and prompts you to populate them before deployment. When multiple
storage structures are detected, a dropdown selector appears at the top to choose the appropriate one.

> **Note:** The extension expects storage structures to be named with "Storage" in their identifier.

If a contract with the same name already exists, the extension will offer to redeploy it, automatically removing the
previous instance. This streamlined approach simplifies development by eliminating the need to manually manage multiple
contract versions during iterative changes.

#### Contract Information

The Contract Information panel provides comprehensive contract management capabilities. You can rename contracts, copy
their base64-encoded addresses, access the contract source code, and remove deployed instance.

The storage details section offers complete information about each storage field, including its size, encoded
representation, and estimated annual storage costs.

#### Send Message

The message sending interface enables sending of both internal and external messages to any deployed contract. TON's
asynchronous messaging model means all contract interactions happen through messages rather than direct function calls.

**Internal Messages**: Can be sent from the treasury account (simulating user wallets) or between any deployed
contracts.

**External Messages**: Sent from outside the blockchain (simulating off-chain actors like users or oracles).

The extension automatically recognizes message structures and their fields, eliminating the need for manual cell
assembly. Dedicated input fields provide an intuitive interface for data entry.

#### Call Get Method

The get method interface allows execution of read-only contract methods and retrieval of their return values. The
extension automatically discovers available get methods for the selected contract and presents only valid options for
execution.

### History View

The History view maintains a chronological record of all blockchain operations:

<img width="379" height="234" alt="Screenshot 2025-10-03 at 13 35 11" src="https://github.com/user-attachments/assets/8333b736-d1ce-4b58-b2ef-496ce93f4284" />

Every action—including contract deployments and message transmissions—is logged in the history, enabling rollback to any
previous blockchain state.

The history can be exported to and imported from files, allowing complex testing scenarios to be created, saved, and
reused multiple times without the risk of state changes requiring complete redeployment of contracts.

## Transaction Details

The Transaction Details section provides a comprehensive visual representation of the complete transaction execution
tree, displaying detailed information about each stage in the message chain.

<img width="1108" height="702" alt="Screenshot 2025-10-03 at 12 57 57" src="https://github.com/user-attachments/assets/8f57423a-ce20-423b-87b3-8d0b1458c4aa" />

This view enables inspection of the entire message flow, including out-actions and exit codes for each execution stage.
Hovering over individual nodes reveals the contract state changes that occurred after message processing:

<img width="730" height="421" alt="Screenshot 2025-10-03 at 13 39 12" src="https://github.com/user-attachments/assets/6286bdef-7453-4112-8f31-277c38460dda" />


## Code Lenses

The extension enhances the editor with interactive code lenses for streamlined development workflow.

When a contract is not yet deployed, a deployment button appears above the `onInternalMessage` function, providing
direct access to the deployment interface.

<img width="569" height="249" alt="Screenshot 2025-10-03 at 13 52 03" src="https://github.com/user-attachments/assets/a8123c7c-d29b-44a9-aa0b-3fd900f62433" />


Once deployed, the code lens expands to offer additional functionality:

<img width="577" height="245" alt="Screenshot 2025-10-03 at 13 52 41" src="https://github.com/user-attachments/assets/77727c3c-1b21-4c6d-a779-ad83a69addbd" />


You can now copy the contract address, initiate message sending, or trigger redeployment.

The redeployment process is designed for minimal friction. When the storage structure remains unchanged, it
automatically deploys the updated contract, removes the previous version, and migrates the existing state—eliminating
manual state management.

For deployed contracts, get methods receive their own dedicated code lenses:

<img width="470" height="265" alt="Screenshot 2025-10-03 at 13 54 41" src="https://github.com/user-attachments/assets/16584a4a-8d95-49bf-b463-bf5265fd01c6" />


Parameterless get methods display results directly in a notification when clicked. Methods with parameters open a
dedicated input panel for value input.
