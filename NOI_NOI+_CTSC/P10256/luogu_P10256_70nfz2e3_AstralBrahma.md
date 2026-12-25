# 前言
鉴于作者过于蒟蒻。完全不会动态 DP，但是在考场上想出了一个邪修做法，感觉和一楼的差不多，所以说写一下题解。

# 正片
## 暴力做法
先说 $n^2$ 暴力，就是直接推式子。

考虑设 $E_i$ 表示从**开始学习**到学习到第 $i$ 首歌的期望时间。在这之前，我们已经得到了所有编号 $\le i$ 的的答案。

很显然，从 $i-1$ 推导过来是简单的，有：

$$E_i=E_{i-1}+1+(1-P_i)(E_i-E_{x_i})$$

将右侧拆开有：
$$E_i=E_{i-1}+1+(1-P_i)(E_i-E_{i-1})+(1-P_i)(E_{i-1}-E_{x_i}) $$

移项有：
$$P_i(E_i-E_{i-1})=1+(1-P_i)(E_{i-1}-E_{x_i}) $$

再次化解，有：
$$E_i-E_{i-1}=\frac{1}{P_i}+\frac{1-P_i}{P_i}(E_{i-1}-E_{x_i}) $$

移项有：
$$E_i=\frac{1}{P_i}+E_{i-1}+\frac{1-P_i}{P_i}(E_{i-1}-E_{x_i}) $$
这样直接对着这个式子来做即可达到 $\cal O(n^2)$ 的时间复杂度。

## 考虑优化

### 优化处理 $x_i$
如果要优化时间复杂度，我们很显然要先优化掉处理 $x_i$ 的时间复杂度。

我们先观察一下这个式子的含义：$x_i = \max \{l_j \mid l_j+1 \le i \le r_j\}$。简单的一点说，这个是不是就是所有包含 $i$ 的区间中左端点最大的那一个。

那么现在的问题就可以转化为，给定了 $m$ 个区间 $[l_i+1,r_i]$，对于每一个区间，其权值是 $l_i$，求其覆盖 $i$ 位置的区间权值最大值。

虽然说这个问题可以用**标记永久化**或者**扫描线**加`multiset` 来解决，但是都有点复杂，我们考虑利用一下线段树的性质。

线段是有一个经典的性质就是**后来的覆盖先来的**，换句话说，我们让 $l$ 越大的越在后覆盖，这样就可以保证每一个叶子节点一定是在所有覆盖它的区间中最晚更新的那一个值，也就是**最大**的 $l$。

基于此，我们可以先对 $l$ 按照从小到大的顺序进行排序，然后每一个都去线段树上进行区间修改操作，最后统一求得 $x_i$ 即可。

```cpp
namespace seg_1{
	struct Tree{ll x,tag;}tree1[INF<<2];
	inline void push_down(int rt){
		if (tree1[rt].tag){
			tree1[rt<<1].tag=tree1[rt<<1|1].tag=tree1[rt].tag;
			tree1[rt<<1].x=tree1[rt<<1|1].x=tree1[rt].x;
			tree1[rt].tag=0;
		}
	}
	inline void update(int rt,ll l,ll r,ll L,ll R,ll val){
		if (L<=l&&r<=R)return tree1[rt].x=val,tree1[rt].tag=1,void();
		push_down(rt);
		int mid=(l+r)>>1;
		if (L<=mid)update(rt<<1,l,mid,L,R,val);
		if (R>mid)update(rt<<1|1,mid+1,r,L,R,val);
	}
	inline void get_x(int rt,ll l,ll r){
		if (l==r)return x[l]=tree1[rt].x,void();
		push_down(rt);
		int mid=(l+r)>>1;
		get_x(rt<<1,l,mid);
		get_x(rt<<1|1,mid+1,r);
	}
}
```

### 优化求解
我们先回到这个式子：
$$E_i-E_{i-1}=\frac{1}{P_i}+\frac{1-P_i}{P_i}(E_{i-1}-E_{x_i}) $$

这个式子处理起来还是有一点复杂，我们不妨设 $D_i$ 表示从 $i-1$ 到 $i$ 的期望时间，很显然有 $D_i=E_i-E_{i-1}$。用这个式子来替换上述式子，有：
$$D_i=\frac{1}{P_i}+\frac{1-P_i}{P_i}\sum_{j=x_i+1}^{i-1}D_j $$


提取一下公因式 $\frac{1}{P_i}$，有：

$$D_i=\frac{1}{P_i}\times[1+(1-P_i)\sum_{j=x_i+1}^{i-1}D_j] $$

观察一下性质，不难发现对于 $i$ 而言，其初始值可为 $1$，然后每一次失败都会使 $[x_i+1,i]$ 整体乘上一个 $\frac{1}{P_i}$。

由于 $D_i$ 表示的是相邻两个数之间的期望时间，所以说最终的答案就是将所有的 $D_i$ 加起来，求得一个和。

所以说我们只需要维护一个支持区间乘法和求和的线段树即可，不需要用动态 dp。

