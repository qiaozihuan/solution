扫描线做法来一个简单点的维护方法。

### 题意：
有 $n$ 个点，相邻两个点之间有一条道路，每个点上有一些钥匙，每条道路要求你有每个钥匙才能通行，问你是否可以从一个点到另一个点。

### 做法：
首先，显然每个点可以通行的是一个区间的点，我们考虑把每个点管辖区间都求出来。

我们考虑从左往右扫描线，维护每个可以到达当前右端点的点，称为可行点。并且维护可行点可以到达的最左的左端点。

我们考虑从左往右 $i$ 到 $i+1$ 时如何更新，分为这条道路和新加的点 $i+1$，我们分开讨论一下。

- 我们发现这条道路如果想要打开，必须要满足一个可行点和最左到达的左端点区间中有这条道路的钥匙，我们发现对于所有可行点中，这显然是一个后缀，我们可以每次直接暴力把这些点删去，并且更新这些点。这个可以直接用并查集维护可行点，并且暴力往前跳。

- 我们考虑 $i+1$ 给的钥匙可以打开前面哪些关闭的道路，发现是一个道路之后第一个有这把钥匙的地方为 $i+1$ 的道路，证明显然，这个我们可以用一个并查集维护可以到达的最左端点。

这样就可以找出每个点的区间，时间复杂度为 $O(n \log n)$，瓶颈在并查集。

### 代码：
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
using namespace std;
const int MAXN=5e5+10;
vector<int>v[MAXN];
int n,a[MAXN];
struct DSU{
    int fa[MAXN];
    void init(){iota(fa,fa+1+n,0);}
    int find(int x){return (fa[x]==x?x:(fa[x]=find(fa[x])));}
    void merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y) return ;
        fa[x]=y;
    }
}dsu1,dsu2;
int L[MAXN],R[MAXN];
int pre[MAXN],nxt[MAXN];
vector<int>Add[MAXN];
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    cin>>n;dsu1.init();dsu2.init();
    for(int i=1;i<n;i++) cin>>a[i];
    for(int i=1;i<=n;i++){
        int len;cin>>len;
        while(len--){
            int x;cin>>x;
            v[x].push_back(i);
        }
    }
    for(int i=1;i<n;i++){
        auto pos=upper_bound(v[a[i]].begin(),v[a[i]].end(),i);
        if(pos!=v[a[i]].begin()) pre[i]=*(--pos);
        else pre[i]=0;
        pos=upper_bound(v[a[i]].begin(),v[a[i]].end(),i);
        if(pos!=v[a[i]].end()) Add[*pos].push_back(i);
    }
    for(int i=1;i<=n+1;i++){
        int now=i-1;
        while(1){
            now=dsu2.find(now);
            if(dsu1.find(now)>pre[i-1]){
                R[now]=i-1;L[now]=dsu1.find(now);
                dsu2.merge(now,now-1);
            }else break;
        }for(int x:Add[i]) dsu1.merge(x+1,x);
    }
    int m;cin>>m;
    while(m--){
        int x,y;cin>>x>>y;
        if(L[x]<=y&&y<=R[x]) cout<<"YES"<<'\n';
        else cout<<"NO"<<'\n';
    }
    return 0;
}
```
