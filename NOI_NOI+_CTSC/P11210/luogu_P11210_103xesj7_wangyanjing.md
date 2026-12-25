PS：~~这能有紫？~~

# Solution

## Step1：分析查询的性质

对于一个 $x$ 而言，我们想要 $x-y$ 最小，就要 $y$ 最大，所以我们发现答案之和 $x$ 这一条竖线上的最高点有关，记这个点的纵坐标为 $MY_x$。

对于一次查询，我们还要 $(x,MY_x)$ 在矩形内，所以：$MY_x$ 应满足 $MY_x \ge l$。

那么，我们可以写出答案的式子：

$$Ans = \min_{x \in [l,r],MY_x \ge l} x - MY_x$$

我们考虑：如果没有 $MY_x \ge l$ 的限制怎么做？

直接线段树查区间最小值即可。

我们又发现：当 $x - MY_x < l$ 时，有时对答案有影响，有时对答案没有影响，考虑求出分界点，设其为 $LL$。

对于一次询问，若 $MY_x < l$，则称 $x$ 违法。

发现：$LL$ 满足：$MY_{LL+1} \ge l$ 且 $\forall i \in [l,LL],MY_i < l$。

人话，$[l,LL]$ 为最长违法的前缀。

证明：

已知：$MY_{LL+1} \ge l$，对于 $LL+1$ 后一个违法的 $x$，即 $MY_x < l$，那么：
$$LL+1< x,MY_{LL+1} > MY_x$$
$$\therefore [x-(LL+1)] + (MY_{LL+1} - MY_x) > 0$$
$$\therefore x - MY_x > LL+1 - MY_{LL+1}$$
\
证毕！

那么，思路就很清晰了。

求出 $LL$ 然后，查 $[LL+1,r]$ 的最小的 $x - MY_x$ 即为答案。

## Step2：维护操作

求 $LL$：线段树二分即可。

$[LL+1,r]$ 的最小值，再开一棵线段树维护即可。

对于修改：对每个 $x$ 开一个 multiset 即可，再到线段树上做单点修改即可。

