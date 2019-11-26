# Hash Tables 

## What is a hashTable?
* Hash - A hash is the result of some algorithm taking an incoming string and converting it into a value that 
  could be used for either security or some other purpose. In the case of a hashtable, it is used to determine the 
  index of the array.
* Buckets - A bucket is what is contained in each index of the array of the hashtable. Each indicie is a bucket. 
  An indicie could potentially contain multiple key/value pairs if a collision occurs.
* Collisions - A collision is what happens when more than one key gets hashed to the same location of the b 
  hashtable.

## Hash table
* A hash table is a data structure that is used to store keys/value pairs. It uses a hash function to compute an 
  index into an array in which an element will be inserted or searched. By using a good hash function, hashing can 
  work well. Under reasonable assumptions, the average time required to search for an element in a hash table is 
  O(1).
      * Ex: 
       ``` 
       void countFre(string S)
    {
        for(char c = ‘a’;c <= ‘z’;++c)
        {
            int frequency = 0;
            for(int i = 0;i < S.length();++i)
                if(S[i] == c)
                    frequency++;
            cout << c << ‘ ‘ << frequency << endl;
        }
    }
       ```