## P12511 [集训队互测 2024] 树上简单求和

### 题意：
给定两棵 $n$ 个节点的树，共用点权，要求支持将第一棵树的路径上的点权加 $k$，和询问第二棵树的路径点权和。
### 思路：
首先想到树剖维护树上路径，但是要在两棵不同的树上进行，考虑对 dfn 序分块。

设 $val_i$ 表示第二棵树 dfn 序为 $i$ 的点权，$sum_i$ 表示第 $i$ 块的点权和，$add_i$ 为懒标记，标记第 $i$ 块被整块加了多少。

考虑维护操作一，在第一棵树上树剖求出每条重链，再分块上对每条链进行操作，对于散块，我们把第一棵树的 dfn 序还原回节点编号，再对应到第二棵树的 dfn 序上，更新 $val$ 和 $sum$。对于整块，我们修改 $add$ 的值。

然后考虑操作二，还是先在第二棵树上树剖求出重链，然后散块加 $val$，整块加 $sum$，可是这样我们无法加上 $add$ 的贡献。考虑引入 $ap_{i,j}$ 表示在第二棵树上的根到 $i$ 的路径上，有多少个点在第一棵树上的 dfn 序属于第 $j$ 块，这可以用一个 dfs 预处理，然后我们在回答询问时枚举每个块，用树上差分求出该路径中有几个点属于该块，乘以 $add$ 来计入贡献中，就做完了。

### 细节：

对 $2^{64}$ 取模只要开 unsigned long long 即可。

$ap_{i,j}$ 如果两维写反了会慢很多。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
int n,m,t,len;
const int N = 2e5+10,B=450,NB=((N+B-1)/B)+50;
ull a[N];
int L[NB],R[NB],pos[N];
unsigned short ap[N][NB];
int l1,l2;
ull val[N],sum[NB],add[NB];
struct node{
    int l,r;
}p1[200],p2[200];
struct tree{
    int dep[N],siz[N],wc[N],fa[N],top[N],dfn[N],rdfn[N],tot;
    vector<int>g[N];
    void dfs(int x,int f){
        dep[x]=dep[f]+1;
        fa[x]=f;
        siz[x]=1;
        for(auto v:g[x]){
            if(v==f)continue;
            dfs(v,x);
            siz[x]+=siz[v];
            if(siz[v]>siz[wc[x]])wc[x]=v;
        }
    }
    void dfs2(int x,int t){
        dfn[x]=++tot;
        rdfn[tot]=x;top[x]=t;
        if(wc[x]){
            dfs2(wc[x],t);
            for(auto v:g[x]){
                if(v!=fa[x]&&v!=wc[x]){
                    dfs2(v,v);
                }
            }
        }
    }
    void gtpath(int x,int y,node *p,int &len){
        while(top[x]!=top[y]){
            if(dep[top[x]]<=dep[top[y]])swap(x,y);
            p[++len]={dfn[top[x]],dfn[x]};
            x=fa[top[x]];
        }
        p[++len]={min(dfn[x],dfn[y]),max(dfn[x],dfn[y])};
    }
    int lca(int x,int y){
        while(top[x]!=top[y]){
            if(dep[top[x]]<=dep[top[y]])swap(x,y);
            x=fa[top[x]];
        }
        if(dep[x]<dep[y])return x;
        return y;
    }
}t1,t2;
inline void dfsap(int x,int f){
    for(int i=1;i<=len;i++){
        ap[x][i]+=ap[f][i]+(i==pos[t1.dfn[x]]);
    }
    for(auto v:t2.g[x]){
        if(v==f)continue;
        dfsap(v,x);
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        t1.wc[i]=0;
        t2.wc[i]=0;
    }
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        t1.g[u].push_back(v);
        t1.g[v].push_back(u);
    }
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        t2.g[u].push_back(v);
        t2.g[v].push_back(u);
    }
    t1.dfs(1,0);t1.dfs2(1,1);
    t2.dfs(1,0);t2.dfs2(1,1);
    t=B;
    len=(n+t-1)/t;
    for(int i=1;i<=len;i++){
        L[i]=(i-1)*t+1;
        R[i]=min(i*t,n);
    }
    if(R[len]<n)len++,L[len]=R[len-1]+1,R[len]=n;
    for(int i=1;i<=len;i++){
        for(int j=L[i];j<=R[i];j++){
            pos[j]=i;
        }
    }
    dfsap(1,0);
    for(int i=1;i<=n;i++){
        val[t2.dfn[i]]+=a[i];
        sum[pos[t2.dfn[i]]]+=a[i];
    }
    while(m--){
        int x,y;
        ull k;
        cin>>x>>y>>k;
        l1=0;l2=0;
        if(k){
            t1.gtpath(x,y,p1,l1);
            for(int i=1;i<=l1;i++){
                int l=p1[i].l,r=p1[i].r;
                int p=pos[l],q=pos[r];
                if(p==q){
                    for(int i=l;i<=r;i++){
                        val[t2.dfn[t1.rdfn[i]]]+=k;
                        sum[pos[t2.dfn[t1.rdfn[i]]]]+=k;
                    }
                }else{
                    for(int i=l;i<=R[p];i++){
                        val[t2.dfn[t1.rdfn[i]]]+=k;
                        sum[pos[t2.dfn[t1.rdfn[i]]]]+=k;
                    }
                    for(int i=p+1;i<=q-1;i++){
                        add[i]+=k;
                    }
                    for(int i=L[q];i<=r;i++){
                        val[t2.dfn[t1.rdfn[i]]]+=k;
                        sum[pos[t2.dfn[t1.rdfn[i]]]]+=k;
                    }
                }
            } 
        }
       
        t2.gtpath(x,y,p2,l2);
        ull ans=0;
        for(int i=1;i<=l2;i++){
            int l=p2[i].l,r=p2[i].r;
            int p=pos[l],q=pos[r];
            if(p==q){
                for(int i=l;i<=r;i++)ans+=val[i];
            }else{
                for(int i=l;i<=R[p];i++)ans+=val[i];
                for(int i=p+1;i<q;i++)ans+=sum[i];
                for(int i=L[q];i<=r;i++)ans+=val[i];
            }
        }
        int lc=t2.lca(x,y);
        for(int i=1;i<=len;i++){
            ull cnt=0;
            if(add[i]){
                cnt=ap[x][i]+ap[y][i]-ap[lc][i]-ap[t2.fa[lc]][i];
                ans+=cnt*add[i];
            }
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```
