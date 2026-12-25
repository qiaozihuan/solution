模拟赛上的做法，题不错，但是组题入的大样例拉完了，过大样例可以保证你拿到 $\geq0$ 分的分数。

首要目标是把图割成两个或三个连通块。

这个时候先考虑怎么求割边，题目有几个很好的性质：

- 割边若存在，一定在初始 $1\sim n$ 的那条链上（对于一般的无向连通图，割边在任意生成树上，而链一定是本题图中的一棵生成树）。

可以用前缀和处理每条链边被额外边覆盖的次数（对于额外边 $(u,v)$，覆盖第 $u\sim v-1$ 条链边各一次），求出割边，这是容易的。

然后开始分类讨论一下答案的情况。

- 可以分成三个连通块，此时必然有至少两条割边。两条割边的答案是可以累加的，所以把贡献最大和次大的割边求出来就可以了。
- 只有一条割边，割掉这条割边之后，割其他边是无效的。所以是这一条割边的答案。
- 有只被覆盖一次的链边，把这条链边，以及覆盖这条链边的额外边删掉，也可以断为左右两个连通块。
- 考虑删掉两条链边，排除这俩都是割边的情况，此时可以分为两个连通块，其中一个连通块把另一个包围起来。这个时候，额外边不能分别连接两个连通块。和哈希可以处理。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=5e5+5;
mt19937 rnd(time(0));
int n,m,f[N],g[N],ge[N],t;
pii e[N];
int calc(int x){
    return x*(n-x);
}
map<int,vector<int> >mp;
int findEdges(signed _n,vector<signed>A,vector<signed>B){
    n=_n;
    m=A.size();
    fo(i,1,m){
        int u=A[i-1],v=B[i-1];
        if (u>v)
            swap(u,v);
        f[u]++,f[v]--;
        int rd=rnd();
        g[u]+=rd,g[v]-=rd;
    }
    int mx=0,mx2=0,_mx=0,rs=0,c=0;
    fo(i,1,n){
        g[i]+=g[i-1];
        mp[g[i]].push_back(i);
    }
    for (auto _:mp){
        t=0;
        for (auto i:_.sc)
            ge[++t]=i;
        fo(i,1,t){
            int x=lower_bound(ge+1,ge+t+1,ge[i]+(n/2))-ge;
            if (x!=t+1)
                rs=max(rs,calc(ge[x]-ge[i]));
            if (ge[x-1]>ge[i])
                rs=max(rs,calc(ge[x-1]-ge[i]));
        }
    }
    fo(i,1,n-1){
        f[i]+=f[i-1];
        if (!f[i]){
            if (calc(i)>mx)
                mx2=mx,mx=calc(i);
            else if (calc(i)>mx2)
                mx2=calc(i);
        }
        else if (f[i]==1)
            _mx=max(_mx,calc(i));
    }
    rs=max(rs,mx+mx2);
    rs=max(rs,_mx);
    return rs*2;
}
```
