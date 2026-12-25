出题人题解。

考虑下面这种重构树方式：

按 $t_i$ 从大到小枚举每一个点，并枚举它的所有出边。假设枚举 $i$ 时找到点 $j$ 与点 $i$ 相邻，若 $j$ 已经被枚举过，则在重构树中在 $i$ 与 $j$ 所在连通块目前的根节点之间连一条边，使 $i$ 成为它们新的根节点。

这样重构出的树的好处是：任意两点的 LCA 的权值为原树上两点间点权最小的点的权值。

之后考虑枚举 LCA，也就是原树中的 $x$ 点，那么需要找到以它为 LCA 的路径中一端的 $v$ 小于等于自己，一端的 $v$ 大于等于自己的数量。

可以给每个儿子都跑出来这两个东西，然后枚举儿子，考虑它贡献路径的一端，把剩下的儿子对另一端的贡献求和（显然可以用总和减掉这一个子树）乘过来，对于每个儿子求和即可。注意有些实现可能还要加上以本身作为 LCA 的直上直下的路径对答案的贡献以及自己到自己的路径对答案的贡献。

此外，一些实现还要注意 $(i,j)$ 与 $(j,i)$ 的重复贡献与未能贡献的问题。

至于如何算出子树中 $\leq v$ 或者 $\geq v$ 的值的数量，可以直接拍平树到 DFS 序上做主席树，也可以离线后对 $2n$ 个询问进行 dsu on tree。做法很多，这里不再细讲。

-------------

下面是 std。

```cpp
int n;
int t[N],v[N];
pii rec[N];
vector <int> p[N];
vector <int> r[N];
int f[N];
bool vis[N];
int finder(int x){
    if(f[x]!=x) f[x]=finder(f[x]);
    return f[x];
}
int tot;
int dfn[N],siz[N];
int rv[N];
vector <int> tmp;
void dfs(int x,int fa){
    tot++;
    siz[x]=1;
    dfn[x]=tot;
    rv[tot]=v[x];
    for(auto y:r[x]){
        if(y==fa) continue;
        dfs(y,x);
        siz[x]+=siz[y];
    }
}
int rt[N];
#define mid (l+r>>1)
struct pre_sgt{
    int tot;
    int ls[N*80],rs[N*80],sum[N*80];
    void insert(int &rt,int las,int l,int r,int d){
        if(!rt){
            tot++;
            rt=tot;
        }
        sum[rt]=sum[las]+1;
        if(l==r) return;
        if(d<=mid){
            insert(ls[rt],ls[las],l,mid,d);
            rs[rt]=rs[las];
        }
        else{
            insert(rs[rt],rs[las],mid+1,r,d);
            ls[rt]=ls[las];
        }
    }
    int query(int p,int l,int r,int ml,int mr){
        if(ml<=l&&r<=mr) return sum[p];
        int ans=0;
        if(ml<=mid) ans+=query(ls[p],l,mid,ml,mr);
        if(mid<mr) ans+=query(rs[p],mid+1,r,ml,mr);
        return ans;
    }
} T;
#undef mid
int stquery(int tt,int l,int r){
    return T.query(rt[dfn[tt]+siz[tt]-1],1,n,l,r)-T.query(rt[dfn[tt]-1],1,n,l,r);
}
ll ans;
int ol[N];
void calc(int x,int fa){
    ll sum=0;
    for(auto y:r[x]){
        if(y==fa) continue;
        calc(y,x);
        ol[y]=stquery(y,rv[dfn[x]],n);
        sum+=ol[y];
    }
    for(auto y:r[x]){
        ans+=1ll*stquery(y,1,rv[dfn[x]])*(sum-ol[y])*x;
    }
    ans+=1ll*(siz[x]-1)*x+1ll*stquery(x,rv[dfn[x]],rv[dfn[x]])*x;
}
int main(){
    ios::sync_with_stdio(false);
    cin>>n;
    fr1(i,1,n) cin>>t[i];
    fr1(i,1,n) cin>>v[i];
    fr1(i,2,n){
        int u,v;
        cin>>u>>v;
        p[u].pb(v);
        p[v].pb(u);
    }
    fr1(i,1,n) f[i]=i;
    fr1(i,1,n) rec[i]=mp(i,t[i]);
    sort(rec+1,rec+n+1,[](pii &x,pii &y){
        return x.se>y.se;
    });
    int trt=rec[n].fi;
    fr1(i,1,n){
        int x=rec[i].fi;
        for(auto j:p[x]){
            if(vis[j]){
                r[x].pb(finder(j));
                f[finder(j)]=finder(x);
            }
        }
        vis[x]=1;
    }
    dfs(trt,0);
    fr1(i,1,n) tmp.pb(rv[i]);
    sort(tmp.begin(),tmp.end());
    tmp.resize(unique(tmp.begin(),tmp.end())-tmp.begin());
    fr1(i,1,n) rv[i]=lower_bound(tmp.begin(),tmp.end(),rv[i])-tmp.begin()+1;
    fr1(i,1,n) T.insert(rt[i],rt[i-1],1,n,rv[i]);
    calc(trt,0);
    cout<<ans<<'\n';
    ET;
}
```