同时我们注意一点即可，对于一个 $P_i$ 被更新，我们可以先乘上一个 $P_i$ 以抵消之前的 $\frac{1}{P_i}$，然后再乘上相对应的新值即可。

```cpp
namespace seg_2{
	struct Tree{ll sum,mul=1;}tree2[INF<<2];
	inline void push_up(int rt){tree2[rt].sum=(tree2[rt<<1].sum+tree2[rt<<1|1].sum)%Mod*tree2[rt].mul%Mod;}
	inline void build(int rt,ll l,ll r){
		if (l==r)return tree2[rt].sum=1,void();
		int mid=(l+r)>>1;
		build(rt<<1,l,mid),build(rt<<1|1,mid+1,r);
		push_up(rt);
	}
	inline void update(int rt,ll l,ll r,ll L,ll R,ll val){
		if (L<=l&&r<=R){
			tree2[rt].sum=tree2[rt].sum*val%Mod;
			tree2[rt].mul=tree2[rt].mul*val%Mod;
			return;
		}
		int mid=(l+r)>>1;
		if (L<=mid)update(rt<<1,l,mid,L,R,val);
		if (R>mid)update(rt<<1|1,mid+1,r,L,R,val);
		push_up(rt);
	}
}
```
---
## 完整代码
```cpp
#include<bits/stdc++.h>
#define ll long long
const ll Mod=1e9+7;
const ll INF=1e5+10;
using namespace std;

ll n,m,k,p[INF],x[INF];
inline ll quick_pow(ll a,ll b){
	ll res=1;
	while (b){
		if (b&1)res=(res*a)%Mod;
		a=a*a%Mod;
		b>>=1;
	}
	return res;
}
struct Node{ll l,r;}a[INF];
bool cmp(const Node a1,const Node a2){return a1.l<a2.l;}

namespace seg_1{
	struct Tree{ll x,tag;}tree1[INF<<2];
	inline void push_down(int rt){
		if (tree1[rt].tag){
			tree1[rt<<1].tag=tree1[rt<<1|1].tag=tree1[rt].tag;
			tree1[rt<<1].x=tree1[rt<<1|1].x=tree1[rt].x;
			tree1[rt].tag=0;
		}
	}
	inline void update(int rt,ll l,ll r,ll L,ll R,ll val){
		if (L<=l&&r<=R)return tree1[rt].x=val,tree1[rt].tag=1,void();
		push_down(rt);
		int mid=(l+r)>>1;
		if (L<=mid)update(rt<<1,l,mid,L,R,val);
		if (R>mid)update(rt<<1|1,mid+1,r,L,R,val);
	}
	inline void get_x(int rt,ll l,ll r){
		if (l==r)return x[l]=tree1[rt].x,void();
		push_down(rt);
		int mid=(l+r)>>1;
		get_x(rt<<1,l,mid);
		get_x(rt<<1|1,mid+1,r);
	}
}

namespace seg_2{
	struct Tree{ll sum,mul=1;}tree2[INF<<2];
	inline void push_up(int rt){tree2[rt].sum=(tree2[rt<<1].sum+tree2[rt<<1|1].sum)%Mod*tree2[rt].mul%Mod;}
	inline void build(int rt,ll l,ll r){
		if (l==r)return tree2[rt].sum=1,void();
		int mid=(l+r)>>1;
		build(rt<<1,l,mid),build(rt<<1|1,mid+1,r);
		push_up(rt);
	}
	inline void update(int rt,ll l,ll r,ll L,ll R,ll val){
		if (L<=l&&r<=R){
			tree2[rt].sum=tree2[rt].sum*val%Mod;
			tree2[rt].mul=tree2[rt].mul*val%Mod;
			return;
		}
		int mid=(l+r)>>1;
		if (L<=mid)update(rt<<1,l,mid,L,R,val);
		if (R>mid)update(rt<<1|1,mid+1,r,L,R,val);
		push_up(rt);
	}
}
namespace yixing{
	inline void Main(){
		cin>>n>>m>>k;
		for (int i=1;i<=n;i++){
			int a,b;cin>>a>>b;
			p[i]=a*quick_pow(b,Mod-2)%Mod;
		}
		for (int i=1;i<=m;i++)cin>>a[i].l>>a[i].r;
		sort(a+1,a+1+m,cmp);
		for (int i=1;i<=m;i++)seg_1::update(1,1,n,a[i].l+1,a[i].r,a[i].l);
		seg_1::get_x(1,1,n);
		seg_2::build(1,1,n);
		for (int i=1;i<=n;i++)seg_2::update(1,1,n,x[i]+1,i,quick_pow(p[i],Mod-2));
		for (int i=1;i<=k;i++){
			int op;cin>>op;
			if (op==1){
				int id,a,b;cin>>id>>a>>b;
				seg_2::update(1,1,n,x[id]+1,id,p[id]);
				p[id]=quick_pow(b,Mod-2)*a%Mod;
				seg_2::update(1,1,n,x[id]+1,id,quick_pow(p[id],Mod-2));
			}else cout<<seg_2::tree2[1].sum<<"\n";
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```
