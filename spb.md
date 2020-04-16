# Data preparation 
### Comments of Dasa 
We got the following network:
```
4. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Блокмоделинг\Анализ данных\Sociologists_SPb.net (253)
==============================================================================
Number of vertices (n): 253
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0           1704
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0            747
----------------------------------------------------------

Density1 [loops allowed]    = 0.05324251
Density2 [no loops allowed] = 0.05345379
Average Degree = 13.47035573
```
The lines are undirected.     
There are 6 types of relations:
```
Info on Multiple Relations Network 7. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Блокмоделинг\Анализ данных\Sociologists_SPb.net (253)
==============================================================================
 Relation No.         Arcs        Edges          Total   Label
---------------------------------------------------------------
            1            0          360            360   Colleague x Colleague
            2            0          346            346   Receive x Receive
            3            0          162            162   Send x Send
            4            0          174            174   Job x Job
            5            0          323            323   Patronage x Patronage
            6            0          339            339   Publish x Publish
---------------------------------------------------------------
```
Vlado proposed us to recode them in the following way: 
```
Network-Multiple Relation Network -Change Relation Number - Label
Then we change 1-6 to any number, e.g. 7
```
However, with this approach, we got: 
```
14. Relation numbers [1-6] changed to 7 [All] in N7 (253)
==============================================================================
Number of vertices (n): 253
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0           1704
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0            747
----------------------------------------------------------

Density1 [loops allowed]    = 0.05324251
Density2 [no loops allowed] = 0.05345379
Average Degree = 13.47035573
```
and 
```
Remove multiple lines - Sum values
```
The relations are: 
```
15. Simplification (SUM) of N14 (253)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:              7.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]          556     58.0982          556   58.0982
 (                1.0000 ...                2.0000]          211     22.0481          767   80.1463
 (                2.0000 ...                3.0000]           93      9.7179          860   89.8642
 (                3.0000 ...                4.0000]           56      5.8516          916   95.7158
 (                4.0000 ...                5.0000]           26      2.7168          942   98.4326
 (                5.0000 ...                6.0000]           12      1.2539          954   99.6865
 (                6.0000 ...                7.0000]            3      0.3135          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000
```
This 7 goes from the fact that somewhere we might have a "double" relation (1 to 2 and 2 to 1). 
What I did:     
AT FIRST removed multiple lines: 
```
Transform - Remove - Multiple lines - Single Lines 
```
(because WITHIN the relations we want each relation between two nodes will be mentioned 1 time)
```
16. Simplification (Single Line) of N7 (253)
==============================================================================
Number of vertices (n): 253
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0           1652
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0            695
----------------------------------------------------------

Density1 [loops allowed]    = 0.05161774
Density2 [no loops allowed] = 0.05182257
Average Degree = 13.05928854
```
Then:
```
Multiple relations network - Line Values -> Relation numbers
```
(as each relation weight = 1, we can recode them all)
The network:
```
17. Relation Numbers obtained from Line Values of N16 (253)
==============================================================================
Number of vertices (n): 253
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0           1652
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0            695
----------------------------------------------------------

Density1 [loops allowed]    = 0.05161774
Density2 [no loops allowed] = 0.05182257
Average Degree = 13.05928854
```
It has multiple lines, and we need to reduce them (but now - SUM)
```
Transform - Remove - Multiple lines - SUM
```
Relations weights are: 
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

