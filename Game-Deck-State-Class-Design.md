### Game Deck State 
**Card Deck State** is a Data Type Class that will use a Numpy Array. Numpy array is perfect for applications like machine learning and representing vectors. For the card deck state, a Numpy in the shape of (52,1) will be used to represent a round. This is my initial thought; I believe we may be able to represent the Card Deck State as a matrix that represents a complete game. Each row would be a round and the entire game can be summarized in one matrix. For a simple implementation, we can just use Numpy as a 52 card vector. 

Critical Functions we need. Functions that you would need for a data structure.
Data Class
NumPy Array – Contains the 52 Card Vector 
Lookup Table – A dictionary that provides fast translation between the table index and sting values of the card 

**-Card Deck State ()**  -- Empty class declaration  create a NumPy Array with the shape of (52,1) and zeros out all the value

**-Card Deck State (List states)** – Constructor that will be able to take previous data and load it into the Numpy array. This a method made in mind with eventually training or benchmarking performance.  Just a thought. 

**- Set State (int encoding, String Card)**  -- Changes one of the states in the vector. This function uses two arguments. The first argument is the encoding of the desired state changed.  The second argument is the String representation of the card to be changed. I’m planning to define a dictionary that will map out the String representation into the vector index. 

**-Hide_encoding (int Player)**–Marks all the other player's state as zero. This is can be done in O(n) time. Search the Row and mark all the rows not belonging to that player as zero and return the numpy array.
 
**-GetDeck State** -- Return the card vector. We can actually implement this as __rep__ in a python class. 
Need help filling out the rest 
