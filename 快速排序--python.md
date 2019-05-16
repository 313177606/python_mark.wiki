# 实现快速排序方式

``````
from random import randint
import timeit

def quick_sort(array):
    if len(array) <= 1:
        return array
    less = []
    greater = []
    pivot = array.pop()

    for x in array:
        if x < pivot:
            less.append(x)
        else:
            greater.append(x)
    return quick_sort(less) + [pivot] + quick_sort(greater)


array = [randint(-10000000, 1000000) for x in range(1000)]

A = sorted(array)
B = quick_sort(array)

# timeit.Timer(sorted(array)).timeit()
# timeit.Timer(quick_sort(array)).timeit()

for i in range(len(array)):
    if A[i] != B[i]:
        print('not equel!')
        print('index are: {index}'.format(index=i))
        print(A[i], B[i])
        break
else:
    print('yes')

print(A)

``````

