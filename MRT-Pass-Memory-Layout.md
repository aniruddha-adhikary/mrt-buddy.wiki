# NFC Reader Memory Layout

This document provides a comprehensive overview of the memory layout and data storage mechanisms utilized by the `NfcReader` class in the MRT Buddy application. It details how transaction data is organized within the NFC-F (FeliCa) compatible card/tag, including the specific memory addresses and blocks involved. Additionally, it highlights areas of uncertainty, particularly regarding the storage of date information.

## Table of Contents

- [Overview](#overview)
- [Memory Layout](#memory-layout)
  - [IDm (Identification Number)](#idm-identification-number)
  - [Service Code](#service-code)
  - [Block List](#block-list)
  - [Transaction Data Blocks](#transaction-data-blocks)
    - [Block Structure](#block-structure)
    - [Transaction Fields by Block](#transaction-fields-by-block)
- [Communication Protocol](#communication-protocol)
  - [Sequence Diagram](#sequence-diagram)
- [Uncertainties and Considerations](#uncertainties-and-considerations)
  - [Date Storage](#date-storage)
- [Error Handling](#error-handling)
- [Conclusion](#conclusion)

## Overview

The `NfcReader` class is designed to interact with NFC-F (FeliCa) tags used in the MRT Buddy application to retrieve transaction history. Understanding the memory layout of these NFC tags is essential for accurately reading and interpreting transaction data. This document outlines the structure of the NFC tag's memory, detailing how data is organized across various blocks and addresses.

## Memory Layout

The NFC-F tag's memory is partitioned into several blocks, each designated to store specific types of data. The primary components involved in reading transaction history include the IDm, service code, block list, and transaction data blocks.

### IDm (Identification Number)

- **Description**: A unique identifier assigned to each NFC-F tag.
- **Size**: 8 bytes.
- **Memory Address**: Located in the initial part of the tag's memory, typically reserved for identification purposes.
- **Usage**: Utilized in communication commands to specify the target tag for data retrieval.

### Service Code

- **Value**: `0x220F`
- **Description**: Identifies the specific service or application managing transaction data on the NFC tag.
- **Size**: 2 bytes.
- **Memory Address**: Positioned immediately after the IDm in the memory layout.
- **Purpose**: Ensures that the correct service is accessed when reading transaction data.

### Block List

- **Number of Blocks**: 10
- **Size per Block Identifier**: 2 bytes (1 byte for flags, 1 byte for block number)
- **Total Size**: 20 bytes.
- **Memory Addresses**: Sequential blocks allocated for specifying which memory blocks to read.
- **Structure**:
  - **Flags Byte (`0x80`)**: Indicates a read operation for the corresponding block.
  - **Block Number**: Specifies the exact block to be accessed within the service.
- **Purpose**: Lists the blocks from which transaction data will be read during the communication process.

### Transaction Data Blocks

Transaction data is stored across multiple blocks within the NFC tag. Each block typically represents a single transaction, containing various fields that detail the specifics of that transaction.

#### Block Structure

- **Block Size**: 16 bytes per block (standard for NFC-F tags).
- **Number of Blocks**: Varies based on the number of transactions stored.
- **Memory Addresses**: Sequentially allocated blocks following the block list, starting from a base address defined by the service code.
- **Data Segmentation**: Each block is segmented into predefined sections to store different transaction attributes.

#### Transaction Fields by Block

While the exact byte offsets and data types within each block are subject to verification, the following fields are generally expected to be present:

1. **Transaction ID**
   - **Size**: 4 bytes
   - **Description**: A unique identifier for the transaction.
   - **Memory Offset**: Beginning of the block.

2. **Timestamp**
   - **Size**: 4 bytes
   - **Description**: Represents the date and time when the transaction occurred.
   - **Memory Offset**: Following the Transaction ID.
   - **Note**: The exact encoding and byte sequence for the timestamp are currently uncertain.

3. **Station Information**
   - **Size**: 4 bytes
   - **Description**: Encodes details about the station where the transaction took place, such as station ID or name.
   - **Memory Offset**: After the Timestamp.

4. **Amount**
   - **Size**: 2 bytes
   - **Description**: The monetary value associated with the transaction.
   - **Memory Offset**: Following the Station Information.

5. **Additional Metadata**
   - **Size**: 2 bytes
   - **Description**: Reserved for any other relevant information related to the transaction.
   - **Memory Offset**: End of the block.

**Example Block Layout:**

| Byte Range | Field               | Size  | Description                                       |
|------------|---------------------|-------|---------------------------------------------------|
| 0 - 3      | Transaction ID      | 4 bytes | Unique identifier for the transaction            |
| 4 - 7      | Timestamp           | 4 bytes | Date and time of the transaction (encoding TBD)  |
| 8 - 11     | Station Information | 4 bytes | Details about the transaction location           |
| 12 - 13    | Amount              | 2 bytes | Monetary value of the transaction                |
| 14 - 15    | Additional Metadata | 2 bytes | Any extra information related to the transaction |

**Note**: The above structure is an assumed layout and may vary based on the actual NFC tag specifications. Verification through official documentation or empirical testing is recommended.

## Communication Protocol

The `NfcReader` communicates with the NFC-F tag through a series of well-defined steps to retrieve and interpret transaction data. The process involves constructing a command to request specific blocks, sending this command to the NFC tag, receiving the response, and parsing the received data into usable transaction information.

### Sequence Diagram

The following Mermaid sequence diagram illustrates the high-level interaction between the `NfcReader`, the NFC tag, and the parsing components during the transaction history retrieval process.

```mermaid
sequenceDiagram
    participant User
    participant NfcReader
    participant NFC_Tag
    participant TransactionParser

    User->>NfcReader: Initiate readTransactionHistory()
    NfcReader->>NFC_Tag: Send read command with service code and block list
    NFC_Tag-->>NfcReader: Respond with requested data blocks
    NfcReader->>TransactionParser: Parse received data into transactions
    TransactionParser-->>NfcReader: Return list of Transaction objects
    NfcReader-->>User: Provide transaction history
```

## Uncertainties and Considerations

### Date Storage

One of the significant uncertainties in the memory layout pertains to how dates are stored within the transaction data blocks.

- **Ambiguity in Encoding**: The exact byte sequence and encoding scheme used for the timestamp are not definitively known. This ambiguity makes it challenging to accurately parse and interpret date and time information.
  
- **Potential Misinterpretation**: Fields currently assumed to represent dates might not correspond to actual date information. This misinterpretation can lead to incorrect display of transaction timestamps, affecting the reliability of the transaction history.

- **Recommended Actions**:
  - **Verification**: Conduct thorough testing or consult official NFC tag documentation to determine the correct encoding and byte offsets for date fields.
  - **Flexible Parsing Logic**: Implement parsing mechanisms that can handle multiple potential date formats or include validation checks to ensure the correctness of parsed dates.
  - **Fallback Strategies**: In cases where date parsing fails or yields improbable results, use default values or prompt for manual correction to maintain data integrity.