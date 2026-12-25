#### Python 的动态编译真是太好用辣！
由于 Python 是动态强类型语言，所以 ```vars``` 阶段需要定义数据类型，整型直接赋 $0$ 即可，数组直接使用 ```collections.defaultdict(int)``` 即可（数组范围不用管它，题目没有要求验错）；剩下的都是常规的字符串操作了。
#### ```exec()``` 函数，启动！
```python
a='';import collections;t=0;ans_ans_ans=[]
def lt(i,j):return i<j
def gt(i,j):return i>j
def le(i,j):return i<=j
def ge(i,j):return i>=j
def eq(i,j):return i==j
def neq(i,j):return i-j
try:
    while 1:
        b=input()
        if'vars'in b:t+=1;continue
        elif':int'in b:a+=b.strip().replace(':int','=0')+';'
        elif':array'in b:a+=b.strip().replace(':array','=collections.defaultdict(int);"')+'";'
        elif':yosoro'in b:a+=b.replace(':yosoro','ans_ans_ans.append(').strip()+');'
        elif':set'in b:a+=b.replace(',','=').replace(':set','').strip()+';'
        elif'ihu'in b:a+='\n'+'\t'*t+b.strip(' {').replace('ihu','if').replace(',','(',1)+'):\n'+'\t'*(t+1);t+=1
        elif'while'in b:a+='\n'+'\t'*t+b.strip(' {').replace(',','(',1)+'):\n'+'\t'*(t+1);t+=1
        elif'hor'in b:a+='\n'+'\t'*t+b.strip(' {').replace('hor','for').replace(',',' in range(',1)+'+1):\n'+'\t'*(t+1);t+=1
        elif'}'in b:t-=1;a+='\n'+'\t'*t
except:exec(a);print(*ans_ans_ans)
```
