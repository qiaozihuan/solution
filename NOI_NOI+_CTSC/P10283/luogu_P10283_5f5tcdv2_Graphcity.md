我们把问题放在 01Trie 上进行讨论。我们在每个串的终止位置放置一个棋子，容易发现每次操作相当于让一个棋子往下走一步。限制成立当且仅当所有棋子都分居在不同的叶子结点。

决策有两种：结点 $x$ 不是叶子时，新开一个分叉，让它的祖先 $y$ 上的一个棋子移到分叉处，代价为 $dep_x-dep_y+1$；结点 $x$ 为叶子结点，此时新开两个分叉，一个存放结点 $x$ 上的棋子，一个让它的祖先 $y$ 上的一个棋子移到那儿，代价为 $dep_x-dep_y+2$。

使用小根堆来存储每种决策对应的代价，并用启发式合并来合并两个堆，就可以做到 $O(\sum_{i=1}^n |s_i|\log n)$ 的时间复杂度。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
typedef pair<int,int> Pair;
const int Maxn=1e6;

int n,ans,tot,t[Maxn+5][2],cnt[Maxn+5],dep[Maxn+5];
priority_queue<Pair,vector<Pair>,greater<Pair>> q[Maxn+5];

inline void Insert()
{
    string s; cin>>s; int p=0; for(auto i:s)
    {
        if(!t[p][i-'0']) t[p][i-'0']=++tot,dep[tot]=dep[p]+1;
        p=t[p][i-'0'];
    } cnt[p]++;
}
inline void dfs(int x)
{
    int a=t[x][0],b=t[x][1];
    if(a) dfs(a); if(b) dfs(b);
    if(!a && !b) q[x].emplace(dep[x]+2,1),cnt[x]--;
    else if(!a || !b) swap(q[x],q[a+b]),q[x].emplace(dep[x]+1,2);
    else
    {
        if(q[a].size()<q[b].size()) swap(a,b);
        swap(q[x],q[a]); while(!q[b].empty())
            q[x].push(q[b].top()),q[b].pop();
    }
    while(cnt[x]--)
    {
        auto [k,id]=q[x].top(); q[x].pop(),ans+=(k-dep[x]);
        if(id==1) q[x].emplace(k+1,1),q[x].emplace(k+1,1);
        else q[x].emplace(k+2,1);
    }
}

int main()
{
    cin>>n; For(i,1,n) Insert();
    dfs(0); cout<<ans<<endl;
    return 0;
}
```
