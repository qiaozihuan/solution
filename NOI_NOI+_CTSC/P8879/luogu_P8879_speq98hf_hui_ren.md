## 『STA - R1』Crossnews 题解

### 题意简述

给出了一个长度为 $n$ 的序列 $a$，我们要找到一个序列 $b$，长度同样为 $n$，**且单调不递减**，并且使得下面表达式的值尽可能小。
$$
\sum_{i=1}^{n}{b_i(b_i-a_i)}
$$
输出表达式的最小值即可。

### 思路解析

首先我们对这个式子进行变形，去括号：
$$
\sum_{i=1}^{n}{b_i^2-a_ib_i}
$$
添项，准备配方：
$$
\sum_{i=1}^{n}{b_i^2-a_ib_i}+\frac{a_i^2}{4}-\frac{a_i^2}{4}
$$
配方：
$$
\sum_{i=1}^{n}{(b_i-\frac{a_i}{2})^2-\frac{a_i^2}{4}}
$$
求和符号分配：
$$
\sum_{i=1}^{n}{(b_i-\frac{a_i}{2})^2-\sum_{i=1}^{n}\frac{a_i^2}{4}}
$$
观察这个式子，注意到减数是给定的，所以我们需要让前面的 $\sum_{i=1}^{n}{(b_i-\frac{a_i}{2})^2}$ 最小，为了后文方便，我们定义 $c_i$ 为 $\frac{a}{2}$。

经过刚刚的转化，这个问题就变成了在 $b_1 \le b_2 \le \cdots \le b_n$ 的条件下，如何让 $\sum_{i=1}^{n}{(b_i-c_i)^2}$ 最小，只要求得这个，就问题迎刃而解了。

很明显，这是经典的保序回归问题，解法就是 PAVA。

### 介绍 PAVA

简单介绍一下 PAVA，PAVA 的做法是将整个序列划分成若干块，每块内的 $b$ 全部取这块内 $c$ 的平均值。从左往右扫描，初始时每个元素自成一块。

再从左往右扫描的过程中，由于要保证 $b$ 序列的单调不递减性，所以，如果一个块的均值小于它左边块的均值，那么就需要把它们合并成一个块，来销毁这个逆序对。

注意：**合并之后，可能会产生新的逆序对，所以需要反复检验，往前合并，直到整个序列单调不递减**。

问题来了：**如何实现反复检验？**

我们可以用栈来维护，每个新元素作为一个独立的块入栈，**立刻**检验栈顶和栈的第二位是否在入栈后违反单调性，如果违反了，那么就把栈顶的和在栈第二位的块合并，然后继续检验，直到栈里的元素只剩一个或者栈顶和栈的第二位不违反单调性。

这样子，跑完一遍 PAVA 以后，我们就构造出了一个 $b$ 序列，然后按照这个 $b$ 序列算结果即可。

### C++ 代码
```cpp
#include<iostream>
#include<vector>
#include<utility>
#include<iomanip>
using namespace std;
int n,idx;
vector<double> a,b;
vector<pair<double,int>> stk;
double ans;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>n;
    a.resize(n);
    b.resize(n);
    for(int i=0;i<n;i++)
    {
        cin>>a[i];
    }
    for(int i=0;i<n;i++)
    {
        stk.push_back(make_pair(a[i]/2.0,1));
        while(stk.size()>=2)
        {
            if(stk[stk.size()-2].first/stk[stk.size()-2].second<=stk[stk.size()-1].first/stk[stk.size()-1].second) break;
            stk[stk.size()-2]=make_pair(stk[stk.size()-2].first+stk[stk.size()-1].first,stk[stk.size()-2].second+stk[stk.size()-1].second);
            stk.pop_back();
        }
    }
    for(auto p:stk)
    {
        for(int i=0;i<p.second;i++,idx++)
        {
            b[idx]=p.first/p.second;
        }
    }
    for(int i=0;i<n;i++)
    {
        ans+=b[i]*(b[i]-a[i]);
    }
    cout<<fixed<<setprecision(7)<<ans;
    return 0;
}
```
~~本人的码风可能不太好，请见谅。~~

> 声明：本题解并非本人**独立完成**，中途有生成式 AI 帮助，~~毕竟你也不能指望一个还没打入门组蒟蒻独立写完一篇省选的题解~~，但是保证本人的贡献绝对远大于生成式人工智能。
