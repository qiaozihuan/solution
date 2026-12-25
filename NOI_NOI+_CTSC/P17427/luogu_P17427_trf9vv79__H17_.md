## 题目分析

考虑暴力怎么做。考虑删每一个点都做一遍。设 $f_{u,i}$ 表示 $1\to u$ 此时重量对 $k$ 取余的结果是 $i$ 的最大价值。由于这是一个 DAG，所以可以直接拓扑 DP。

由于每条路径都是拓扑序递增的。所以每次删除一个点之后合法路径是由左边的前缀和右边的后缀拼起来形成的。

于是把暴力的那个 DP 在照猫画虎的反着搞一个：$g_{u,i}$ 表示 $u\to n$ 类似的值。这个拓扑序中反着做。

考虑枚举每一条边作为连接左右两部分的边，假设 $(u,v)$ 这个边在拓扑序上两端点对应 $a,b$，那么就可以对 $[a+1,b-1]$ 这些点都与 $u,v$ 拼起来的答案取更优。这个可以线段树做。注意考虑只存在前缀或只存在后缀的情况。

时间复杂度 $O(T(n+m\log n))$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=1e5+1,K=100,p=1e9+7;
int T,n,m,k,t,ind[N],pt[N],pos[N],tot,rt;
array<int,2>a[N],f[N][K],g[N][K];
vector<int>e[N],r[N];
vector<array<int,2> >edges;
struct SgtNode{
    int l,r,ls,rs;
    array<int,2>val;
    SgtNode(int l=0,int r=0):l(l),r(r){}
}tr[N<<1];
void clear(){
    edges.clear();
    for(int i=1;i<=n;i++){
        e[i].clear(),r[i].clear();
        for(int j=0;j<k;j++)
            f[i][j]=g[i][j]={0,0};
    }
    tot=0;
    return;
}
void build(int l,int r,int&cur){
    tr[cur=(++tot)]=SgtNode(l,r);
    if(l==r)
        return;
    int mid=midpoint(l,r);
    build(l,mid,tr[cur].ls),build(mid+1,r,tr[cur].rs);
    return;
}
void addp(int cur,array<int,2>val){
    if(tr[cur].val[0]<val[0])
        tr[cur].val=val;
    else if(tr[cur].val[0]==val[0])
        (tr[cur].val[1]+=val[1])%=p;
    return;
}
void pushdown(int cur){
    if(!tr[cur].val[0])
        return;
    addp(tr[cur].ls,tr[cur].val),addp(tr[cur].rs,tr[cur].val);
    tr[cur].val={0,0};
    return;
}
void modify(int l,int r,array<int,2>val,int cur){
    if(l<=tr[cur].l&&tr[cur].r<=r)
        return addp(cur,val);
    int mid=midpoint(tr[cur].l,tr[cur].r);
    pushdown(cur);
    if(l<=mid)
        modify(l,r,val,tr[cur].ls);
    if(mid<r)
        modify(l,r,val,tr[cur].rs);
    return;
}
array<int,2>query(int pos,int cur){
    if(tr[cur].l==tr[cur].r)
        return tr[cur].val;
    int mid=midpoint(tr[cur].l,tr[cur].r);
    pushdown(cur);
    if(pos<=mid)
        return query(pos,tr[cur].ls);
    else
        return query(pos,tr[cur].rs);
}
void tsort(){
    queue<int>q;
    int cur=0;
    for(int i=1;i<=n;i++)
        if(!ind[i])
            q.push(i);
    while(!q.empty()){
        int u=q.front();
        q.pop();
        pt[++cur]=u;
        for(auto v:e[u])
            if(!(--ind[v]))
                q.push(v);
    }
    for(int i=1;i<=n;i++)
        pos[pt[i]]=i;
    return;
}
void dp(){
    f[1][a[1][0]%k]={a[1][1],1},g[n][a[n][0]%k]={a[n][1],1};
    for(int i=1;i<=n;i++)
        for(int tt=0;tt<k;tt++){
            auto[val,cnt]=f[pt[i]][tt];
            if(!val)
                continue;
            for(int ntt;auto j:e[pt[i]]){
                ntt=(tt+a[j][0])%k;
                if(f[j][ntt][0]<val+a[j][1])
                    f[j][ntt]={val+a[j][1],cnt};
                else if(f[j][ntt][0]==val+a[j][1])
                    (f[j][ntt][1]+=cnt)%=p;
            }
        }
    for(int i=n;i>=1;i--)
        for(int tt=0;tt<k;tt++){
            auto[val,cnt]=g[pt[i]][tt];
            if(!val)
                continue;
            for(int ntt;auto j:r[pt[i]]){
                ntt=(tt+a[j][0])%k;
                if(g[j][ntt][0]<val+a[j][1])
                    g[j][ntt]={val+a[j][1],cnt};
                else if(g[j][ntt][0]==val+a[j][1])
                    (g[j][ntt][1]+=cnt)%=p;
            }
        }
    return;
}
void task(){
    clear();
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>a[i][0]>>a[i][1];
    for(int i=1,u,v;i<=m;i++){
        cin>>u>>v;
        e[u].push_back(v),r[v].push_back(u);
        edges.push_back({u,v});
        ind[v]++;
    }
    cin>>k>>t;
    tsort(),dp();
    build(1,n,rt);
    if(pos[1]!=1)
        modify(1,pos[1]-1,g[1][t],rt);
    if(pos[n]!=n)
        modify(pos[n]+1,n,f[n][t],rt);
    for(auto[u,v]:edges){
        if(pos[u]+1>pos[v]-1||pos[u]<pos[1]||pos[v]>pos[n])
            continue;
        array<int,2>cur={0,0};
        for(int i=k-1,j=(t-i+k)%k,val,cnt;i>=0;i--,(++j)%=k){
            val=f[u][i][0]+g[v][j][0],cnt=f[u][i][1]*g[v][j][1]%p;
            if(!f[u][i][0]||!g[v][j][0])
                continue;
            if(val>cur[0])
                cur={val,cnt};
            else if(val==cur[0])
                (cur[1]+=cnt)%=p;
        }
        modify(pos[u]+1,pos[v]-1,cur,rt);
    }
    for(int i=1;i<=n;i++){
        auto[val,cnt]=query(pos[i],rt);
        if(!val)
            println("-1");
        else
            println("{} {}",val,cnt);
    }
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