### Combined network that Tamara has done 
```
19. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Блокмоделинг\Анализ данных\Sociologists_combined.net (253)
==============================================================================
Number of vertices (n): 253
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0           1201
----------------------------------------------------------
Total number of lines                     0           1201
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0            244
----------------------------------------------------------

Density1 [loops allowed]    = 0.03752597
Density2 [no loops allowed] = 0.03767489
Average Degree = 9.49407115
```
Multiple lines - SUM
```
==============================================================================
20. Simplification (SUM) of N19 (253)
==============================================================================
Lowest value of line:               2.00000000
Highest value of line:             14.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                2.0000]          556     58.0982          556   58.0982
 (                2.0000 ...                3.0000]            0      0.0000          556   58.0982
 (                3.0000 ...                4.0000]          211     22.0481          767   80.1463
 (                4.0000 ...                5.0000]            0      0.0000          767   80.1463
 (                5.0000 ...                6.0000]           93      9.7179          860   89.8642
 (                6.0000 ...                7.0000]            0      0.0000          860   89.8642
 (                7.0000 ...                8.0000]           56      5.8516          916   95.7158
 (                8.0000 ...                9.0000]            0      0.0000          916   95.7158
 (                9.0000 ...               10.0000]           26      2.7168          942   98.4326
 (               10.0000 ...               11.0000]            0      0.0000          942   98.4326
 (               11.0000 ...               12.0000]           12      1.2539          954   99.6865
 (               12.0000 ...               13.0000]            0      0.0000          954   99.6865
 (               13.0000 ...               14.0000]            3      0.3135          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000
```
# Blockmodeling 
## Structural equivalence (indirect approach)
### This is for 'SPb_combined`
Obtained network with line values from 1 to 6:
```
Line values - Transform - Ln 
```
Look at the line weights: 
```
22. Natural Logarithm of line values of N20 (253)
==============================================================================
Lowest value of line:               0.69314718
Highest value of line:              2.63905733

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]          556     58.0982          556   58.0982
 (                1.0000 ...                2.0000]          304     31.7659          860   89.8642
 (                2.0000 ...                3.0000]           97     10.1358          957  100.0000
 (                3.0000 ...                2.6391]            0      0.0000          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000
```
- Recode: 
```
23. Recoded N22 [1 2 3] (253)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:              3.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]          556     58.0982          556   58.0982
 (                1.0000 ...                2.0000]          304     31.7659          860   89.8642
 (                2.0000 ...                3.0000]           97     10.1358          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000
```

