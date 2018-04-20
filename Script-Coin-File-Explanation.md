File Explanation for Script-Coin


1. `Blockchain.cs` - Controls the block chain aspect of the coin; so connecting to other nodes, sending and receiving data, difficulty ramping, and reward value. 

2. `Commands.cs` - Contains the code to interpret the user input and act on the command. 

3. `Dictionaries.cs` - Contain the dictionaries with commands, colors, error messages, and jokes. 

4. `Encryptor.cs` - Calls `WallGen.cs` to generate a new key-pair and decrypts/verifies a given key-pair

5. `Miner.cs` - Contains the multi-threaded Script-Coin miner.

6. `Program.cs` - Main script which loads the program and takes/sanitizes user inputs. 

7. `WalletGen.cs` - Generates a new random private/public key-pair for the user. 
