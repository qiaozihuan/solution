## 题意

给定平面上若干个点，你需要求出满足以下条件的划分数量：

- 划分出来的两个集合每个集合必须非空。
- 每个元素至多在一个集合内。
- 存在一条平行于 $x$ 轴或者 $y$ 轴的直线把这两个集合隔开。

数据范围 $n \le 2 \times 10^5$ 并且 $x$ 坐标和 $y$ 坐标都是 $1 \sim n$ 的一个排列。

## 分析

首先考虑容斥，用能够被平行于 $x$ 轴的直线划分的方案加上能被平行于 $y$ 轴的直线划分的方案减去能被平行于 $x,y$ 轴的直线划分的方案就行了。

前两个是十分好算的，就是考虑固定一个点，然后进行计算就可以了，这部分的和是 $2 \sum_{i=1}^n 2^{i-1}(2^{n-i}-1)$。

接下来考虑能被平行于 $x,y$ 轴的直线划分的方案。

考虑划分出两个集合，一个集合在矩阵的左上角，一个集合在矩阵的右下角。（左下角+右上角的情况同理）

设左上角集合为 $S$，右下角集合为 $T$，则 $\max_{p \in S}\{p_x\}< \min_{q \in T}\{q_x\}$ 并且 $\max_{p \in S}\{p_y\}< \min_{q \in T}\{q_y\}$。

由此可见我们考虑 $S$ 集合两个维度的 $\max$ 的“控制点”在哪里，然后算出来上述问题的答案。

如果这两个维度 $\max$ 的所属点是同一个，这个情况是非常好算的，用树状数组 $O(n \log n)$ 统计即可。

否则我们考虑枚举一个点，然后用线段树记录另外一个点，设枚举的点的下标是 $(i,y)$，记录的点的下标是 $(x,j)$，则满足 $i \le x,j \le y$。

如果控制点是这两个的话，设 $cnt_{i,j}$ 表示所有 $1 \le x_k \le i,1 \le y_k \le j$ 的 $k$ 的个数，$cnt2_{i,j}$ 表示所有 $i \le x_k \le n,j \le y_k \le n$ 的方案数，答案就是 $2^{cnt_{x-1,y-1}}(2^{cnt2_{x+1,y+1}}-1)$。

后面那一项可以拆出来，变成 $2^{cnt_{x-1,y-1}}2^{cnt2_{x+1,y+1}}-2^{cnt_{x-1,y-1}}$，前后两项分别开线段树处理就可以做到 $O(n \log n)$ 了。

我们以前一项举例来说，就是枚举 $i$（$x$ 坐标从小到大排序），线段树记录所有 $j$ 的答案，新进来一个 $i$ 之后，所有 $j<y_i$ 的答案都要除以 $2$；而 $j=y_i$ 的答案需要预处理出来；$j>y_i$ 的答案都要乘以 $2$，证明可以画图理解一下。

## 代码

由于是大常 $O(n \log n)$ 所以代码基本上是卡着 $2$ 秒通过。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 200005
#define mod 1000000007
using namespace std;
struct node{ll x,y;}p[N];
struct TREE{
	struct tree{ll s,t1,t2;}tr[N<<2];
	inline void pushtag(ll p,ll s,ll t,ll c1,ll c2){
		tr[p].s = (tr[p].s*c1%mod+c2*(t-s+1))%mod;
		tr[p].t1 = tr[p].t1*c1%mod,tr[p].t2 = (tr[p].t2*c1+c2)%mod;
	}
	inline void pushdown(ll p,ll s,ll t){
		pushtag(2*p,s,(s+t)/2,tr[p].t1,tr[p].t2);
		pushtag(2*p+1,(s+t)/2+1,t,tr[p].t1,tr[p].t2);
		tr[p].t1 = 1,tr[p].t2 = 0;
	}
	inline void pushup(ll p){tr[p].s = (tr[2*p].s+tr[2*p+1].s)%mod;}
	inline void build(ll s,ll t,ll p){
		tr[p].t1 = 1,tr[p].t2 = 0;
		if(s==t){
			tr[p].s = 0;
			return ;
		}
		build(s,(s+t)/2,2*p),build((s+t)/2+1,t,2*p+1);
		pushup(p);
	}
	inline void modify(ll l,ll r,ll c1,ll c2,ll s,ll t,ll p){
		if(l>r) return ;
		if(l<=s&&t<=r) return pushtag(p,s,t,c1,c2);
		pushdown(p,s,t);
		if(l<=(s+t)/2) modify(l,r,c1,c2,s,(s+t)/2,2*p);
		if(r>(s+t)/2) modify(l,r,c1,c2,(s+t)/2+1,t,2*p+1);
		pushup(p); 
	}
	inline ll query(ll l,ll r,ll s,ll t,ll p){
		if(l>r) return 0;
		if(l<=s&&t<=r) return tr[p].s;
		pushdown(p,s,t);
		ll ans = 0;
		if(l<=(s+t)/2) ans+=query(l,r,s,(s+t)/2,2*p);
		if(r>(s+t)/2) ans+=query(l,r,(s+t)/2+1,t,2*p+1);
		return ans%mod;
	}
}t1,t2;
bool cmp(node a,node b){return a.x<b.x;}
ll n,i,qmi[N],cnt[N],cnt2[N],ans,inv;
inline ll solve(){
	ll res = 0;
	sort(p+1,p+n+1,cmp);
	t1.build(1,n,1);
	for(ll i=1;i<=n;i++){
		ll cnt1 = t1.query(1,p[i].y,1,n,1);
		ll cnt23 = n-p[i].y-t1.query(p[i].y+1,n,1,n,1);
		cnt[i] = qmi[cnt1]*qmi[cnt23]%mod,cnt2[i] = qmi[cnt1];
		res = (res+cnt[i]-cnt2[i]+mod)%mod;
		t1.modify(p[i].y,p[i].y,1,1,1,n,1);
	}
	t1.build(1,n,1),t2.build(1,n,1);
	for(ll i=1;i<=n;i++){
		res = (res+t1.query(p[i].y+1,n,1,n,1)-t2.query(p[i].y+1,n,1,n,1)+mod)%mod;
		t1.modify(p[i].y+1,n,2,0,1,n,1),t2.modify(p[i].y+1,n,2,0,1,n,1);
		t1.modify(p[i].y,p[i].y,0,cnt[i],1,n,1),t2.modify(p[i].y,p[i].y,0,cnt2[i],1,n,1);
		t1.modify(1,p[i].y-1,inv,0,1,n,1);
	}
	return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n;
	inv = (mod+1)/2;
	qmi[0] = 1;
	for(i=1;i<=n;i++) qmi[i] = qmi[i-1]*2%mod;
	for(i=1;i<=n;i++) cin>>p[i].x>>p[i].y;
	for(i=1;i<=n;i++) ans=(ans+qmi[i-1]*(qmi[n-i]-1+mod))%mod;
	for(i=1;i<=n;i++) ans=(ans+qmi[i-1]*(qmi[n-i]-1+mod))%mod;
	ans = (ans-solve()+mod)%mod;
	for(i=1;i<=n;i++) p[i].x=n-p[i].x+1;
	ans = (ans-solve()+mod)%mod;
	cout<<ans*2%mod<<endl;
	return 0;
}
/*
Input:
8
1 4
5 2
3 6
4 7
2 8
6 1
7 3
8 5

Ouput:
2552
*/ 
```
