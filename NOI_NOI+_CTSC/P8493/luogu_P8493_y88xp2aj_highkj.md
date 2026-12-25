# 前言
有点强大啊，这个优化方法之前没见过。
# 思路
首先考虑一个暴力 dp，我们定义 $f_{i,0/1}$ 表示考虑完了 $i$ 这棵子树第 $i$ 个点为白色或者黑色的方案数，那么转移直接写一个背包然后乘上这个点能选的 $p$ 即可，考虑优化首先我们考虑改一下求法，我们考虑拆贡献因为我们发现如果选了 $f_{son,1}$ 那么一定会将每一种方案的 $p_x$ 的选法都加 $1$ 所以 $f_{x,1}=\sum_{son\in child(x)} f_{son,1}\prod_{v\in child(x),v\neq son}(f_{v,0}+f_{v,1})$ 我们又能发现 $f_{v,0}+f_{v,1}$ 跟叶子节点的点权是没有关系的，所以可以想成一个定值 $w_v$ 然后将 $f_x$ 定义为使得 $x$ 这个点为 $1$ 的方案数，则有 $f_{x}=\sum_{son\in child(x)} f_{son}\prod_{v\in child(x),v\neq son}w_v$，到这里都还是 $n^2$ 的肯定要考虑优化。

然后就来到了这个题最牛的一点了，我们发现上述转移说明 $f_{x}$ 为所有子节点 $f_{son}$ 的线性组合，所以我们可以对于 $f_{son}$ 继续拆下去，直到拆到了叶子节点那么就能得出每个叶子节点对根节点贡献的系数了，然后答案就是 $\sum_{x\in leaf} a_x\times c_x$ 其中 $a$ 为颜色 $c$ 为系数，然后由于对于改变叶子权值的时候 $c_x$ 是不会变的所以直接上线段树维护即可，后面就是个板子了，不会的话可以看一下代码。
# 代码
```cpp
void dfs(int x,int fa) {
    w[x]=1;
    int cnt=0;
    for(auto to:v[x]) {
        if(to==fa) continue;
        dfs(to,x);
        cnt++;
        w[x]=1ll*w[x]*w[to]%mod;
    }
    if(cnt!=0) w[x]=1ll*w[x]*cnt%mod;
}
struct node{
    int l,r;
    int sum,s1;
    int tag;
}tr[N<<2];
void up(int x) {
    tr[x].sum=(tr[x<<1].sum+tr[x<<1|1].sum)%mod;
    tr[x].s1=(tr[x<<1].s1+tr[x<<1|1].s1)%mod;
}
void build(int u,int l,int r) {
    tr[u]={l,r};
    if(l==r) {
        tr[u].sum=a[l]*c[l]%mod;
        tr[u].s1=c[l];
        return;
    }
    int mid=l+r>>1;
    build(u<<1,l,mid);
    build(u<<1|1,mid+1,r);
    up(u);
}
void work(int x,int k) {
    tr[x].tag^=k;
    tr[x].sum=(tr[x].s1-tr[x].sum+mod)%mod;
}
void down(int x) {
    if(tr[x].tag) {
        work(x<<1,tr[x].tag);
        work(x<<1|1,tr[x].tag);
        tr[x].tag=0;
    }
}
void modify(int u,int l,int r) {
    if(tr[u].l>=l&&tr[u].r<=r) {
        work(u,1);
        return;
    }
    down(u);
    int mid=tr[u].l+tr[u].r>>1;
    if(mid>=l) modify(u<<1,l,r);
    if(mid<r) modify(u<<1|1,l,r);
    up(u);
}
void dfs1(int x,int fa) {
    int len=v[x].size();
    vector<int>ve;
    for(auto to:v[x]) ve.pb(w[to]);
    vector<int>s1(len),s2(len);
    rep(i,0,len-1) s1[i]=(i==0)?ve[i]:1ll*s1[i-1]*ve[i]%mod;
    rep1(i,len-1,0) s2[i]=(i==len-1)?ve[i]:1ll*s2[i+1]*ve[i]%mod;
    int l=0;
    for(auto to:v[x]) {
        c[to]=1ll*c[x]*((l-1>=0)?(s1[l-1]):1)%mod*((l+1<len)?(s2[l+1]):1)%mod;
        dfs1(to,x);
        l++;
    }
}
void init(int n1, int m1, std::vector<int> P, std::vector<int> A) {
    n=n1,m=m1;
    rep(i,1,n+m-1) v[P[i]+1].pb(i+1);
    rep(i,0,m1-1) a[i+n+1]=A[i];
    dfs(1,0);
    c[1]=1;
    dfs1(1,0);
    build(1,1,n+m);
}
int count_ways(int l,int r) {
    l++,r++;
    modify(1,l,r);
    return tr[1].sum;
}
```
