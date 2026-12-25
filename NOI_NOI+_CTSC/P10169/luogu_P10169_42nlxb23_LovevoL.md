首先注意到 $\text{mex},\min$ 中至少有一个为 $0$，于是分开讨论。

一种自然的想法是枚举右端点，计算合法左端点的数量，但是你会发现没法维护。

****

上面的方法是对于每个区间，放到左端点统计，但是显然本题中区间的端点并没有什么优秀的性质。或者说，不是那么好维护。

于是我们考虑对于每个区间，在其最大值的位置处理它。

考虑设 $pre_i$ 表示最大的 $j$ 满足 $j<i,a_j>a_i$，$nxt_i$ 表示最小的 $j$ 满足 $j>i,a_j>a_i$，若没有，分别为 $0/n+1$。

那么现在就是要在 $l\in (pre_i,i],r\in [i,nxt_i)$ 里统计答案。

****

先讨论求 $\text{mex}$ 的贡献。

首先转化一下条件：$\text{mex}+k\ge \max \Longleftrightarrow \text{mex}\ge \max-k$，由于我们枚举了最大值，所以右侧是常量。

而 $\text{mex}\ge x$ 其实就是所有 $<x$ 的数都在区间内出现过。

考虑枚举左端点 $l$，记录 $[l,i]$ 侧出现过的数组成的集合 $S$，记 $R_x$ 表示 $i$ 右侧 $x$ 第一次出现的位置，那么 $\text{mex}\ge x$ 即 $\max_{j=0,j\not\in S}^{x-1} R_j \le r$。

考虑维护 $nxt_{i,j}$ 表示 $j$ 在 $i$ 右侧第一次出现的位置，这个可以主席树。

又注意到 $(pre_i,nxt_i)$ 这个区间就是在笛卡尔树上的区间，考虑最值分治状物。枚举更小一边区间的端点，这样枚举的总端点数就是 $O(n\log n)$ 的。

这样 $\text{mex}\neq 0$ 的部分就做到了 $O(n\log^2n)$ 的时间复杂度。

****

接着考虑求 $\min$ 的贡献。

注意到一件事情：固定左端点 $r$，随着 $l$ 的增大，$\max$ 单调不增，$\min$ 单调不减，所以 $\max-\min$ 的值单调不减，于是直接双指针即可。

****

还有一些细节问题：

- 需要考虑一个区间有多个最大值的情况，可以取最左边的最大值。
- 需要考虑 $\text{mex}$ 和 $\min$ 区间贡献的重复部分，一个简单的实现是，计算 $\text{mex}$ 时不考虑 $\max\le k$ 的情况，这样没有讨论。

****

总时间复杂度为 $O(n\log^2 n)$，实则跑的很快。

