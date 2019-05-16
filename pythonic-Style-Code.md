# 优雅的  pythonic 

``````
一行交换变量 
a, b = b, a 

字符串转换成当前的变量名
locals()[varName]， vars()[varName]， eval(varName)

字符串链接
names = ['Tom', 'Jack', 'Sam']
a='_'.join(names)

循环遍历区间元素
for i in range(6) 
print(i)

索引下标
num_list = [1, 4, 9]
for i, val in enumerate(num_list):
    print(i, '-->', val)
    print(num_list[i])

读文件
with open('render.html') as f:
    data = f.read()
print(data)

查找集合中大于100 的元素
a_set = [1,2,3,4,5,12,3124,5543,123]
b_set = [312,41,532,654,82]
result = [(x, y) for x in a_set for y in b_set if x + y > 100]
print(result)

推导式
odd = [i for i in range(1, 100) if i % 2 == 1]
print(odd)


list 的 正确姿势 
from collections import deque

names = deque(['c', 'd', 'e'])
names.popleft()
names.appendleft('b')
names.append('f')
print(names)

字符串格式化
print('{name} from {country}'.format(name='linhoo', country='china'))


字典遍历正确姿势-生成器
student = {
    'name': 'Tom',
    'age': 18
}

for k, v in student.items():
    print(k, '-->', v)



一行代码启动一个web服务 
python -m SimpleHTTPServer    8080 
python3 -m http.server  8080 


 一行代码实现代码变量值互换
a,b = 1,2 ;  a,b = b,a ; 

一行代码解决Fizzbuzz问题
for x in range(1,101): print("fizz" [ x % 3*4: ] +"buzz"[ x%5*4: ] or x  )
``````
