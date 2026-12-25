下文默认 $w,h$ 同阶。

我们反着思考，看一种合法的最终局面是什么样子。

显然，最终被挡住的位置一定由 $t$ 个极长的区间组成，即被覆盖的位置为 $[l_1,r_1]\cup [l_2,r_2]\cup ...[l_t,r_t]$。

当最终局面长成这样时，显然初始就包含于这些区间内的滑块不需要解锁，设这些滑块的 $c$ 值之和为 $sum$，则答案应该满足 $\sum_{i=1}^n c_i-sum\leq k$。

此外，应该 $\exists i \in [1,t]$，使得 $r_i-l_i+1 \geq \max_{i=1}^n r[i]-l[i]+1$，即存在一个区间能塞下最长的滑块，我们管这个区间 $i$ 叫做大区间。

于是我们考虑对着这些条件 $dp$，设 $dp[i][j][0/1]$ 表示考虑到第 $i$ 列时，有 $j$ 个空位没有被挡，且当前是否存在遮挡区间能塞下最长滑块 时，不需要解锁的滑块的价值和。

转移是简单的，考虑当前列 $j$ 是否被遮挡。

1. 若未被遮挡，则 $dp[i][j][k] \leftarrow dp[i-1][j-1][k]$。
2. 否则，枚举 $j$ 所在区间的左端点 $l$，则 $dp[i][j][k] \leftarrow dp[l-1][j][k \vee i-l+1 \neq mx]$。

初始值为 $dp[0][0][0]=0$，其余 $-\infty$。

这样做是 $O(w^3)$ 的，考虑使用数据结构优化。

瓶颈出现在转移二，注意到转移二中 $j$ 的值不变，因此考虑将 $j$ 放在第一维枚举，然后处理 $i,k$ 的转移。

我们考虑用线段树优化转移，使用区间加，单点赋值，区间最大值来维护转移，具体如下：

我们开两颗线段树 $t_1,t_2$，分别表示 否 / 是 取到大区间。

首先处理滑块的贡献，对于每一个 $i$，对于每一个右端点在 $i$ 的滑块，我们将两棵线段树上 $[1,l_i]$ 部分增加 $c_i$，表示当左端点在 $[1,l_i]$ 时，这些滑块会被当前区间所包含，故贡献增加。

考虑 $dp[i][j][0]$ 的转移，发现此时所枚举的区间的左端点一定在 $i-mx+1$ 的右边，因此实际上在用 $[i-mx+2,i]$ 中的最大值转移，用线段树秒了。

考虑 $dp[i][j][1]$ 的转移，此时我们要将其与 $t2$ 的前 $i$ 个点、$t1$ 的 $i-mx+1$ 之前的点取 $\max$，理由类似，比较显然。

最后将新转移出的点扔进线段树中就做完了，总体复杂度 $O(w^2\log w)$ 非常可过。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int INF = 1e18;
int n,m,k,dp[2005][2005][2],sum,maxx;
vector<pair<int,int>> a[2005];
struct segtree{
    int t[8005],tag[8005];
    void bdtree(int nowl,int nowr,int nowp){
        t[nowp]=-INF,tag[nowp]=0;
        if(nowl==nowr)return ;
        int mid=(nowl+nowr)>>1;
        bdtree(nowl,mid,nowp<<1),bdtree(mid+1,nowr,nowp<<1|1);
    }void pushdown(int nowp){
        if(!tag[nowp])return ;
        int ls=nowp<<1,rs=nowp<<1|1;
        t[ls]+=tag[nowp],tag[ls]+=tag[nowp];
        t[rs]+=tag[nowp],tag[rs]+=tag[nowp];
        tag[nowp]=0;
    }void pushup(int nowp){
        t[nowp]=max(t[nowp<<1],t[nowp<<1|1]);
    }void update(int rl,int rr,int dt,int nowl,int nowr,int nowp){
        if(rl<=nowl&&nowr<=rr){
            t[nowp]+=dt,tag[nowp]+=dt;
            return ;
        }
        int mid=(nowl+nowr)>>1;
        pushdown(nowp);
        if(rl<=mid)update(rl,rr,dt,nowl,mid,nowp<<1);
        if(rr>mid)update(rl,rr,dt,mid+1,nowr,nowp<<1|1);
        pushup(nowp);
    }void modify(int rl,int dt,int nowl,int nowr,int nowp){
        if(nowl==nowr){
            t[nowp]=dt;return ;
        }
        int mid=(nowl+nowr)>>1;
        pushdown(nowp);
        if(rl<=mid)modify(rl,dt,nowl,mid,nowp<<1);
        else modify(rl,dt,mid+1,nowr,nowp<<1|1);
        pushup(nowp);
    }int query(int rl,int rr,int nowl,int nowr,int nowp){
        if(rl>rr)return -INF;
        if(rl<=nowl&&nowr<=rr)return t[nowp];
        int mid=(nowl+nowr)>>1,js=-INF;
        pushdown(nowp);
        if(rl<=mid)js=max(js,query(rl,rr,nowl,mid,nowp<<1));
        if(rr>mid)js=max(js,query(rl,rr,mid+1,nowr,nowp<<1|1));
        return js;
    }
} t1,t2;
signed main() {
	ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>k;
    int u,v,w;
    for(int i = 1;i<=n;++i){
        cin>>u>>v>>w;
        a[v].push_back({u,w});
        sum+=w,maxx=max(maxx,v-u+1);
    }
    memset(dp,-0x3f,sizeof(dp));
    dp[0][0][0]=0;
    for(int j = 0;j<=m;++j){
        t1.bdtree(1,m,1);
        t2.bdtree(1,m,1);
        for(int i = 1;i<=m;++i){
            if(j){
                dp[i][j][0]=max(dp[i][j][0],dp[i-1][j-1][0]);
                dp[i][j][1]=max(dp[i][j][1],dp[i-1][j-1][1]);
            }
            t1.modify(i,dp[i-1][j][0],1,m,1);
            t2.modify(i,dp[i-1][j][1],1,m,1);
            for(auto f:a[i]){
                u=f.first,v=f.second;
                t1.update(1,u,v,1,m,1);
                t2.update(1,u,v,1,m,1);
            }
            dp[i][j][0]=max(dp[i][j][0],t1.t[1]);
            dp[i][j][1]=max(dp[i][j][1],max(t2.t[1],t1.query(1,i-maxx+1,1,m,1)));
        }
    }
    for(int i = m;i>=0;--i){
        if(sum-dp[m][i][1]<=k){
            cout<<i;
            return 0;
        }
    }
	return 0;
}
```
