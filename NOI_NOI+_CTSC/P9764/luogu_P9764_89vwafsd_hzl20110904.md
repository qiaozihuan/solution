# 解题思路

## 获取间隔

对每根绳子 $i$，记：

- $l_i = p_{i,1}$：第一个节点到左端的距离；
- $r_i=s_i-p_{i,m_i}$：最后一个节点到右端的距离。

设拼接后所有相邻节点的间距为 $d$。

当绳子 $i$ 后面接绳子 $j$ 时，绳子 $i$ 的最后一个节点与绳子 $j$ 的第一个节点之间的距离是 $r_i+l_j$，它必须等于 $d$，即 $r_i+l_j=d$。

而这个 $d$ 在存在一个 $m_i>1$ 时可以直接确定。

那所有的 $m_i$ 都为 $1$ 怎么办呢？此时考虑贪心最优匹配，肯定是最大的一个 $r_i$ 去跟最小的 $l_j$ 去连。但万一它们有的被赶到左右两端（即不连其他节点）了呢？因此我们还要考虑第二大的 $r_i$ 去跟第二小的 $l_i$ 连、最大的 $r_i$ 去跟第二小的 $l_i$ 连、第二大的 $r_i$ 去跟最小的 $l_i$ 连共四种情况。~~有点乱~~。

转人工：总之就是考虑前两大的 $r_i$ 去跟前两小的 $l_i$ 连，两两匹配共 $4$ 种情况，用得到的 $d$ 值去验证是否能连。

怎么验证呢？就是要看所有绳子是否能根据这个 $d$ 值连成一条线。这条连起来的线有点像路径，是的，就是**欧拉路径**。

## 欧拉路径

把每根绳子 $i$ 看成一条**有向边** $l_i\;\longrightarrow\;(d-r_i)$。

走完这条边后到达 $d-r_i$，而根据连接条件，它恰好等于下一根绳子的 $l_j$，于是可以无缝衔接。

这样问题就变成了：在图中找一条恰好经过每条边一次的路径，也就是**欧拉路径**。

接下来讲如何用是否存在欧拉路径来验证该 $d$ 合法。

对每个候选 $d$：

1. **收集节点**：所有 $l_i$ 与 $d-r_i$，去重排序。
2. **建图**：对每根绳子 $i$，连边 $l_i\to(d-r_i)$，同时统计入度 $in$ 与出度 $out$。
3. **判定欧拉路径条件**：
   - 所有节点满足 $|in-out|\le 1$；
   - 至多一个节点满足 $out=in+1$（起点）；
   - 若无起点，则任选一个出度非零的点作为起点（欧拉回路）。
4. **Hierholzer 算法**：从起点 DFS，每条边只走一次，边是后序加入答案的，输出时逆序。
5. 若路径包含 $n$ 条边，说明找到合法方案，输出答案并结束程序。

# 复杂度分析

每个候选 $d$ 需要 $O(n \log n)$（排序+建映射+DFS），候选数至多 $4$，所以总复杂度 $O(n\log n)$，空间 $O(n)$。

::::success[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=2e5+10;
int n,m[maxn],s[maxn],k,b[maxn],ll[maxn],rr[maxn],in[maxn],cur[maxn];
struct p{int l,r;}a[maxn];
bool vis[maxn];
struct edge{int v,id;};
vector<edge>g[maxn];
vector<int>ans;

void dfs(int x){
    while(cur[x]<g[x].size()){
        edge y=g[x][cur[x]++];
        if(vis[y.id])continue;
        vis[y.id]=1;
        dfs(y.v);
        ans.push_back(y.id);
    }
}

void work(int lim){
    memset(in,0,sizeof in);
    memset(cur,0,sizeof cur);
    memset(vis,0,sizeof vis);
    ans.clear();
    map<int,int>mp;
    for(int i=1;i<=n;i++)b[i*2]=a[i].l,b[i*2-1]=lim-a[i].r;
    sort(b+1,b+n+n+1);
    int len=unique(b+1,b+n+n+1)-b-1;
    for(int i=1;i<=len;i++)g[i].clear();
    for(int i=1;i<=len;i++)mp[b[i]]=i;
    for(int i=1;i<=n;i++){
        int u=mp[a[i].l],v=mp[lim-a[i].r];
        g[u].push_back({v,i});
        in[v]++;
    }
    int st=0;
    for(int i=1;i<=len;i++){
        if(abs(in[i]-(int)g[i].size())>1)return;
        if(in[i]==g[i].size()-1){
            if(st)return;
            st=i;
        }
    }
    if(!st)while(g[++st].empty());
    dfs(st);
    if(ans.size()!=n)return;
    cout<<"Yes\n";
    for(int i=ans.size()-1;i>=0;i--)cout<<ans[i]<<" ";
    exit(0);
}

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>m[i]>>s[i];
        int l,r,last=0;
        for(int j=1;j<=m[i];j++){
            int x;cin>>x;
            if(j==1)l=x;
            if(j==m[i])r=s[i]-x;
            if(j>1){
                int t=x-last;
                if(k){if(k!=t){cout<<"No";return 0;}}
                k=t;
            }
            last=x;
        }
        a[i]={l,r},ll[i]=b[i*2]=l,rr[i]=b[i*2-1]=r;
    }
    if(n==1){cout<<"Yes\n1";return 0;}
    if(k)work(k);
    else{
        sort(ll+1,ll+n+1);
        sort(rr+1,rr+n+1);
        work(ll[1]+rr[n]);
        work(ll[2]+rr[n]);
        work(ll[1]+rr[n-1]);
        work(ll[2]+rr[n-1]);
    }
    cout<<"No";
    return 0;
}
