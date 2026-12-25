详细的讲法。
## 做法
爆炸这个的扩散状态是难以确定的，所以定义 $dp_i$ 表示考虑到 $i$ 及以前的炸弹，第 $i$ 个炸弹没有爆炸的方案数。这样就可以保证 $dp_i$ 统计的方案不会对 $i$ 以后的点产生限制和影响。

统计答案怎么处理？考虑新增一个节点 $n+1$，另 $n+1$ 的位置正无穷远，爆炸范围正无穷远。然后所有合法情况就都不可能引爆 $n+1$，故答案就是 $dp_{n+1}$。

然后考虑转移。初始化 $dp_0=1$。

如果 $dp_i$ 包含 $dp_j,j<i$ 的方案。首先要保证 $j$ 不能被引爆。因为引爆会和 $dp_j$ 的定义冲突。从 $j$ 转移到 $i$，$[j+1,i-1]$ 的所有炸弹都要引爆（保证方案唯一统计）。且要保证 $i,j$ 都不会被引爆才能转移。

考虑无非是 $[j+1,i-1]$ 的所有点的爆炸范围不能包含 $i,j$。用线段树直接维护可以做到 $O(n^2\log n)$。但难以优化。

定义 $l_i$ 表示 $i$ 左边最靠近 $i$ 且可以引爆 $i$ 的炸弹位置。特别的不存在时 $l_i=0$。$r_i$ 同理，右边最近可引爆；因为存在 $n+1$ 这个位置和范围都是正无穷的炸弹，所以 $[i+1,n]$ 不存在时 $r_i=n+1$。

这个的计算可以用单调栈加二分处理。但注意要先二分找答案再考虑当前点加入栈，因为可能会出现 $i$ 优化掉 $l_i$ 后，二分不出答案的情况。

什么时候 $[j+1,i-1]$ 的点不会引爆 $i,j$。引爆 $j$ 的右侧最近点在 $i$ 及以后；$i$ 不被引爆。引爆 $i$ 的左边最近点在 $j$ 及以前。

此时有人会问了，$l_i\le j$。那么 $i$ 不是可能被引爆吗。但同时 $j$ 也会被引爆，而 $dp_j$ 统计的是 $j$ 不被引爆的情况。所以 $l_i$ 在 $dp_j$ 的方案中不会被引爆。（一旦引爆 $j$ 首先会爆，所以它不会被统计到 $dp_j$ 里面）

所以。

$$
dp_i=\sum_{j=l_i}^{i-1}[r_j\ge i]dp_j
$$

写成差的形式。

$$
dp_i=\sum_{j=0}^{i-1}[r_j\ge i]dp_j-\sum_{j=0}^{l_i-1}[r_j\ge i]dp_j
$$

然后发现可以将 $dp_i$ 的计算拆成两个不同时刻的查询。

1. 处理完 $i-1$ 后，把当前局面满足 $r_j\ge i$ 的 $dp_j$ 之和统计下来给 $dp_i$ 做正贡献。
2. 处理完 $l_i-1$ 后，把当前局面满足 $r_j\ge i$ 的 $dp_j$ 之和统计下来给 $dp_i$ 做负贡献。

离线下来分个类，处理完 $dp_i$ 后把需要在 $i$ 处理的查询查一下并贡献回去即可。

特别的 $l_i=0$ 的不存在 $l_i$，$[1,i-1]$ 全部引爆 $i$ 不被引爆的方案没有 $j$ 可以贡献给它。所以这些 $dp_i$ 额外的初始值为 $1$。

