为什么没有人写 $O(k2^k)$ 的做法？

首先证明一个结论：当 $k\ge \sqrt{n}$ 的时候，一定是 Daniel 赢。

证明如下。钦定根的深度为 $0$，显然我们不需要考虑所有深度 $\ge k$ 的节点以及没有深度 $\ge k$ 的子孙的节点。我们现在要标记上 $k$ 个节点使得从根到任何一个叶子的路径上都有点被标记。

根据贪心，我们可以知道，第 $i$ 次一定会标记第 $i$ 层的某个节点，同时每一次至少会额外使得一个叶子到根的路径上有节点被标记（否则就说明所有的叶子到根的路径都被标记过了）。

考虑最劣的情况，每次只能堵住一个节点，这样的构造是 $k$ 条一段以 $1$ 为端点的长为 $k$ 的链。这样的树的节点数是 $k^2+1$ 个。

也就意味着所有节点数 $\le k^2+1$ 的树一定是 Daniel 赢，也就是 $n\le k^2+1$，即 $k\ge \sqrt{n}$ 的时候，Daniel 一定赢。

也就是可以认为 $k\ge 20$ 的时候，一定是 Daniel 赢。

现在我们的 $k\le 19$ 了，考虑这是如何判断 Daniel 是否能赢。

我们还是可以按照上面给出的方式将树上所有深度 $\ge k$ 的节点以及没有深度 $\ge k$ 的子孙的节点删去。将新树 dfs 一遍，将所有的叶子按照 dfs 序重标号，则每一个节点的所有叶子子孙将会对应一段区间 $[L_i,R_i]$。

假设一共有 $cnt$ 个叶子。

我们现在需要在每一个深度中选择一个节点，使得他们的交是 $[1,cnt]$。

考虑状压 + 贪心，记 $f_S$ 表示从 $S$ 这些深度中每层选择一个节点，最大的可能的 $t$，使得这些节点对应区间的交包含 $[1,t]$。

如果有一个 $f_S=cnt$ 则说明 Daniel 赢。

考虑转移，找到 $i\notin S$，找到深度为 $i$ 且包含编号为 $f_S+1$ 的叶子的节点 $u$，它对应的叶子区间为 $[L_u,R_u]$，则 $f_{S\cup \{i\}}\gets \max\{f_{S\cup \{i\}},R_u\}$。

考虑这个贪心为什么是对的，对于 $i\ge j$，任何一层中，$i$ 对应的 $R_u$ 一定比 $j$ 对于的 $R_u'$ 大。所以这个贪心很对。

现在这个做法是本题最快解，是次快的非完隐选手的一半。

```cpp
#include <bits/stdc++.h>
using namespace std;
int Qread()
{
    int x=0;char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=getchar();
    return x;
}
int n,k,st;
vector<int> ed[410];
void add_edge(int u,int v)
{
    ed[u].push_back(v);
    ed[v].push_back(u);
}
int get_max(int &a,int b){if(a<b) a=b;}
int ls[410];
int f[1<<20|5];
int dep[410],L[410],R[410];
int Tr[20][410],ind;
void dfs(int a,int fa)
{
    dep[a]=dep[fa]+1;
    L[a]=ind+1;
    for(int v:ed[a])
        if(v!=fa)
            dfs(v,a);
    if(fa&&ed[a].size()==1&&dep[a]>=k) ++ind;
    R[a]=ind;
    if(dep[a]<=k)
        for(int i=L[a];i<=R[a];i++)
            Tr[dep[a]][i]=R[a];
}
int main()
{
    n=Qread(),k=Qread();
    for(int i=1;i<n;i++)
        add_edge(Qread(),Qread());
    if(k>=20)
    {
        printf("DA");
        return 0;
    }
    dep[0]=-1;
    dfs(1,0);

    st=1<<k;
    for(int S=0;S<st;S++)
    {
        if(f[S]==ind)
        {
            printf("DA");
            return 0;
        }
        for(int i=1;i<=k;i++)
            if(!(S&(1<<i-1)))
                get_max(f[S|(1<<i-1)],Tr[i][f[S]+1]);
    }
    printf("NE");
    return 0;
}
```
