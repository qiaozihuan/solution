# 题目链接

[P12196 [NOISG 2025 Prelim] Lasers 2](https://www.luogu.com.cn/problem/P12196)

# 解题思路 & 参考代码

下文分析复杂度时设 $h,w$ 同阶。

考虑最终局面，显然有若干个被阻挡的连续段 $[l_1,r_1]$，$[l_2,r_2]$，$\dots$，$[l_n,r_n]$。

那么这个时候对于每个滑块是否需要操作是显然的，具体地，若一个滑块 $[L,R]$ 满足存在一个 $i$ 使得 $l_i \le L \le R \le r_i$，那么就说明这个滑块不需要操作，否则这个滑块需要进行操作，代价容易计算。

但是这是知道最终状态的情况下，我们要考虑不知道最终状态下的情况怎么最小化代价，考虑 dp。

注意到你在 dp 过程中要考虑滑块往哪放，显然，设 $m = \max(R-L+1)$，即最长滑块的长度。则我们需要把所有开启的滑块都放到最长滑块的位置，这样一定不劣。

于是我们可以在 dp 状态中直接加一维 $0/1$ 判断此时是否有 $\max(r_i - l_i + 1) \ge m$ 即可。

设 $f_{i,j,0/1}$ 表示前 $i$ 列中有 $j$ 列激光没有被挡住，是否有 $\max(r_i - l_i + 1) \ge m$，不需要进行操作的滑块的最大价值和是多少。

考虑转移：

- 若此时第 $i$ 列激光没有被挡住，则有转移：
  $$f_{i,j,k} \gets \max(f_{i,j,k},f_{i-1,j-1,k})$$
- 若此时第 $i$ 列激光被挡住，枚举这个连续段被挡住的激光的左端点 $x$，则有转移：
  $$f_{i,j,k | [i-x+1 \ge m]} \gets \max(f_{i,j,k | [i-x+1 \ge m]},f_{x-1,j,k} + \sum_{x \le l_y \le r_y \le i} c_y)$$

那么直接 dp，复杂度就是 $O(w^3)$ 的。

:::info[参考代码]
```cpp
ll n,m,k;
ll maxn;
ll S;
ll ans;
ll l[2010],r[2010],c[2010];
ll f[2010][2010][2];
ll w[2010][2010];
void solve()
{
    cin>>n>>m>>k;
    forl(i,1,n)
    {
        cin>>l[i]>>r[i]>>c[i];
        Max(maxn,r[i]-l[i]+1);
        forl(j,1,l[i])
            w[j][r[i]]+=c[i];
        S+=c[i];
    }
    forl(i,1,m)
        forl(j,i+1,m)
            w[i][j]+=w[i][j-1];
    forl(i,0,2005)
        forl(j,0,2005)
            forl(k,0,1)
                f[i][j][k]=MLM;
    f[0][0][0]=0;
    forl(i,1,m)
    {
        forl(j,1,i)
            forl(k,0,1)
                Max(f[i][j][k],f[i-1][j-1][k]);
        forl(j,0,i)
            forl(k,0,1)
                forl(x,1,i)
                    Max(f[i][j][k|(i-x+1>=maxn)],f[x-1][j][k]+w[x][i]);
    }
    forl(i,0,m)
        if(S-f[m][i][1]<=k)
            Max(ans,i);
    cout<<ans<<endl;
}
```
:::

考虑优化，注意到我们的时间复杂度瓶颈在于第二种转移而第二种转移中 $j$ 又是不变的，考虑先枚举 $j$ 再枚举 $i$，线段树每个下标维护 $f_{x-1} + \sum_{x \le l_y \le r_y \le i} c_y$ 即可，类似于扫描线的，枚举到 $i$ 时直接加入所有 $r_y = i$ 的滑动墙即可，具体地，将 $[1,l_y]$ 区间加上 $c_y$。

于是我们在第二个转移中计算 $f_i$ 只需要在线段树上查区间 $\max$ 即可，因此线段树只需要维护区间加，区间求 $\max$，时间复杂度 $O(w^2 \log w)$。

:::info[参考代码]
```cpp
ll n,m,k;
ll maxn;
ll S;
ll ans;
ll l[2010],r[2010],c[2010];
ll f[2010][2010][2];
vector<pii>v[2010];
struct SegTree{
    struct node{
        ll l,r,maxn,tag;
    }tree[8010];
    void pushup(ll x){
        tree[x].maxn=max(tree[x*2].maxn,tree[x*2+1].maxn);
    }
    void pushdown(ll x)
    {
        if(tree[x].tag)
        {
            tree[x*2].maxn+=tree[x].tag;
            tree[x*2+1].maxn+=tree[x].tag;
            tree[x*2].tag+=tree[x].tag;
            tree[x*2+1].tag+=tree[x].tag;
            tree[x].tag=0;
        }
    }
    void build(ll x,ll l,ll r)
    {
        tree[x].l=l,tree[x].r=r;
        tree[x].maxn=MLM,tree[x].tag=0;
        if(l==r)
            return ;
        build(x*2,l,mid);
        build(x*2+1,mid+1,r);
        pushup(x);
    }
    void upd(ll x,ll l,ll y)
    {
        if(tree[x].l==tree[x].r)
        {
            tree[x].maxn=y;
            return ;
        }
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2;
        if(l<=Mid)
            upd(x*2,l,y);
        if(Mid<l)
            upd(x*2+1,l,y);
        pushup(x);
    }
    void upd(ll x,ll l,ll r,ll y)
    {
        if(l<=tree[x].l && tree[x].r<=r)
        {
            tree[x].tag+=y;
            tree[x].maxn+=y;
            return ;
        }
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2;
        if(l<=Mid)
            upd(x*2,l,r,y);
        if(Mid<r)
            upd(x*2+1,l,r,y);
        pushup(x);
    }
    ll query(ll x,ll l,ll r)
    {
        if(l>r)
            return MLM;
        if(l<=tree[x].l && tree[x].r<=r)
            return tree[x].maxn;
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2;
        ll maxn=MLM;
        if(l<=Mid)
            Max(maxn,query(x*2,l,r));
        if(Mid<r)
            Max(maxn,query(x*2+1,l,r));
        return maxn;
    }
}T[2];
void solve()
{
    cin>>n>>m>>k;
    forl(i,1,n)
        cin>>l[i]>>r[i]>>c[i],
        Max(maxn,r[i]-l[i]+1),
        v[r[i]].pb({l[i],c[i]}),
        S+=c[i];
    forl(i,0,2005)
        forl(j,0,2005)
            forl(k,0,1)
                f[i][j][k]=MLM;
    f[0][0][0]=0;
    forl(j,0,m)
    {
        T[0].build(1,1,m);
        T[1].build(1,1,m);
        forl(i,j,m)
        {
            forl(k,0,1)
                if(j)
                    Max(f[i][j][k],f[i-1][j-1][k]);
            T[0].upd(1,i,f[i-1][j][0]);
            T[1].upd(1,i,f[i-1][j][1]);
            for(auto l:v[i])
                forl(k,0,1)
                    T[k].upd(1,1,l.x,l.y);
            Max(f[i][j][0],T[0].query(1,i-maxn+2,i));
            Max(f[i][j][1],max(T[0].query(1,1,i-maxn+1),T[1].query(1,1,i)));
        }
    }
    forl(i,0,m)
        if(S-f[m][i][1]<=k)
            Max(ans,i);
    cout<<ans<<endl;
}
```
:::