## 代码
::::success[Accepted code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+10,mod=1e9+7;
int a[N],b[N],L[N],R[N],n,sk[N],dp[N];
struct info{
    int x;
    void clear(){x=0;}
};
struct tag{
    int x;
    void clear(){x=0;}
};
struct Seg{
    struct S{
        info data;
        tag lazy;
        int l,r; 
    }tree[N*4];
    info merge(info x,info y)
	{
        info res;
        res.x=(x.x+y.x)%mod;
        return res;
    }
    tag accumu(tag x,tag y)
	{
        x.x=(x.x+y.x)%mod;
        return x;
    }
    info change(info x,tag y)
	{
        x.x=(x.x+y.x)%mod;
        return x;
    }
    void pushdown(int root)
	{
        tree[root*2].data=change(tree[root*2].data,tree[root].lazy);
        tree[root*2].lazy=accumu(tree[root*2].lazy,tree[root].lazy);
        tree[root*2+1].data=change(tree[root*2+1].data,tree[root].lazy);
        tree[root*2+1].lazy=accumu(tree[root*2+1].lazy,tree[root].lazy);
        tree[root].lazy.clear();
    }
    void build(int root,int l,int r)
	{
        tree[root].l=l,tree[root].r=r;
        tree[root].lazy.clear();
        tree[root].data.clear();
        if(l==r)return;
        int mid=(l+r)/2;
        build(root*2,l,mid);
        build(root*2+1,mid+1,r);
    }
    void updata(int root,int l,int r,tag p)
	{
        if(tree[root].l>=l&&tree[root].r<=r)
		{
            tree[root].data=change(tree[root].data,p);
            tree[root].lazy=accumu(tree[root].lazy,p);
            return;
        }
        pushdown(root);
        int mid=(tree[root].l+tree[root].r)/2;
        if(l<=mid)updata(root*2,l,r,p);
        if(mid+1<=r)updata(root*2+1,l,r,p);
        tree[root].data=merge(tree[root*2].data,tree[root*2+1].data);
    }
    info query(int root,int l,int r)
	{
        if(tree[root].l>=l&&tree[root].r<=r)return tree[root].data;
        pushdown(root);
        int mid=(tree[root].l+tree[root].r)/2;
        info res;res.clear();
        if(l<=mid)res=merge(res,query(root*2,l,r));
        if(mid+1<=r)res=merge(res,query(root*2+1,l,r));
        return res;
    }
}; 
struct que{
    int op;
    int idx;
    int x;
};
bool cmp(que x,que y){
    return x.x<y.x;
}
void init()
{
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i]>>b[i];
    int ll=1,rr=0;
    for(int i=1;i<=n;i++)
	{
        int l=ll,r=rr,res=0;
        while(l<=r)
		{
            int mid=(l+r)/2;
            if(a[sk[mid]]+b[sk[mid]]>=a[i])
			{
                res=mid;
                l=mid+1;
            }
            else r=mid-1;
        }
        L[i]=sk[res];
        while(ll<=rr&&a[sk[rr]]+b[sk[rr]]<=a[i]+b[i])rr--;
        sk[++rr]=i;
    }
    ll=1,rr=0;
    for(int i=n;i>=1;i--)
	{
        int l=ll,r=rr,res=0;
        while(l<=r)
		{
            int mid=(l+r)/2;
            if(a[sk[mid]]-b[sk[mid]]<=a[i])
			{
                res=mid;
                l=mid+1;
            }
            else r=mid-1;
        }
        if(res)R[i]=sk[res];
        else R[i]=n+1;
        while(ll<=rr&&a[sk[rr]]-b[sk[rr]]>=a[i]-b[i])rr--;
        sk[++rr]=i;
    }
    R[n+1]=n+1;
    L[n+1]=0;
    vector<que>g;
    for(int i=1;i<=n+1;i++)
	{
        g.push_back({1,i,i-1});
        if(!L[i])
		{
            dp[i]=1;
		}
        else g.push_back({-1,i,L[i]-1});
    }
    sort(g.begin(),g.end(),cmp);
    Seg A;A.build(1,1,n+1);
    int nw=0;
    for(int j=1;j<=n+1;j++)
	{
        while(nw<g.size()&&g[nw].x==j-1)
		{
            dp[g[nw].idx]=(dp[g[nw].idx]+g[nw].op*A.query(1,g[nw].idx,n+1).x%mod+mod)%mod;
            nw++;
        }
        A.updata(1,R[j],R[j],{dp[j]});
    }
    cout<<(dp[n+1]%mod+mod)%mod;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    init();
    return 0;
}
```
::::
