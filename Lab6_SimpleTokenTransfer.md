# Solidity Smart Contract Execution Using Ganache + Remix Extension in VS Code (With Commands)

---

# Step 1: Install Node.js

Download and install:

[Node.js](https://nodejs.org/?utm_source=chatgpt.com)

Verify installation:

```bash id="08xqot"
node -v
npm -v
```

---

# Step 2: Install Ganache

Download:

[Ganache](https://archive.trufflesuite.com/ganache/?utm_source=chatgpt.com)

OR install Ganache CLI:

```bash id="m7dww0"
npm install -g ganache
```

Verify:

```bash id="r8o2t9"
ganache --version
```

---

# Step 3: Start Ganache Blockchain

Run:

```bash id="w3u1j8"
ganache
```

OR with custom port:

```bash id="70wgo0"
ganache --port 7545
```

Expected output:

```text id="njlwm0"
Available Accounts
==================
(0) 0x...
(1) 0x...

RPC Listening on 127.0.0.1:7545
```

Keep this terminal running.

---

# Step 4: Install VS Code

Download:

[VS Code](https://code.visualstudio.com/?utm_source=chatgpt.com)

---

# Step 5: Install Remix VS Code Extension

Open VS Code.

Press:

```text id="wyk8ei"
Ctrl + Shift + X
```

Search:

```text id="zcj7tv"
Remix IDE
```

Install:

```text id="e0vbv8"
Remix - Ethereum IDE
```

---

# Step 6: Create Project Folder

Open terminal:

```bash id="vg6lyh"
mkdir solidity-token
cd solidity-token
```

Open VS Code:

```bash id="mjlwm4"
code .
```

---

# Step 7: Create Solidity File

Create:

```text id="7cq60m"
SimpleToken.sol
```

Paste:

```solidity id="sxezmv"
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleToken {

    string public name = "MyToken";
    string public symbol = "MTK";
    uint8 public decimals = 18;

    uint256 public totalSupply = 1000 * 10**18;

    mapping(address => uint256) public balanceOf;

    event Transfer(
        address indexed from,
        address indexed to,
        uint256 value
    );

    constructor() {
        balanceOf[msg.sender] = totalSupply;
    }

    function transfer(address _to, uint256 _value)
        public
        returns (bool success)
    {
        require(
            balanceOf[msg.sender] >= _value,
            "Insufficient balance"
        );

        require(
            _to != address(0),
            "Invalid address"
        );

        balanceOf[msg.sender] -= _value;
        balanceOf[_to] += _value;

        emit Transfer(msg.sender, _to, _value);

        return true;
    }
}
```

---

# Step 8: Compile Contract

## Method 1 (GUI)

Right-click file:

```text id="a4e7u0"
Remix: Compile Solidity
```

---

## Method 2 (Command Palette)

Press:

```text id="t9k3t5"
Ctrl + Shift + P
```

Run:

```text id="d8kg1q"
Remix: Compile
```

Expected:

```text id="55lrp4"
Compilation successful
```

---

# Step 9: Connect Remix to Ganache

Open Remix sidebar.

Go to:

```text id="6xv1zc"
Deploy & Run Transactions
```

Select Environment:

```text id="13pq78"
Web3 Provider
```

Enter RPC URL:

```text id="khskq8"
http://127.0.0.1:7545
```

Click:

```text id="8n7yht"
OK
```

---

# Step 10: Deploy Contract

Select contract:

```text id="2ft1jl"
SimpleToken
```

Click:

```text id="0cg68k"
Deploy
```

Ganache mines transaction automatically.

---

# Step 11: Check Contract Deployment

You will see:

```text id="vjlwmu"
Deployed Contracts
```

Expand contract.

---

# Step 12: Check Token Balance

Copy Ganache account address.

Call:

```text id="3hylux"
balanceOf(address)
```

Example:

```text id="kj50q0"
balanceOf(
  0x1234567890...
)
```

Expected output:

```text id="5qt1km"
1000000000000000000000
```

---

# Step 13: Transfer Tokens

Use another Ganache account address.

Call:

```text id="hj0vd8"
transfer(receiver_address, 100)
```

Example:

```text id="efjlwm"
transfer(
  0xAbC456789...,
  100
)
```

---

# Step 14: Verify Transfer

Run:

```text id="7v6w0k"
balanceOf(sender)
balanceOf(receiver)
```

Expected:

| Account  | Balance |
| -------- | ------- |
| Sender   | 900     |
| Receiver | 100     |

---

# Step 15: View Transactions in Ganache

In Ganache GUI:

* Open Transactions tab
* View:

  * transaction hash
  * gas used
  * block number

---

# Optional: Install Solidity Compiler Locally

Install solc:

```bash id="1fjxte"
npm install -g solc
```

Verify:

```bash id="jlwmw5"
solcjs --version
```

Compile manually:

```bash id="vjlwmx"
solcjs --bin --abi SimpleToken.sol
```

---

# Optional Project Structure

```text id="p1lnl6"
solidity-token/
│
├── SimpleToken.sol
├── SimpleToken_sol_SimpleToken.abi
├── SimpleToken_sol_SimpleToken.bin
```

---

# Full Workflow Summary

```text id="zjlwmy"
Ganache Start
      ↓
VS Code + Remix Extension
      ↓
Compile Solidity Contract
      ↓
Connect to Ganache RPC
      ↓
Deploy Contract
      ↓
Execute transfer()
      ↓
Verify Blockchain Transactions
```

---

# Real Blockchain Concept

This simulates how smart contracts execute on Ethereum using:

* accounts
* transactions
* gas
* mining
* state changes
* blockchain storage
