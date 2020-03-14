# Data normalization 
### Comments of Aryuna
We got the following network:
Taking the network with 6 points of line values
```
         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]          563     58.8297          563   58.8297
 (                1.0000 ...                2.0000]          215     22.4660          778   81.2957
 (                2.0000 ...                3.0000]           89      9.2999          867   90.5956
 (                3.0000 ...                4.0000]           63      6.5831          930   97.1787
 (                4.0000 ...                5.0000]           22      2.2989          952   99.4775
 (                5.0000 ...                6.0000]            5      0.5225          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000
```

```
Network - Create new network - Transform - Line Values - Normalize - Max 
```
```
==============================================================================
2. Normalize line values of N1 according to their Max (253)
==============================================================================
Lowest value of line:               0.16666667
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.1667]          563     58.8297          563   58.8297
 (                0.1667 ...                0.4444]          215     22.4660          778   81.2957
 (                0.4444 ...                0.7222]          152     15.8830          930   97.1787
 (                0.7222 ...                1.0000]           27      2.8213          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000

```
Then, I recoded values of network
```
Network - Create new network - Transform - Line values - Recode [0.2, 0.4, 0.7, 1]
```
```
==============================================================================
3. Recoded N2 [0.2 0.4 0.7 1] (253)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:              4.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]          563     58.8297          563   58.8297
 (                1.0000 ...                2.0000]          215     22.4660          778   81.2957
 (                2.0000 ...                3.0000]          152     15.8830          930   97.1787
 (                3.0000 ...                4.0000]           27      2.8213          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000

```
# Blockmodeling 
### Indirect approach
```
Create complete cluster     
Operations - Network + Cluster - Dissimilarity - Network Based - d5      
```
Got [dendro](https://github.com/Daria-Maltseva/blockmodeling/blob/master/dendra_soc_%20recoded.eps)  
We can choose from 2 to 6 clusters   
```
Hierarchy - Closed 5 clusters     
Hierarchy - Make Partition 
Extract network as matrix with partition and permutation
```
Got [matrix](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_soc_rec_5%20clusters.eps)

### Direct approach (structural eqivalence)
```
Network - Create partition - Blockmodeling - Random start       
```
300 repetitions - 2 clusters

```
Time spent:  0:33:37

------------------------------------------------------------------------------
Blockmodeling using network: 3. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2
-------------------------------------
 1:        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2
-------------------------------------
 1:                1                1
 2:                1                1


Final Image Matrix (for the first obtained solution): 

         1   2
     1  com  - 
     2   -   - 


Final Error Matrix (for the first obtained solution): 

           1    2
     1    20  128
     2   128 1606

Final error = 1882.000 (2 solutions)
```
Then, I tried to do matrix pictures
```
File - Network - Export as Matrix to - EPS - Using partition - Structural
```
Got [matrix for 1 cluster]( https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_soc_rec_dir_2%20clusters.eps)  
Got [matrix for 2 cluster]( https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_soc_rec_dir_2%20clusters2.eps)

Don't know how to do overall matrix:( 
300 repetitions - 3 clusters

```
Time spent:  1:05:14

------------------------------------------------------------------------------
Blockmodeling using network: 3. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3
------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3
------------------------------------------------------
 1:                1                1                1
 2:                1                1                1
 3:                1                1                1


Final Image Matrix: 

         1   2   3
     1   -  com  - 
     2  com  -   - 
     3   -   -   - 


Final Error Matrix: 

           1    2    3
     1     0    0    0
     2     0  170  208
     3     0  208 1256

Final error = 1842.000

```
300 repetitions, 4 clusters
```
 Time spent:  1:38:09

------------------------------------------------------------------------------
Blockmodeling using network: 3. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4
-----------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4
-----------------------------------------------------------------------
 1:                1                1                1                1
 2:                1                1                1                1
 3:                1                1                1                1
 4:                1                1                1                1


Final Image Matrix: 

         1   2   3   4
     1   -   -  com  - 
     2   -  com com  - 
     3  com com  -   - 
     4   -   -   -   - 


Final Error Matrix: 

           1    2    3    4
     1   114   37    0  212
     2    37    4    0   38
     3     0    0    0    0
     4   212   38    0 1098

Final error = 1790.000
```
300 repetitions, 5 clusters
```
 Time spent:  2:18:43

------------------------------------------------------------------------------
Blockmodeling using network: 3. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5
----------------------------------------------------------------------------------------
 1:                1                1                1                1                1
 2:                1                1                1                1                1
 3:                1                1                1                1                1
 4:                1                1                1                1                1
 5:                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5
     1  com  -   -   -   - 
     2   -  com  -   -   - 
     3   -   -   -  com  - 
     4   -   -  com  -   - 
     5   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5
     1     8    0    2   28   22
     2     0    2    0    1   41
     3     2    0    0    0    0
     4    28    1    0  188  213
     5    22   41    0  213  960

Final error = 1772.000

```
300 repetitions, 6 clusters

```
Time spent:  2:54:33

------------------------------------------------------------------------------
Blockmodeling using network: 3. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6
---------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6
---------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1
 2:                1                1                1                1                1                1
 3:                1                1                1                1                1                1
 4:                1                1                1                1                1                1
 5:                1                1                1                1                1                1
 6:                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6
     1  com  -   -   -   -   - 
     2   -  com  -   -   -   - 
     3   -   -   -  com  -   - 
     4   -   -  com  -   -   - 
     5   -   -   -   -  com  - 
     6   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6
     1     2    8    1    4    7   25
     2     8   16    0    5    9   82
     3     1    0    0    0    0    0
     4     4    5    0  198    7  221
     5     7    9    0    7   14   83
     6    25   82    0  221   83  610

Final error = 1744.000
```
300 repetitions, 7 clusters
```
 Time spent:  3:20:05

------------------------------------------------------------------------------
Blockmodeling using network: 3. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6                7
--------------------------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 7:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6                7
--------------------------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1                1
 2:                1                1                1                1                1                1                1
 3:                1                1                1                1                1                1                1
 4:                1                1                1                1                1                1                1
 5:                1                1                1                1                1                1                1
 6:                1                1                1                1                1                1                1
 7:                1                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6   7
     1   -  com  -   -  com  -   - 
     2  com com com  -   -   -   - 
     3   -  com com  -   -   -   - 
     4   -   -   -  com  -   -   - 
     5  com  -   -   -   -   -   - 
     6   -   -   -   -   -  com  - 
     7   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7
     1     0    0    0    0    0    2    0
     2     0    2    3    1   38    4   34
     3     0    3    0    0    4    2   15
     4     0    1    0   20   10    0  117
     5     0   38    4   10   96   23  162
     6     2    4    2    0   23    8   16
     7     0   34   15  117  162   16  734

Final error = 1722.000
```
300 repetitions, 8 clusters
```
Time spent:  4:54:14

------------------------------------------------------------------------------
Blockmodeling using network: 3. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6                7                8
-------------------------------------------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 7:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 8:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6                7                8
-------------------------------------------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1                1                1
 2:                1                1                1                1                1                1                1                1
 3:                1                1                1                1                1                1                1                1
 4:                1                1                1                1                1                1                1                1
 5:                1                1                1                1                1                1                1                1
 6:                1                1                1                1                1                1                1                1
 7:                1                1                1                1                1                1                1                1
 8:                1                1                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6   7   8
     1   -   -   -  com com  -   -   - 
     2   -  com com  -   -   -   -   - 
     3   -  com  -   -   -   -  com  - 
     4  com  -   -  com  -  com  -   - 
     5  com  -   -   -   -   -   -   - 
     6   -   -   -  com  -   -   -   - 
     7   -   -  com  -   -   -   -   - 
     8   -   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7    8
     1     0    0    0    0    0    0    0    0
     2     0   10    3    4    5    0   16   69
     3     0    3    0    0    0    1    0    0
     4     0    4    0    6   39    8    7   57
     5     0    5    0   39  112    7   14  139
     6     0    0    1    8    7    2    3   23
     7     0   16    0    7   14    3  126   96
     8     0   69    0   57  139   23   96  452

Final error = 1690.000

```
300 repetitions, 9 clusters
```
 Time spent:  4:56:38

------------------------------------------------------------------------------
Blockmodeling using network: 4. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6                7                8                9
------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 7:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 8:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 9:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6                7                8                9
------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1                1                1                1
 2:                1                1                1                1                1                1                1                1                1
 3:                1                1                1                1                1                1                1                1                1
 4:                1                1                1                1                1                1                1                1                1
 5:                1                1                1                1                1                1                1                1                1
 6:                1                1                1                1                1                1                1                1                1
 7:                1                1                1                1                1                1                1                1                1
 8:                1                1                1                1                1                1                1                1                1
 9:                1                1                1                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6   7   8   9
     1  com  -   -   -   -   -   -   -   - 
     2   -  com com  -   -   -   -   -   - 
     3   -  com  -   -   -   -   -   -   - 
     4   -   -   -  com  -   -   -   -   - 
     5   -   -   -   -  com  -   -   -   - 
     6   -   -   -   -   -   -  com  -   - 
     7   -   -   -   -   -  com  -   -   - 
     8   -   -   -   -   -   -   -  com  - 
     9   -   -   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7    8    9
     1     0    1    0    0    6    1    9    0   29
     2     1    0   15    0    3    0    2    1   56
     3     0   15   36    5    3    0   13    1  116
     4     0    0    5    0    0    0    1    0   10
     5     6    3    3    0   10    1   24    0   41
     6     1    0    0    0    1    0    0    0    0
     7     9    2   13    1   24    0  146    0  136
     8     0    1    1    0    0    0    0    0    6
     9    29   56  116   10   41    0  136    6  572

Final error = 1724.000
```
300 repetitions, 10 clusters
```
 Time spent:  5:35:26

------------------------------------------------------------------------------
Blockmodeling using network: 4. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6                7                8                9               10
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 7:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 8:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 9:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
10:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6                7                8                9               10
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1                1                1                1                1
 2:                1                1                1                1                1                1                1                1                1                1
 3:                1                1                1                1                1                1                1                1                1                1
 4:                1                1                1                1                1                1                1                1                1                1
 5:                1                1                1                1                1                1                1                1                1                1
 6:                1                1                1                1                1                1                1                1                1                1
 7:                1                1                1                1                1                1                1                1                1                1
 8:                1                1                1                1                1                1                1                1                1                1
 9:                1                1                1                1                1                1                1                1                1                1
10:                1                1                1                1                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6   7   8   9  10
     1   -   -   -  com com  -   -   -  com  - 
     2   -  com  -   -   -   -   -   -   -   - 
     3   -   -  com  -   -   -  com  -   -   - 
     4  com  -   -   -   -   -   -   -   -   - 
     5  com  -   -   -  com  -   -   -  com  - 
     6   -   -   -   -   -  com  -   -   -   - 
     7   -   -  com  -   -   -   -   -   -   - 
     8   -   -   -   -   -   -   -  com  -   - 
     9  com  -   -   -  com  -   -   -   -   - 
    10   -   -   -   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7    8    9   10
     1     0    1    1    0    1    2    2    3    1    0
     2     1    2    0    7    0    8    1    9    0   30
     3     1    0    0   10    1    0    3    0    2   35
     4     0    7   10   58    1   24   38    8    0  112
     5     1    0    1    1    0    0    2    0    1    6
     6     2    8    0   24    0   20    1    7    0   86
     7     2    1    3   38    2    1   46    2    6   71
     8     3    9    0    8    0    7    2    6    0   35
     9     1    0    2    0    1    0    6    0    0    6
    10     0   30   35  112    6   86   71   35    6  504

Final error = 1682.000
```
300 repetitions, 11 clusters
```
 Time spent:  6:41:15

------------------------------------------------------------------------------
Blockmodeling using network: 4. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6                7                8                9               10               11
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 7:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 8:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 9:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
10:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
11:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6                7                8                9               10               11
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1                1                1                1                1                1
 2:                1                1                1                1                1                1                1                1                1                1                1
 3:                1                1                1                1                1                1                1                1                1                1                1
 4:                1                1                1                1                1                1                1                1                1                1                1
 5:                1                1                1                1                1                1                1                1                1                1                1
 6:                1                1                1                1                1                1                1                1                1                1                1
 7:                1                1                1                1                1                1                1                1                1                1                1
 8:                1                1                1                1                1                1                1                1                1                1                1
 9:                1                1                1                1                1                1                1                1                1                1                1
10:                1                1                1                1                1                1                1                1                1                1                1
11:                1                1                1                1                1                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6   7   8   9  10  11
     1  com  -  com  -   -   -   -   -   -   -   - 
     2   -  com  -   -   -   -   -  com com  -   - 
     3  com  -   -  com  -   -   -  com  -  com  - 
     4   -   -  com  -   -   -   -   -   -   -   - 
     5   -   -   -   -   -   -   -   -  com  -   - 
     6   -   -   -   -   -  com  -   -   -   -   - 
     7   -   -   -   -   -   -  com  -   -   -   - 
     8   -  com com  -   -   -   -   -   -   -   - 
     9   -  com  -   -  com  -   -   -   -   -   - 
    10   -   -  com  -   -   -   -   -   -  com  - 
    11   -   -   -   -   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7    8    9   10   11
     1     2    1    2   26    2    0    2    5    0    2   69
     2     1    0    0    4    4    2    0    1    0    0   15
     3     2    0    0    0    0    1    0    3    0    0    0
     4    26    4    0   46   20    1    1    9    4   12  131
     5     2    4    0   20   88    8    0   19    0    1   59
     6     0    2    1    1    8    4    0    6    1    0   19
     7     2    0    0    1    0    0    0    0    0    0    9
     8     5    1    3    9   19    6    0   18    2    2   54
     9     0    0    0    4    0    1    0    2    0    1    0
    10     2    0    0   12    1    0    0    2    1    2   15
    11    69   15    0  131   59   19    9   54    0   15  502

Final error = 1688.000
```
12 clusters
```
Time spent:  8:27:40

------------------------------------------------------------------------------
Blockmodeling using network: 8. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6                7                8                9               10               11               12
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 7:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 8:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 9:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
10:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
11:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
12:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6                7                8                9               10               11               12
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1                1                1                1                1                1                1
 2:                1                1                1                1                1                1                1                1                1                1                1                1
 3:                1                1                1                1                1                1                1                1                1                1                1                1
 4:                1                1                1                1                1                1                1                1                1                1                1                1
 5:                1                1                1                1                1                1                1                1                1                1                1                1
 6:                1                1                1                1                1                1                1                1                1                1                1                1
 7:                1                1                1                1                1                1                1                1                1                1                1                1
 8:                1                1                1                1                1                1                1                1                1                1                1                1
 9:                1                1                1                1                1                1                1                1                1                1                1                1
10:                1                1                1                1                1                1                1                1                1                1                1                1
11:                1                1                1                1                1                1                1                1                1                1                1                1
12:                1                1                1                1                1                1                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6   7   8   9  10  11  12
     1   -   -   -   -   -   -   -   -  com  -   -   - 
     2   -   -   -   -   -   -   -   -   -   -  com  - 
     3   -   -   -   -  com  -   -   -   -   -   -   - 
     4   -   -   -  com  -   -   -   -   -  com  -   - 
     5   -   -  com  -  com  -   -  com  -   -   -   - 
     6   -   -   -   -   -  com  -   -   -   -   -   - 
     7   -   -   -   -   -   -  com  -  com  -   -   - 
     8   -   -   -   -  com  -   -   -   -   -  com  - 
     9  com  -   -   -   -   -  com  -   -   -   -   - 
    10   -   -   -  com  -   -   -   -   -   -   -   - 
    11   -  com  -   -   -   -   -  com  -   -  com  - 
    12   -   -   -   -   -   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7    8    9   10   11   12
     1    74    1   10   17    1    2   39    2    0    3    1  120
     2     1    4    2    0    1    1    2    1    0    0    1   17
     3    10    2    2    4    5    2    5    6    2    1    0   59
     4    17    0    4    6    0    0    5    0    2    0    0   16
     5     1    1    5    0    2    0    0    2    0    0    2   27
     6     2    1    2    0    0    2    0    1    0    0    0   11
     7    39    2    5    5    0    0    8    1    2    1    0   45
     8     2    1    6    0    2    1    1    2    0    0    3   49
     9     0    0    2    2    0    0    2    0    0    0    0    0
    10     3    0    1    0    0    0    1    0    0    0    0    3
    11     1    1    0    0    2    0    0    3    0    0    0   21
    12   120   17   59   16   27   11   45   49    0    3   21  578

Final error = 1670.000

```
13 clusters
```
Time spent:  8:19:02

------------------------------------------------------------------------------
Blockmodeling using network: 8. Recoded N2 [0.2 0.4 0.7 1] (253)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4                5                6                7                8                9               10               11               12               13
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 5:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 6:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 7:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 8:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 9:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
10:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
11:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
12:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]
13:        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4                5                6                7                8                9               10               11               12               13
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 1:                1                1                1                1                1                1                1                1                1                1                1                1                1
 2:                1                1                1                1                1                1                1                1                1                1                1                1                1
 3:                1                1                1                1                1                1                1                1                1                1                1                1                1
 4:                1                1                1                1                1                1                1                1                1                1                1                1                1
 5:                1                1                1                1                1                1                1                1                1                1                1                1                1
 6:                1                1                1                1                1                1                1                1                1                1                1                1                1
 7:                1                1                1                1                1                1                1                1                1                1                1                1                1
 8:                1                1                1                1                1                1                1                1                1                1                1                1                1
 9:                1                1                1                1                1                1                1                1                1                1                1                1                1
10:                1                1                1                1                1                1                1                1                1                1                1                1                1
11:                1                1                1                1                1                1                1                1                1                1                1                1                1
12:                1                1                1                1                1                1                1                1                1                1                1                1                1
13:                1                1                1                1                1                1                1                1                1                1                1                1                1


Final Image Matrix: 

         1   2   3   4   5   6   7   8   9  10  11  12  13
     1   -   -  com  -   -   -   -   -   -   -   -   -   - 
     2   -   -   -   -  com  -   -   -   -   -   -   -   - 
     3  com  -   -   -   -   -   -   -   -   -   -   -   - 
     4   -   -   -  com com  -   -   -   -   -   -   -   - 
     5   -  com  -  com  -   -  com  -  com  -   -   -   - 
     6   -   -   -   -   -  com  -   -   -   -   -   -   - 
     7   -   -   -   -  com  -  com  -   -   -   -   -   - 
     8   -   -   -   -   -   -   -  com  -   -   -   -   - 
     9   -   -   -   -  com  -   -   -  com  -   -   -   - 
    10   -   -   -   -   -   -   -   -   -  com  -   -   - 
    11   -   -   -   -   -   -   -   -   -   -  com  -   - 
    12   -   -   -   -   -   -   -   -   -   -   -  com  - 
    13   -   -   -   -   -   -   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7    8    9   10   11   12   13
     1   106    5    0    8    1    2    0    8    8    2   10   24   94
     2     5   84    0   13    0    3    6    0   22    4    2    3  121
     3     0    0    0    0    0    0    0    0    0    0    1    2    0
     4     8   13    0    2    0    1    1    0    2    3    0    3   41
     5     1    0    0    0    0    0    0    0    0    0    0    0    0
     6     2    3    0    1    0    0    0    0    1    0    0    0    9
     7     0    6    0    1    0    0    0    0    2    0    0    0    4
     8     8    0    0    0    0    0    0    0    0    0    0    0    3
     9     8   22    0    2    0    1    2    0    2    0    0    1   29
    10     2    4    0    3    0    0    0    0    0    2    0    0   10
    11    10    2    1    0    0    0    0    0    0    0    4    9   36
    12    24    3    2    3    0    0    0    0    1    0    9   12   47
    13    94  121    0   41    0    9    4    3   29   10   36   47  382

Final error = 1676.000

```
![](https://github.com/Daria-Maltseva/blockmodeling/blob/master/%D0%BA%D1%80%D0%B8%D1%82%D0%B5%D1%80%D1%84%D1%83.PNG)



Got [matrix 2 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_2.eps)
[matrix 3 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_3.eps)
[matrix 4 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_4.eps)
[matrix 5 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_5.eps)
[matrix 6 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_6.eps)
[matrix 7 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_7.eps)
[matrix 8 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_8.eps)
[matrix 9 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_9.eps)
[matrix 10 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_10.eps)
[matrix 11 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_11.eps)
[matrix 12 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_12.eps)
[matrix 13 clusters](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_dir_13.eps)