# Political Email Transactions in Blockchain

An academic Python project exploring blockchain concepts through a dataset of political emails. The implementation examines email records, computes SHA-256 hashes and builds a simple chain of blocks to demonstrate how transaction data can be linked.

## Project contents
- `blockchain code` — Python implementation of the hashing and block-chain exercise.
- `political-emails.json` — dataset used by the implementation.
- `README.md` — project documentation.

## Concepts demonstrated
- Loading structured email records from JSON.
- Comparing record keys and calculating SHA-256 hashes.
- Creating block records with an index, timestamp, transaction data, proof-of-work field and previous hash.
- Building a basic chain beginning with a genesis block.

## Requirements
- Python 3
- Standard-library modules used by the script: `datetime`, `hashlib`, `random`, `math` and `json`

## Run locally
1. Clone this repository.
2. Open the Python source file named `blockchain code`.
3. Update the dataset path in the script to point to the local `political-emails.json` file.
4. Run the script with Python.

## Important limitations
This is an educational demonstration, not a production blockchain. It should not be used to store sensitive information or to claim tamper-proof security. The current source uses a machine-specific Windows path and should be made relative to the script before it can run portably. Review the source for any additional dependencies or runtime assumptions.

## Data and responsible use
Use the included dataset only in accordance with its source terms and applicable privacy requirements.

## License
No license is currently specified.
