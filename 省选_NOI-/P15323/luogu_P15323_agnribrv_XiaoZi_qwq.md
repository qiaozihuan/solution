先考虑 `query` 操作返回值的本质是什么：就是在 $u$ 到 $v$ 的路径上取一个位置（不一定是点）为根，然后答案就是 $sz_u\times sz_v$，其中 $sz_u$ 表示子树大小。

那么考虑一些特殊情况，比如 $u$ 是叶子，也就是 $sz_u=1$ 的时候，那么返回值就是在 $u$ 为根时，$v$ 的子树大小。这启发我们找到一个叶子，然后以它为根再进行讨论。

接下来考虑怎么确定一个叶子。考虑在以 $1$ 为根时，记 $p_u$ 为 $u$ 点的祖先中，父亲为 $1$ 的那个点的编号，那么询问 `query(1,u)` 时返回值为 $sz_u\times (n-sz_{p_u})$。注意到当 $sz_u=1$ 且 $sz_{p_u}$ 最大时，返回值最小，且 $u$ 一定是叶子。于是这么就可以找到一个叶子。

找到叶子之后以叶子为根，询问出每一个点的 $sz$。可以确定出叶子节点和非叶子节点。考虑确定每一个叶子节点的祖先。按 $sz$ 从小到大询问这个叶子和当前询问节点，记当前找到的最大的祖先为 $v$，如果询问返回值为 $n-sz_v$，那么当前询问的节点是祖先。

考虑询问次数：找到一个叶子并得到 $sz$ 共用 $2n-2$ 次询问，确定祖先过程中，询问次数为叶子个数和非叶子个数的乘积，上界为 $\dfrac{n^2}{4}$。乍一看好像爆了，但实际上这些询问这之间有重复，并且可以进行一些常数优化，因此询问次数不会超过 $4\times 10^6$ 次。

```cpp
const int N=4e3+100;
int T,n,a[N],sz[N],rt,st[N][N],t[N][N],cnt;
vector<int> f[N];
int query(int u,int v);
int ask(int x,int y){
    if(x==y) return -1;
    if(x>y) swap(x,y);
    if(st[x][y]) return st[x][y];
    ++cnt;
    return (st[x][y]=query(x,y));
}
vector<pii> ans;
void link(int x,int y){
    if(x>y) swap(x,y);
    ull key=x*(n+1)+y;
    if(t[x][y]) return;
    t[x][y]=1;
    ans.push_back(make_pair(x,y));
}
int rk[N];
vector<pair<int, int> > guess(int x){
    n=x;
    For(i,2,n) a[i]=ask(1,i);
    int mnid=2;
    For(i,3,n)
        if(a[mnid]>a[i])
            mnid=i;
    rt=mnid;
    For(i,1,n) sz[i]=ask(rt,i);
    sz[rt]=n;
    iota(rk+1,rk+n+1,1);
    sort(rk+1,rk+n+1,[](int x,int y){return sz[x]<sz[y];});
    For(i,1,n)
        if(sz[i]==1){
            f[i].push_back(i);
            int u=i;
            For(v,1,n){
                int j=rk[v];
                if(sz[j]>sz[u]){
                    int res=ask(i,j);
                    if(res==n-sz[u])
                        f[i].push_back(j),u=j;
                }
            }
            int sz=f[i].size()-1;
            For(j,1,sz)
                link(f[i][j-1],f[i][j]);
            }
    assert(cnt<=(3e6));
    return ans;
}
```