```
Create complete cluster     
Operations - Network + Cluster - Dissimilarity - Network Based - d5      
```
Got [dendro](https://github.com/Daria-Maltseva/blockmodeling/blob/master/Dendrogram.eps)     
```
Hierarchy - Closed 3 clusters     
Hierarchy - Make Partition 
Extract network as matrix with partition and permutation
```
Got [matrix](https://github.com/Daria-Maltseva/blockmodeling/blob/master/Matrix.eps)

# Normalization
### Aryuna's comments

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
According to the book (Exploratory Social Network Analysis with Pajek), there are several options of normalization. 
There are two options for one-mode network, first is dividing the number of paths containing a vertex or a line by the **maximum** found among the vertices or lines. This method is useful if all traversal weights according to flow are low. Second method is to use a **log**, which is useful all traversal weights according to flow are very high. In our network, the flow is low, so we will use normalization by the maximum found.
```
Network - Create new network - Transform - Line Values - Normalize - Max 
There is also option to use SUM, but I don't know what it is exactly.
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
```
So, we see that first two groups are the same, the third group contains 3 and 4 from original, and the fourth group contains 5 and 6 types of relationships. 
```
```
Then, I checked SUM option
Network - Create new network - Transform - Line Values - Normalize - Sum 
```

```
==============================================================================
3. Normalize line values of N1 according to their Sum (253)
==============================================================================
Lowest value of line:               0.00060533
Highest value of line:              0.00363196

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0006]          563     58.8297          563   58.8297
 (                0.0006 ...                0.0016]          215     22.4660          778   81.2957
 (                0.0016 ...                0.0026]          152     15.8830          930   97.1787
 (                0.0026 ...                0.0036]           27      2.8213          957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      957    100.0000
```

```
The groups are the same, but the line values are different.
```
# Blockmodeling 
## Indirect approach
```
Create complete cluster     
Operations - Network + Cluster - Dissimilarity - Network Based - d5      
```
Got [dendro](https://github.com/Daria-Maltseva/blockmodeling/blob/master/dendra_soc.eps)  
We can choose from 2 to 7 clusters   
```
Hierarchy - Closed 3 clusters     
Hierarchy - Make Partition 
Extract network as matrix with partition and permutation
```
Got [matrix](https://github.com/Daria-Maltseva/blockmodeling/blob/master/mat_soc.eps)

### Optimization 
We decided to optimize 5 clusters:    
`Sociologists_SPb_best_recoded.net (253)`      
`5 clusters.clu (253)`     
```
Network - Create partition - Blockmodeling* - Optimize partition
```
We have chosen the option `Structural equivalence`
```
------------------------------------------------------------------------------
Blockmodeling using network: 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Блокмоделинг\Анализ данных\Sociologists_SPb_best_recoded.net (253)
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


Initial Image Matrix: 

         1   2   3   4   5
     1   -   -   -   -   - 
     2   -   -   -   -   - 
     3   -   -   -   -   - 
     4   -   -   -   -   - 
     5   -   -   -   -   - 


Initial Error Matrix: 

           1    2    3    4    5
     1   356  136   29   30  101
     2   136  278   17   17   25
     3    29   17   16    6   57
     4    30   17    6   50   40
     5   101   25   57   40  298

Initial error = 1914.000


Final Image Matrix: 

         1   2   3   4   5
     1   -   -   -   -   - 
     2   -   -   -   -   - 
     3   -   -   -   -   - 
     4   -   -   -   -   - 
     5   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5
     1   356  136   29   30  101
     2   136  278   17   17   25
     3    29   17   16    6   57
     4    30   17    6   50   40
     5   101   25   57   40  298

Final error = 1914.000
```

## Direct approach (structural eqivalence)
```
Network - Create partition - Blockmodeling - Random start   
100 repetitions - 2 clusters     
```

```
Time spent:  0:11:14

------------------------------------------------------------------------------
Blockmodeling using network: 2. Normalize line values of N1 according to their Max (253)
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


Final Image Matrix: 

         1   2
     1  com  - 
     2   -   - 


Final Error Matrix: 

           1    2
     1    20  128
     2   128 1606

Final error = 1882.000
```

```
100 repetitions - 3 clusters     
```
```
 Time spent:  0:22:26

------------------------------------------------------------------------------
Blockmodeling using network: 2. Normalize line values of N1 according to their Max (253)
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
     1  com  -   - 
     2   -  com  - 
     3   -   -   - 


Final Error Matrix: 

           1    2    3
     1    10    2   60
     2     2   12  140
     3    60  140 1434

Final error = 1860.000
    
```
```
100 repetitions, 4 clusters
```
```
 Time spent:  0:33:23

------------------------------------------------------------------------------
Blockmodeling using network: 2. Normalize line values of N1 according to their Max (253)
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
     1  com com  -   - 
     2  com  -   -   - 
     3   -   -  com  - 
     4   -   -   -   - 


Final Error Matrix: 

           1    2    3    4
     1     0   15    7   59
     2    15   32   10  125
     3     7   10    6   76
     4    59  125   76 1196

Final error = 1818.000
```
```
100 repetitions, 5 clusters
```
```
 Time spent:  0:49:06

------------------------------------------------------------------------------
Blockmodeling using network: 2. Normalize line values of N1 according to their Max (253)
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
     2   -   -  com  -   - 
     3   -  com  -   -   - 
     4   -   -   -  com  - 
     5   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5
     1     2    0    3    6   41
     2     0    0    0    0    0
     3     3    0  204    6  241
     4     6    0    6    6   74
     5    41    0  241   74  822

Final error = 1776.000
```
```
100 repetitions, 6 clusters
```
```
 Time spent:  0:58:12

------------------------------------------------------------------------------
Blockmodeling using network: 2. Normalize line values of N1 according to their Max (253)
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
     2   -   -  com  -   -   - 
     3   -  com com  -   -   - 
     4   -   -   -  com  -   - 
     5   -   -   -   -  com  - 
     6   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6
     1    14    6    0    2    0  109
     2     6   68   12    0   18  161
     3     0   12    0    0    1    3
     4     2    0    0    8    1   25
     5     0   18    1    1   16   69
     6   109  161    3   25   69  874

Final error = 1794.000
```
```
100 repetitions, 7 clusters
```
```
 Time spent:  1:12:38

------------------------------------------------------------------------------
Blockmodeling using network: 2. Normalize line values of N1 according to their Max (253)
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
     1   -   -  com com com  -   - 
     2   -  com  -   -   -   -   - 
     3  com  -   -   -   -   -   - 
     4  com  -   -  com  -   -   - 
     5  com  -   -   -  com  -   - 
     6   -   -   -   -   -  com  - 
     7   -   -   -   -   -   -   - 


Final Error Matrix: 

           1    2    3    4    5    6    7
     1     0    0    0    1    0    0    0
     2     0    0    1    0    0    0    3
     3     0    1  100   36    1   10  188
     4     1    0   36   10    1    1   54
     5     0    0    1    1    0    0    4
     6     0    0   10    1    0   14  108
     7     0    3  188   54    4  108  806

Final error = 1746.000
```
Criterion function and number of clusters

![](https://github.com/Daria-Maltseva/blockmodeling/blob/master/%D0%BA%D1%80%D0%B8%D1%82%20%D1%84%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D1%8F.jpeg)