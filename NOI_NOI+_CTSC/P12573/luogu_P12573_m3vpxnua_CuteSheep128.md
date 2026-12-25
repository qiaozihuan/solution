我是菜狗。我是菜狗。我是菜狗。我是菜狗。我是菜狗。我是菜狗。

好的先考虑做一次，我们先把 trie 树建出来，发现一件事情：考虑 DP，设 $dp_u$ 为这个节点上经考虑这个子树中的数的所有数的情况下的答案。

容易发现这样一个 DP：

$$dp_u=\begin{cases}\max dp_{son}&\text{有两个儿子}\\dp_{son}+2^{m-dep_u}&一个儿子\end{cases}$$

解释一下：如果最高位只有一种的话那么可以控制这位为 $1$，否则这位就是 $0$，终有一边是 $0$，让小的那边变成 $1$ 这样最小值就会最大。

我们又发现加数只会修 $m$ 个节点，配合莫队就 $O(n\sqrt qm)$ 还是很难过去。

这个 DP 就很限制我们能干的事情，我们不妨这样理解：让每个叶子节点往上跳如果没兄弟就加权，问跳到根的权值最大值。

我们就可以分别考虑每个 $a_i$ 的贡献，权值的变化在于有无兄弟。不妨考虑什么时候 $k$ 级祖先会有兄弟。这启发我们纪录 $L_{i,j}$ 表示 在 $a_{[1,i]}$ 的所有数所建立的 trie 树中 $a_i$ 所表示的叶子的 $j$ 级祖先的另一个兄弟的最晚加入时间戳。这是好做的。同理有 $R_{i,j}$。

那么我们就把 $a_i$ 的贡献拆成了 $m^2$ 段，每段的限制形如 $l\in [x_0,x_1),r\in(y_0,y_1]$ 实际具有单调那么写成 $x_0\le l\le r\le y_1$ 也可以。

那么问题变成有若干个带权区间，每次询问包含该区间的最大权区间。这是经典扫描线，恭喜你有 $O(nm^2\log n+q\log n)$ 考虑根号均衡，那么会有 $O(nm^2+q\sqrt n)$。可过。

实际上 trie 树的过程能用一个 map 代替？

```cpp
#include <bits/stdc++.h>
using namespace std;
// #define int long long
struct node{
    int ch[2],low[2];
}v[5000005];
int tot;
int n,m,q;
const int B=350,N=1e5;
long long a[100005],ans[500005];
pair<int,long long>L[100005][50],R[100005][50];
vector<pair<int,int> >vec2[100005];
vector<pair<int,int> >vec[100005];
long long  bm[N/B+5],b[N];
void add(int x,long long y){
    // cout<<x<<" "<<y<<"\n";
    bm[(x-1)/B+1]=max(bm[(x-1)/B+1],y);
    b[x]=max(y,b[x]);
}
long long  query(int x){
    long long ans=0;
    for(int i=1;i<(x-1)/B+1;i++){
        ans=max(ans,bm[i]);
    }
    for(int i=((x-1)/B)*B+1;i<=x;i++){
        ans=max(ans,b[i]);
    }
    return ans;
}
signed main() {
    cin>>n>>q>>m;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r;
        vec[r].push_back({l,i});
    }tot=1;v[1].low[0]=v[1].low[1]=1;
    for(int i=1;i<=n;i++){
        int rt=1;
        for(int j=0;j<m;j++)L[i][j].first=1;
        // cout<<"add\n"<;
        for(int j=m-1;j>=0;j--){
            bool bt=(a[i]>>j)&1;
            if(v[rt].ch[bt]==0){
                v[rt].ch[bt]=++tot; 
                v[v[rt].ch[bt]].low[0]=v[v[rt].ch[bt]].low[1]=1;
            }
            L[i][j].first=v[rt].low[bt^1];
            v[rt].low[bt]=i+1;
            rt=v[rt].ch[bt];
        }
    }
    memset(v,0,sizeof(v));
    tot=1;
    v[1].low[0]=v[1].low[1]=n;
    for(int i=n;i>=1;i--){
        int rt=1;
        for(int j=0;j<m;j++)R[i][j].first=n;
        for(int j=m-1;j>=0;j--){
            bool bt=(a[i]>>j)&1ll;
            if(v[rt].ch[bt]==0){
                v[rt].ch[bt]=++tot;
                v[v[rt].ch[bt]].low[0]=v[v[rt].ch[bt]].low[1]=n;
            }
            // cout<<"rt:"<<rt<<" "<<bt<<"\n";
            v[rt].low[bt]=i-1;
            R[i][j].first=v[rt].low[bt^1];
            rt=v[rt].ch[bt];
        }
    }
    // cout<<"L\n";
    // for(int i=1;i<=n;i++){
    //     for(int j=0;j<m;j++)cout<<L[i][j].first<<" ";
    //     cout<<"\n";
    // }
    // cout<<"R\n";
    // for(int i=1;i<=n;i++){
    //     for(int j=0;j<m;j++)cout<<R[i][j].first<<" ";
    //     cout<<"\n";
    // }
    for(int i=1;i<=n;i++){
        for(int j=0;j<m;j++){
            L[i][j].second=(1ll<<j);
            R[i][j].second=(1ll<<j);
        }
        //{1,2} 1
        //{3,5} 1
        sort(L[i],L[i]+m);
        sort(R[i],R[i]+m,[](pair<int,long long> x,pair<int,long long> y){return x.first>y.first;});
        vec2[R[i][0].first].push_back({i,0});
        for(int j=1;j<m;j++){
            L[i][j].second|=L[i][j-1].second;
            R[i][j].second|=R[i][j-1].second;
            // cout<<"in"<<R[i][j].first<<" "<<
            vec2[R[i][j].first].push_back({i,j});
        }
    }
    for(int i=n;i>=1;i--){
        // cout<<"R:"<<i<<'\n';
        for(int j=0;j<vec2[i].size();j++){
            int id=vec2[i][j].first;
            // cout<<"add "<<vec2[i][j].first<<" "<<vec2[i][j].second<<"\n";
            for(int k=0;k<m;k++)add(L[id][k].first,L[id][k].second&R[id][vec2[i][j].second].second);
        }
        for(int j=0;j<vec[i].size();j++){
            // cout<<"query:"<<vec[i][j].first<<" "<<query(vec[i][j].first)<<"\n";
            ans[vec[i][j].second]=query(vec[i][j].first);}
    }
    for(int i=1;i<=q;i++){
        cout<<ans[i]<<"\n";
    }
    return 0;
}
/*
101
100
011
010
001

*/
```
