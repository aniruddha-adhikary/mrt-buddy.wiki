This document provides a detailed overview of the memory layout and data storage mechanisms used by the `NfcReader` class in the MRT Buddy application. It outlines how transaction data is structured within the NFC tag and highlights areas where the data interpretation remains uncertain, particularly concerning date storage.

## Table of Contents

- [Overview](#overview)
- [Memory Layout](#memory-layout)
  - [IDm (Identification Number)](#idm-identification-number)
  - [Service Code](#service-code)
  - [Block List](#block-list)
  - [Transaction Data Structure](#transaction-data-structure)
    - [Transaction Fields](#transaction-fields)
- [Data Encoding](#data-encoding)
- [Communication Protocol](#communication-protocol)
  - [Sequence Diagram](#sequence-diagram)
- [Parsing Logic](#parsing-logic)
- [Uncertainties and Considerations](#uncertainties-and-considerations)
  - [Date Storage](#date-storage)
- [Error Handling](#error-handling)
- [Conclusion](#conclusion)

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

## Communication Protocol

The `NfcReader` communicates with the NFC tag using the following high-level steps:

1. **Command Construction**: Assembles a command specifying the service code and blocks to read.
2. **Sending the Command**: Transmits the constructed command to the NFC tag.
3. **Receiving the Response**: Receives the data blocks from the NFC tag.
4. **Parsing the Response**: Processes the received data into structured `Transaction` objects.

### Sequence Diagram

Below is a Mermaid sequence diagram illustrating the interaction between the `NfcReader`, the NFC tag, and the parsing components during the transaction history retrieval process.

```mermaid
sequenceDiagram
    participant User
    participant NfcReader
    participant NFC_Tag
    participant TransactionParser

    User->>NfcReader: Initiate readTransactionHistory()
    NfcReader->>NFC_Tag: Construct and send read command
    NFC_Tag-->>NfcReader: Respond with transaction data blocks
    NfcReader->>TransactionParser: Parse received data
    TransactionParser-->>NfcReader: Return list of Transaction objects
    NfcReader-->>User: Provide transaction history
```

## Parsing Logic

Upon receiving the response from the NFC tag, the `TransactionParser` processes the raw byte data into structured `Transaction` objects. The parsing involves:

- **Byte Parsing**: Converting raw bytes into usable data types.
- **Timestamp Handling**: Interpreting the timestamp bytes into date and time.
- **Station Identification**: Mapping station codes to station names or details.
- **Transaction Assembly**: Compiling all parsed fields into `Transaction` objects.

## Uncertainties and Considerations

### Date Storage

One of the critical areas where the data interpretation remains uncertain is the storage of dates within the transaction blocks.

- **Ambiguity**: The exact byte sequence and encoding used for storing dates are not definitively known.
- **Potential Misinterpretation**: What is currently assumed to represent dates might not actually correspond to date information. This could lead to incorrect parsing and display of transaction timestamps.
- **Next Steps**:
  - **Verification**: Cross-reference with official documentation or perform empirical testing to confirm the date storage format.
  - **Fallback Mechanisms**: Implement error handling or default values when date parsing fails or yields unexpected results.

## Error Handling

The `NfcReader` includes basic error handling to manage communication issues with the NFC tag. Errors encountered during the communication process are logged for debugging purposes.

**Key Points**:

- **IOException**: Catches issues related to input/output during communication.
- **Logging**: Errors are recorded to facilitate troubleshooting and ensure reliability.

## Conclusion

This document outlines the current understanding of the NFC tag's memory layout and data storage mechanisms as implemented in the `NfcReader` class. While much of the structure is clear, certain aspects, particularly the storage and interpretation of dates, remain uncertain. Further investigation and testing are necessary to fully validate the data parsing logic and ensure accurate transaction history retrieval.