[题目跳楼机](https://www.luogu.com.cn/problem/P8231)

前置芝士：[整体二分](https://oi-wiki.org/misc/parallel-binsearch/)

# 正文开始：

## 阅读理解：

给出一个 $n\times m$ 的矩阵，$T$ 次修改，每次将 $p$ 个位置减少 $x$，$Q$ 个子矩阵，对于每个子矩阵，有一个值 $y$，求这个子矩阵的和最多能在第几次操作后大于等于 $y$。

## 思路

我们先单独看一个子矩阵，不难想到可以使用二分答案求从第几次操作开始无法达到目标。时间复杂度是 $O(\sum p\log n\log m)$。有 $Q$ 个子矩阵时，就是 $O(Q\sum p\log n\log m)$。很明显，这是过不了的。

考虑怎么优化。如果对于每一个子矩阵分别求二分答案，就会重复计算很多区间，于是我们可以用整体二分将其和在一起计算。至于动态维护前缀和，我们可以使用二维树状数组

## 代码

这里我使用的是将更改和查询存在一个数组里。

在代码中，我们需要注意的是：

- 二分递归左右区间时，需要先去右区间，然后再撤回这一次递归进行的修改，最后再去左区间。这是因为如果先去左区间，就会因为没有撤销更改，使得子矩阵和比实际更小；如果先撤销，就会使得右区间的子矩阵和比实际大。
- 如果你像我一样将更改和查询放在了一个数组里，那你就需要先存更改，再存查询，否则就会未更改就检查第 $mid$ 天是否可行。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m;
int Q;
struct node {int l,r,L,R,x,id;}q[200005],q1[200005],q2[200005],qq[200005];
int T;
//二维树状数组 
int t[505][505];
inline int lowbit(int x){return x&(-x);}
inline void update(int x,int y,int z){
    while(x<=n){
        int Y=y;
        while(Y<=m){
            t[x][Y]+=z;
            Y+=lowbit(Y);
        }
        x+=lowbit(x);
    }
}
inline int query(int x,int y){
	int ans=0;
	while(x){
		int Y=y;
		while(Y){
			ans+=t[x][Y];
			Y-=lowbit(Y);
		}
		x-=lowbit(x);
	}
	return ans;
}
int ans[200005];
inline void solve(int l,int r,int st,int ed){
	if(st>ed)return ;
	if(l==r){
		for(int i=st;i<=ed;i++)ans[q[i].id]=l;
		return ;
	}
	int cnt1=0,cnt2=0,mid=l+r>>1;
	for(int i=st;i<=ed;i++)
		if(!q[i].id)
			if(q[i].x<=mid)q1[++cnt1]=q[i],update(q[i].l,q[i].r,-q[i].L);
			else q2[++cnt2]=q[i];
		else {
			int cnt=query(q[i].l-1,q[i].r-1)-query(q[i].L,q[i].r-1)-query(q[i].l-1,q[i].R)+query(q[i].L,q[i].R);
			if(cnt<q[i].x)q1[++cnt1]=q[i];
			else q2[++cnt2]=q[i];
		}
	for(int i=1;i<=cnt1;i++)q[i+st-1]=q1[i];
	for(int i=1;i<=cnt2;i++)q[i+st+cnt1-1]=q2[i];
	solve(mid+1,r,st+cnt1,ed);//先去右区间 
	for(int i=1;i<=cnt1;i++)if(!q[i+st-1].id)update(q[i+st-1].l,q[i+st-1].r,q[i+st-1].L);//再撤销更改 
	solve(l,mid,st,st+cnt1-1);//最后去左区间 
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	int cc=0;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			int x;cin>>x;
			update(i,j,x);
		}
	cin>>Q;
	for(int i=1;i<=Q;i++)cin>>qq[i].l>>qq[i].r>>qq[i].L>>qq[i].R>>qq[i].x,qq[i].id=i;//先将查询存下来，后面再加入数组 
	cin>>T;
	for(int i=1;i<=T;i++){
		int p;cin>>p;
		for(int j=1;j<=p;j++)cc++,cin>>q[cc].l>>q[cc].r>>q[cc].L,q[cc].x=i,q[cc].id=0;
	}
	for(int i=1;i<=Q;i++)q[++cc]=qq[i];
	solve(1,T+1,1,cc);
	for(int i=1;i<=Q;i++)
		if(ans[i]>T)cout<<"-1 ";
		else cout<<ans[i]-1<<' ';
	return 0;
}
```
