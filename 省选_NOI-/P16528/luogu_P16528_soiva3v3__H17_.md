## 题目分析

一开始以为是糖题。我当时想着，直接用一个 0/1 Trie 或者权值线段树就拿下了。考虑为了配对拆开原有的配对贡献不为正，所以直接把没匹配的数扔进去查询就行。时间复杂度 $O(n\log V)$，空间很大。

然后发现爆了，常数和复杂度都很垃圾。

但是这和普通的异或查询不同的是这个题 $m$ 不变，其实是我们小题大做了（其实也可以认为这个题也许对不会这两个数据结构的小朋友更友好）。

在 $m$ 二进制中第一个 $1$ 出现的位置记为 $x$。首先容易发发现，$x$ 之前所有位置必须一致。同时可以发现一个**关键性质：第 $x$ 位如果一致那这两个数一定可以匹配**。也就是说当前剩余的数中不存在这样的数对，也就是 $\lfloor\frac{a_i}{2^x}\rfloor$ 两两不同，那就是这两个东西可以映射。又由于 $x$ 之前必须一致，所以只需要查两个位置，开桶存储即可。

时间复杂度 $O(n)$ 应该是严格的，空间复杂度 $O(m)$，但是只会用其中 $O(n)$ 个位置。

## 代码

```cpp
#include<bits/stdc++.h>
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
#define putchar putchar_unlocked
using namespace std;
constexpr int V=1e8+2;
char buf[1<<21+1],*p1=buf,*p2=buf;
__inline void read(int&x){
    char ch=getchar();
    x=0;
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return;
}
int n,m,x,buc[V];
vector<int>vals;
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    read(n),read(m);
    x=__lg(--m);
    for(int a,fl;n;n--){
        read(a);
        vals.push_back(a);
        fl=(buc[a>>x]||(buc[(a>>x)^1]&&(buc[(a>>x)^1]^a)<=m)),buc[a>>x]=a;
        if(fl){
            putchar('Y');
            for(auto p:vals)
                buc[p>>x]=0;
            vals.clear();
        }
        else
            putchar('N');
    }
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