:::success[Code]
```cpp
#include<bits/stdc++.h>
//#define int long long 
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e9
#define endl '\n'
#define mod 998244353
#define frein freopen(".in","r",stdin);
#define freout freopen(".out","w",stdout);
#define pii pair<int,int>
#define pib pair<int,bool>
#define fi first
#define se second
using namespace std;
const int maxn=1e6+10;

int n,k,a[maxn],root[maxn],pre[maxn],nxt[maxn],stk[maxn],top; long long ans=0;

struct HJTtree{
	int idx=0;
	#define mid ((l+r)>>1)
	struct Node{int mi,mx,lc,rc;}tr[maxn<<4];
	int NewNode(){return (tr[idx+1].lc=tr[idx+1].rc=0,tr[idx+1].mx=inf,tr[idx+1].mi=-inf),++idx;}
	void pushup(int u){
		tr[u].mx=max(tr[tr[u].lc].mx,tr[tr[u].rc].mx);
		tr[u].mi=min(tr[tr[u].lc].mi,tr[tr[u].rc].mi);
	}
	int build(int l,int r){
		int u=NewNode();
		if(l!=r)tr[u].lc=build(l,mid),tr[u].rc=build(mid+1,r);
		return u;
	}
	int update(int pos,int l,int r,int x,int k){
		int u=NewNode(); tr[u]=tr[pos];
		if(l==r)return (tr[u].mx=tr[u].mi=k),u;
		if(mid>=x)tr[u].lc=update(tr[pos].lc,l,mid,x,k);
		else tr[u].rc=update(tr[pos].rc,mid+1,r,x,k);
		return pushup(u),u;
	}
	int QueryMax(int u,int l,int r,int x,int y){
		if(l>y||r<x)return -inf;
		if(l>=x&&r<=y)return tr[u].mx;
		return max(QueryMax(tr[u].lc,l,mid,x,y),QueryMax(tr[u].rc,mid+1,r,x,y));
	}
	int QueryMin(int u,int l,int r,int x,int y){
		if(l>y||r<x)return inf;
		if(l>=x&&r<=y)return tr[u].mi;
		return min(QueryMin(tr[u].lc,l,mid,x,y),QueryMin(tr[u].rc,mid+1,r,x,y));
	}
}T;

void SolveNEXT(){
	root[n+1]=T.build(1,n+1);
	for(int i=n;i;i--)root[i]=T.update(root[i+1],1,n+1,a[i]+1,i);
	for(int i=1;i<=n;i++)
		if(i-pre[i]<=nxt[i]-i&&a[i]>k)
			for(int pos=i;pos>pre[i];pos--)
				ans+=max(0,nxt[i]-max(i,T.QueryMax(root[pos],1,n+1,1,a[i]-k)));
}

void SolvePREV(){
	T.idx=0;
	root[0]=T.build(1,n+1);
	for(int i=1;i<=n;i++)root[i]=T.update(root[i-1],1,n+1,a[i]+1,i);
	for(int i=1;i<=n;i++)
		if(i-pre[i]>nxt[i]-i&&a[i]>k)
			for(int pos=i;pos<nxt[i];pos++)
				ans+=max(0,min(i,T.QueryMin(root[pos],1,n+1,1,a[i]-k))-pre[i]);
}

void Init(){
	for(int i=1;i<=n;stk[++top]=i,i++)
		while(top&&a[stk[top]]<a[i])nxt[stk[top--]]=i;
	while(top)nxt[stk[top--]]=n+1;
	for(int i=n;i;stk[++top]=i,i--)
		while(top&&a[stk[top]]<=a[i])pre[stk[top--]]=i;
	while(top)pre[stk[top--]]=0;
}

struct ST_table{
	int stmin[maxn][20],stmax[maxn][20],lg[maxn];
	void Init(){
		for(int i=2;i<=n;i++)lg[i]=lg[i>>1]+1;
		for(int i=1;i<=n;i++)stmin[i][0]=stmax[i][0]=a[i];
		for(int j=1;j<=19;j++)
			for(int i=1;i+(1<<j)-1<=n;i++)
				stmin[i][j]=min(stmin[i][j-1],stmin[i+(1<<(j-1))][j-1]),
				stmax[i][j]=max(stmax[i][j-1],stmax[i+(1<<(j-1))][j-1]);
	}
	int Max(int l,int r){return max(stmax[l][lg[r-l+1]],stmax[r-(1<<lg[r-l+1])+1][lg[r-l+1]]);}
	int Min(int l,int r){return min(stmin[l][lg[r-l+1]],stmin[r-(1<<lg[r-l+1])+1][lg[r-l+1]]);}
}St;

void Solve(){
	for(int l=1,r=1;r<=n;ans+=(r-l+1),r++)
		while(St.Max(l,r)-St.Min(l,r)>k)l++;
}

signed main(){
	YUANSHEN QIDONG
//	frein freout
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	St.Init(),Init(),SolveNEXT(),SolvePREV(),Solve();
	cout<<ans;
	return 0;
}
```
:::