不会线段树二分可以去看看[这题](https://www.luogu.com.cn/problem/CF19D)。
## Step3：时间复杂度

对于修改：从 multiset 中插入/删除均为 $O(\log n)$，线段树单点修改为 $O(\log n)$，所以一次修改的时间为 $O(\log n)$。

对于查询：线段树二分 $LL$ 为 $O(\log n)$，再查区间最小值为 $O(\log n)$，所以一次查询为为 $O(\log n)$。

对于预处理，需要把每个点都塞进对应的 multiset 里，为 $O(n \log n)$。


那么总时间：$O((n+q) \log n)$。

# Code

实现供参考。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int> 
#define x first
#define y second
const int N = 5e5+5;
int n,q;
multiset<int> S[N]; 
PII p[N];
struct Segment_Tree1{
	struct Tree{
		int ls,rs,Mn;
	}t[N<<1];
	inline void up(int rt){
		t[rt].Mn = min(t[t[rt].ls].Mn,t[t[rt].rs].Mn);
	}
	int rt,Id = 0;
	inline void build(int &rt,int l,int r){
		rt = ++Id;
		if(l == r) return void(t[rt].Mn = l-*S[l].rbegin());
		int mid = l + r >> 1;
		build(t[rt].ls,l,mid);
		build(t[rt].rs,mid+1,r);
		up(rt); 
	}
	inline void Upd(int rt,int l,int r,int p,int v){
		if(l == r) return void(t[rt].Mn = v);
		int mid = l + r >> 1;
		if(p<=mid) Upd(t[rt].ls,l,mid,p,v);
		else Upd(t[rt].rs,mid+1,r,p,v);
		up(rt);
	}
	inline int Ask(int rt,int tl,int tr,int ql,int qr){
		if(ql<=tl && tr<=qr) return t[rt].Mn;
		int mid = tl + tr >> 1;
		if(qr<=mid) return Ask(t[rt].ls,tl,mid,ql,qr);
		if(ql>mid) return Ask(t[rt].rs,mid+1,tr,ql,qr);
		return min(Ask(t[rt].ls,tl,mid,ql,qr),Ask(t[rt].rs,mid+1,tr,ql,qr));
	}
}T1;
struct Segment_Tree2{
	struct Tree{
		int ls,rs,Mx,lv;
	}t[N<<1];
	inline void up(int rt){
		t[rt].Mx = max(t[t[rt].ls].Mx,t[t[rt].rs].Mx);
		t[rt].lv = t[t[rt].ls].lv;
	}
	int rt,cnt,Id = 0;
	struct Root{
		int rt,l,r;
	}R[30];
	inline void build(int &rt,int l,int r){
		rt = ++Id;
		if(l == r) return void(t[rt].lv = t[rt].Mx = *S[l].rbegin());
		int mid = l + r >> 1;
		build(t[rt].ls,l,mid);
		build(t[rt].rs,mid+1,r);
		up(rt);
	}
	inline void Upd(int rt,int l,int r,int p,int v){
		if(l == r) return void(t[rt].Mx = t[rt].lv = v);
		int mid = l + r >> 1;
		if(p<=mid) Upd(t[rt].ls,l,mid,p,v);
		else Upd(t[rt].rs,mid+1,r,p,v);
		up(rt);
	}
	inline void Split(int rt,int tl,int tr,int ql,int qr){
		if(ql<=tl && tr<=qr) return void(R[++cnt] = {rt,tl,tr});
		int mid = tl + tr >> 1;
		if(qr<=mid) return Split(t[rt].ls,tl,mid,ql,qr);
		if(ql>mid) return Split(t[rt].rs,mid+1,tr,ql,qr);
		Split(t[rt].ls,tl,mid,ql,qr);
		Split(t[rt].rs,mid+1,tr,ql,qr);
	}
	inline int dfs(int rt,int l,int r,int v){
		if(l == r) return l;
		int mid = l + r >> 1;
		if(t[t[rt].ls].Mx<v && t[t[rt].rs].lv<v)
			return dfs(t[rt].rs,mid+1,r,v);
		else return dfs(t[rt].ls,l,mid,v);
	}
	inline int Bound(int l,int r,int v){
		cnt = 0;
		Split(rt,1,n,l,r);
		if(t[R[1].rt].lv>=v) return l-1;
		int Pos = 1;
		while(Pos<=cnt && t[R[Pos].rt].Mx<v) ++Pos; 
		if(Pos>cnt) return r;
		if(t[R[Pos].rt].lv>=v) --Pos;
		return dfs(R[Pos].rt,R[Pos].l,R[Pos].r,v);
	}
}T2; 
inline void Upd(int x){
	T1.Upd(T1.rt,1,n,x,x-*S[x].rbegin());
	T2.Upd(T1.rt,1,n,x,*S[x].rbegin());
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n >> q;
	for(int i = 1;i<=n;++i) S[i].insert(0);
	for(int i = 1;i<=n;++i){
		cin >> p[i].x >> p[i].y; 
		S[p[i].x].insert(p[i].y);
	}
	T1.build(T1.rt,1,n);
	T2.build(T2.rt,1,n);
	int lstans = 0;
	while(q--){
		char op;
		cin >> op;
		if(op == 'U'){
			int i,x,y;
			cin >> i >> x >> y;
			i ^= lstans;
			x ^= lstans;
			y ^= lstans;
			S[p[i].x].erase(S[p[i].x].find(p[i].y));
			S[x].insert(y);
			Upd(p[i].x); 
			Upd(x);
			p[i] = {x,y};
		}else{
			int l,r;
			cin >> l >> r;
			l ^= lstans;
			r ^= lstans;
			int LL = T2.Bound(l,r,l);
			if(LL ^ r){
				int ans = T1.Ask(T1.rt,1,n,LL+1,r);
				cout << ans << '\n';
				lstans = ans;
			}else cout << 0 << '\n',lstans = 0;
		} 
	}
	return 0;
}

```
