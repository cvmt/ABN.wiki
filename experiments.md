Baseline

CIFAR-10 Model|Best Precision|bn type|batch size
--------------|--------------|------|------
32 layer|92.5%|bn|128
110 layer|93.6%|bn|128
164 layer bottleneck|94.5%|bn|128
1001 layer bottleneck|94.9%|bn|128
28-10 wide|95%|bn|128

CIFAR-100 Model|Best Precision|Steps
---------------|--------------|-----
32 layer|68.1%|~45k
110 layer|71.3%|~60k
164 layer bottleneck|75.7%|~50k
1001 layer bottleneck|78.2%|~70k
28-10 wide|78.3%|~70k
 

Comparision

CIFAR-10 Model|Best Precision|bn type|batch size
--------------|--------------|------|------
16-2* wide|93.6%|bn|128
16-2* wide|92.7%|bn|16

CIFAR-100 Model|Best Precision|bn type|batch size
--------------|--------------|------|------
16-2* wide||bn|128
16-2* wide|71.1%|bn|16
16-2* wide|72.1%/ 71.7%|fast_avg_bn|16
16-2* wide|68.4%|bn|8
16-2* wide|58.34%|bn|4



CIFAR-10 Model|Best Precision|bn type|op type|batch size
--------------|--------------|------|------|------
16-2* wide|91.6%|average_bn|ADAM|32