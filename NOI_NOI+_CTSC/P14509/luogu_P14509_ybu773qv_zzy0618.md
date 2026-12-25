考虑计算如图箭头所指的点的答案。同色点与所求点的 LCA 相同。

![](https://cdn.luogu.com.cn/upload/image_hosting/92e20x04.png)

对于子树外的点，从 $fa_u$ 到 $u$，贡献没有发生变化，所以答案可以从父节点将自己子树贡献去掉来获得。

对于子树内的点，我们发现每个点 $i$ 本来的 $f(i+d)$ 变成了 $f(i+d-1)$，相当于我们要对子树所有点做一个减一，但是这个 $f$ 使得减一并不好直接做。

考虑这个 $f(x)$ 的形式是将 $x$ 的二进制下按位算贡献，配合这个减一的操作就不由地想起 01-Trie。考虑低位优先插入，`push_up` 是简单的，全局减一是经典的将 $0,1$ 儿子交换，并递归 $1$ 儿子，合并所有儿子的贡献是经典的 01-Trie 合并。

复杂度是 $O(Tn\log n)$

```cpp
#include<bits/stdc++.h>
#define eb emplace_back
using namespace std;
const int N=2e5+5,M=1e7;
int T,n,r,P;
int rt[N],ch[M][2],tot;
int tmp[N],tag[N];
int a[21][2],val[M],ans[N];
vector<int>e[N];
void push_up(int p,int d){
    val[p]=(1ll*val[ch[p][0]]*a[d][0]+1ll*val[ch[p][1]]*a[d][1])%P;
}void insert(int&p,int x,int d){
    if(!p)p=++tot;
    if(d>20){++val[p];return;}
    if(x>>d&1)insert(ch[p][1],x,d+1);
    else insert(ch[p][0],x,d+1);
    push_up(p,d);
}void suf(int p,int d){
    swap(ch[p][0],ch[p][1]);
    if(ch[p][1])suf(ch[p][1],d+1);
    push_up(p,d);
}int merge(int x,int y,int d){
    if(!x||!y)return x|y;
    ch[x][0]=merge(ch[x][0],ch[y][0],d+1);
    ch[x][1]=merge(ch[x][1],ch[y][1],d+1);
    push_up(x,d);return x;
}void dfs1(int u,int fa,int dep){
    for(int v:e[u])
        if(v!=fa)
            dfs1(v,u,dep+1),
            suf(rt[v],0),
            tmp[v]=val[rt[v]],//记录自己对父节点的贡献。
            rt[u]=merge(rt[u],rt[v],0);
    insert(rt[u],u+dep,0);
    ans[u]=val[rt[u]];
}void dfs2(int u,int fa){
    for(int v:e[u])
        if(v!=fa){
            tag[v]=((tag[u]+ans[u]-tmp[v])%P+P)%P;
            dfs2(v,u);
        }
}void solve(){
    cin>>r>>P;
    for(int i=0;i<=20;++i)
        cin>>a[i][0];
    for(int i=0;i<=20;++i)
        cin>>a[i][1]; 
    dfs1(r,0,1),dfs2(r,0);
    long long res=0;
    for(int i=1;i<=n;++i)
        res^=1ll*(ans[i]+tag[i])%P*i;
    cout<<res<<'\n';
    for(int i=1;i<=n;++i)
        rt[i]=ans[i]=tag[i]=0;
    for(int i=1;i<=tot;++i)
        val[i]=ch[i][0]=ch[i][1]=0;
    tot=0;
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1,u,v;i<n;++i)
        cin>>u>>v,e[u].eb(v),e[v].eb(u);
    for(cin>>T;T;--T)solve();
    return 0;
}
```
