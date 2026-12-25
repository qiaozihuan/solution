### 题意：
有一个长度为 $n$ 的序列 $a$，有 $m$ 次单点修改。

现在我们定义一次操作如下：

找到序列中的最大值若有多个最大值则选位置标号最小的一个，设位置为 $x$,则将 $a_{x-1}$，$a_x$，$a_{x+1}$ 的值减 $1$，如果序列中存在小于 $0$ 的数，则把对应的数改为 $0$。

每次单点修改后，询问几次操作可以把序列变为全 $0$ 序列。
### 题解：
首先我们可以发现一个性质，就是如果我们对着 $a_x$ 操作的话，那么 $a_x$ 是当前序列的最大值，所以 $a_x \geq a_{x-1}$，$a_x \geq a_{x+1}$。

然后我们发现如果我们操作 $a_x$ 的话，那么 $a_{x-1}$ 和 $a_{x+1}$ 也会随着 $a_x$ 减 $1$。所以 $a_{x}$ 始终 $\geq$ $a_{x-1}$ 和 $a_{x+1}$，所以 $a_{x-1}$ 和 $a_{x+1}$ 始终不会被操作，所以 $a_x$ 最终会被操作 $a_x$ 次。

所以操作次数变为求选择的数的和，这些选择的数不能相邻。

然后我们发现一个区间选择数的和可以直接从两个子区间加过来，只要分类讨论两个子区间挨在一起的端点是否都选了。

所以考虑线段树。

然后线段树的更新很典，查询因为是全局没必要再写个函数。

所以重点就在 `pushup` 函数上。

然后对于 `pushup`，我们考虑两个区间的合并，如果左区间的右端点和右区间的左端点都被选了，那就把其中小的那个取消选择（因为我们要删最大值）。

所以实现的时候咋写呢。

具体的，开四种状态，分别表示清空全部区间、除了左端点之外清空、除了右端点之外清空、除了左右端点之外清空。

然后开 $l$ 数组和 $r$ 数组表示当前状态时选不选左端点、选不选右端点，开 $x$ 数组表示当前状态时这个区间里选的数的和。

分类讨论转移即可。

实现的时候除了状态，其余的操作都很相似，可以直接开一个函数来完成，具体见代码。

代码轻度压行。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,a[1000005],m,x,y;
namespace seg{
    #define ls (p<<1)
    #define rs (p<<1|1)
    #define mid (l+r>>1)
    struct node{int l[4],r[4],x[4],vl[4],vr[4],lx,rx;}d[4000005];
    int qj(bool f1,bool f2){if(f1&f2)return 0;if(f2)return 1;if(f1)return 2;return 3;}
	pair<bool,bool>rqj(int now){switch(now){case 0:return {1,1};case 1:return {0,1};case 2:return {1,0};case 3:return {0,0};}}
    void pushup(int p){
        d[p].lx=d[ls].lx,d[p].rx=d[rs].rx,d[p].l[1]=d[p].r[2]=d[p].l[3]=d[p].r[3]=0,d[p].vl[1]=d[p].vr[2]=d[p].vl[3]=d[p].vr[3]=1;
        auto work=[&](int dw,int t1,int t2){d[p].x[dw]=d[ls].x[t1]+d[rs].x[t2];if(!d[p].vl[dw])d[p].l[dw]=d[ls].l[t1];if(!d[p].vr[dw])d[p].r[dw]=d[rs].r[t2];};
        auto solve = [&](int dw){
        	auto qwq=rqj(dw);bool f1=qwq.first,f2=qwq.second;int t1=qj(f1,1),t2=qj(1,f2);
        	if(d[ls].r[t1]&d[rs].l[t2])if(d[ls].rx>=d[rs].lx)work(dw,t1,qj(0,f2));else work(dw,qj(f1,0),t2);
			else work(dw,t1,t2);};
		solve(0),solve(1),solve(2),solve(3);
    }
    inline void build(int p,int l,int r){
        if(l==r){return d[p].x[0]=a[l],d[p].l[0]=d[p].r[0]=1,d[p].lx=d[p].rx=a[l],void();}
        build(ls,l,mid),build(rs,mid+1,r),pushup(p);
    }
    inline void update(int p,int id,int l,int r,int v){
        if(l==r&&r==id)return d[p].x[0]=v,d[p].lx=d[p].rx=v,d[p].l[0]=d[p].r[0]=1,void();
        if(id<=mid) update(ls,id,l,mid,v);else update(rs,id,mid+1,r,v);
        pushup(p);}};
using namespace seg;
singed mian(){
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i];
    build(1,1,n),cin>>m;
    while(m--)cin>>x>>y,a[x]=y,update(1,x,1,n,y),cout<<d[1].x[0]<<'\n';
}
```
