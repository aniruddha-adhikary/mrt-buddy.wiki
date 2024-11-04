This document provides a detailed overview of the memory layout and data storage mechanisms used by the `NfcReader` class in the MRT Buddy application. It outlines how transaction data is structured within the NFC tag and highlights areas where the data interpretation remains uncertain, particularly concerning date storage.

## Overview

The `NfcReader` class is responsible for reading transaction history from an NFC-F (FeliCa) compatible card/tag. It constructs and sends a command to the NFC tag to retrieve transaction blocks and parses the received response into a list of `Transaction` objects. Understanding the memory layout is crucial for accurate data parsing and interpretation.

## Memory Layout

The NFC tag's memory is organized into blocks, each storing specific pieces of information related to transactions. Below is a breakdown of the memory components involved in reading transaction history.

### IDm (Identification Number)

- **Description**: A unique identifier for the NFC tag.
- **Size**: Typically 8 bytes.
- **Usage**: Used in the command to specify which tag to communicate with.

### Service Code

- **Value**: `0x220F`
- **Description**: Indicates the specific service or application on the NFC tag that manages transaction data.
- **Size**: 2 bytes.

### Block List

- **Number of Blocks**: 10
- **Size per Block Identifier**: 2 bytes (1 byte for flags, 1 byte for block number)
- **Total Size**: 20 bytes.
- **Structure**:
  - **Flags Byte (`0x80`)**: Indicates a read operation.
  - **Block Number**: Specifies which block to read.

### Transaction Data Structure

Each block retrieved from the NFC tag contains information about a single transaction. The exact structure of the transaction data is parsed by the `TransactionParser`.

#### Transaction Fields

While the precise layout of the transaction fields is subject to verification, the following components are typically expected:

1. **Transaction ID**: Unique identifier for the transaction.
2. **Timestamp**: Date and time when the transaction occurred.
3. **Station Information**: Details about the station where the transaction took place.
4. **Amount**: Monetary value associated with the transaction.
5. **Additional Metadata**: Any other relevant information.

**Note**: The exact byte offsets and data types for each field may vary and are subject to confirmation.

## Data Encoding

Data within each block is encoded in a byte array format. The `ByteParser` utility is used to interpret raw bytes into meaningful data types, such as integers, strings, and dates.

- **Endianness**: The byte order (little-endian or big-endian) must be confirmed based on the NFC tag's specifications.
- **Character Encoding**: Textual data is likely encoded in UTF-8 or a similar standard.