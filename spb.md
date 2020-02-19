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

#Normalisation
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