Is a variable that is unique to each instance of the class. Is a variable that is made inside the constructor



Example:

```c++

Vector(string FileName){
    int val;                         
    front = tail = NULL;              

      ifstream infile;                 
            infile.open(FileName);           

            while(!infile.eof()) {           
                infile >> val;               // pull in value
                pushRear(val);              // push the value to the vector
            }
        }


```