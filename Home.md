Welcome to the 2016fallcp_hw wiki!

2016/10/28

data3 = open("w6_group.txt").read()

group = data3.splitlines()

result_g = []

registered = open("w6_list.txt").read()

registered = registered.splitlines()

for line in group:

    sline = line.split(",")[:-1]

    for m in sline:

        result_g.append(m)

for m in registered:  
            
m是屬於registered的一員

    if m not in result_g: 
        
假如m不在result_g裡

        print(m)    
              
將m列出  

