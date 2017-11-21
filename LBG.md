**Linde-Buzo-Gray algorithm** is used in vector quantization to generate a set of reconstruction values (or codebook) from an initial set such that the distortion is below a certain threshold.

**_How is this initial set of reconstruction values generated?_**    
The size of the codebook is to be specified first which is an integral power of 2. There are two major techniques to initialize the codebook.  
1. **Random initialization:**  
As the name suggests, there is no fixed method to generate the codebook vectors.
2. **Splitting technique:**  
a. Start with a codebook of one vector which is chosen randomly.  
b. Generate a second vector by adding a perturbation vector(**_u_**) to it. Run LBG algorithm till convergence.    
c. Each of these two vectors is added by **_u_** to give two more vectors. Run LBG algorithm till convergence.  
d. Continue in this manner till we reach the desired number of codevectors.  

**REFERENCE**
1. Introduction to Data Compression (4th ed.), Khalid Sayood, Page 304-315.
