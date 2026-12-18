list = [1,2,3,4,5,6,7,8,9,10,2,4,9]
duplicate_list = []
for i in list:
    if list.count(i)>1 and not i in duplicate_list:
        duplicate_list.append(i)
print(duplicate_list)
        
