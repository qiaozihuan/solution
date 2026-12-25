# Solution

为了避免混淆变量，以下将题面中的 $T$ 视作 $n$。

## Step1：怎么加一个任务

考虑用一个数学的条件来判断。

设 $w_i$ 为 $i - [1,i] \text{中必须完成的任务的个数} $。

对于一个任务 $x$，沿用题面： $t_x$ 表示 $x$ 的截止日期，$p_x$ 表示 $x$ 的价值。

那么任务 $x$ 的影响为：$\forall i\in [t_x,n],w_i \leftarrow w_i-1$。

那么：如果一个任务 $i$ 可以被加入，则：$\forall i \in [t_x,n],w_i >0$。

这也就是说：$(\min_{i = t_x}^n w_i) > 0$。

记：$Mn = \min_{i = t_x} ^ n w_i$。

记：可完成的任务的总价值为 $S$。

### 反悔贪心

分两种情况。

- $Mn >0$，那么直接加入这个任务，用线段树维护区间加 ，区间最小值即可。

- $Mn \le 0$，那么不能加入这个任务。

	考虑取消之前加入的，价值最小的任务 $y$。

	那么，现在的操作为：

	$$\forall i\in [t_x,n],w_i \leftarrow w_i-1$$

	$$\forall i\in [t_y,n],w_i \leftarrow w_i+1$$

	分类讨论一下：

	- $t_y \le t_x$：

		操作为：

		$$\forall i\in [t_y,t_x-1],w_i \leftarrow w_i+1$$

		那么：所有的 $t_y \in [1,t_x]$ 都合法。

	- $t_y > t_x$：

		$$\forall i\in [t_x,t_y-1],w_i \leftarrow w_i-1$$

		找最大的 $R$，使得：

		$$(\min_{i = t_x}^{R-1} w_i)>0$$

		那么：$t_y \in [t_x + 1,R]$。

	综上所述：$t_y \in [1,R]$。

	那么：找 $[1,R]$ 中 $t_y$ 的最小值位置和最小值，分别对应要删掉 $t_y,p_y$。

	如果 $p_x > p_y$，删掉任务 $y$ 的贡献，加入任务 $x$ 的贡献。

## Step2：维护操作

### 找 $R$

用线段树二分即可。

### 维护 $[l,r]$ 中 $t_x$ 的最小值，最小值位置

对每个 $t_x$ 开一个 set，

然后线段树维护 set 的最小值即可。

## Step3：线段树分治

直接删除有一个问题：我们不知道这个人任务是否对当前的答案贡献。

刚才能删除是因为我们已知任务 $y$，一定对答案有贡献。

那么，我们发现撤销一次加入很简单，只需记录 $t_x,p_x,t_y,p_y$，然后把刚才的操作反着做一遍即可。

那么我们线段树分治即可解决这个问题。
## Step4：时间复杂度
线段树分治把 $O(q)$ 次插入，删除，改为 $O(q \log q)$ 次插入，撤销。

单次加入，撤销为 $O(\log n)$。

那么总时间为：$O(q \log q \log n)$。
# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5+5,inf = 1.1e9;
#define ll long long
#define PII pair<int,int> 
int n,q;
struct Segment_Tree1{
	struct Tree{
		int ls,rs;
		int Mn,Add,lv;
		inline void apply(int v){
			Mn += v;
			Add += v;
			lv += v;
		}
	}t[N<<1];
	int rt,Id = 0;
	inline void up(int rt){
		t[rt].Mn = min(t[t[rt].ls].Mn,t[t[rt].rs].Mn);
		t[rt].lv = t[t[rt].ls].lv;
	}
	inline void build(int &rt,int l,int r){
		rt = ++Id;
		if(l == r) return void(t[rt].Mn = t[rt].lv = l);
		int mid = l + r >> 1;
		build(t[rt].ls,l,mid);
		build(t[rt].rs,mid+1,r);
		up(rt);
	}
	inline void down(int rt){
		int &Tag = t[rt].Add;
		if(Tag){
			t[t[rt].ls].apply(Tag);
			t[t[rt].rs].apply(Tag);
			Tag = 0; 
		}
	}
	inline void Upd(int rt,int tl,int tr,int ql,int qr,int v){
		if(ql<=tl && tr<=qr) return t[rt].apply(v);
		int mid = tl + tr >> 1;
		down(rt);
		if(ql<=mid) Upd(t[rt].ls,tl,mid,ql,qr,v);
		if(qr>mid) Upd(t[rt].rs,mid+1,tr,ql,qr,v);
		up(rt);
	}
	struct Root{
		int rt,l,r;
	}R[30];
	int cnt;
	inline void Split(int rt,int tl,int tr,int ql,int qr){
		if(ql<=tl && tr<=qr) return void(R[++cnt] = {rt,tl,tr});
		down(rt);
		int mid = tl + tr >> 1;
		if(qr<=mid) return Split(t[rt].ls,tl,mid,ql,qr);
		if(ql>mid) return Split(t[rt].rs,mid+1,tr,ql,qr);
		Split(t[rt].ls,tl,mid,ql,qr);
		Split(t[rt].rs,mid+1,tr,ql,qr);
	}
	inline int Ask(int l,int r){
		cnt = 0; 
		Split(rt,1,n,l,r);
		int ans = inf;
		for(int i = 1;i<=cnt;++i) ans = min(ans,t[R[i].rt].Mn);
		return ans;
	}
	inline int dfs(int rt,int l,int r){
		if(l == r) return l;
		down(rt);
		int mid = l + r >> 1;
		if(t[t[rt].ls].Mn>0 && t[t[rt].rs].lv>0) 
			return dfs(t[rt].rs,mid+1,r);
		return dfs(t[rt].ls,l,mid);
	}
	inline int Bound(int l,int r){
		cnt = 0;
		Split(rt,1,n,l,r);
		if(t[R[1].rt].lv <= 0) return l-1;
		int Pos = 1;
		while(Pos<=cnt && t[R[Pos].rt].Mn>0) ++Pos; 
		if(Pos>cnt) return r;
		if(t[R[Pos].rt].lv<=0) --Pos;
		return dfs(R[Pos].rt,R[Pos].l,R[Pos].r);
	}
}Tw;
struct Info1{
	int Mn,Pos;
	inline Info1 operator + (const Info1 x)const{
		return Mn < x.Mn ? (*this) : x;
	}
}; 
struct Segment_Tree2{
	struct Tree{
		int ls,rs;
		Info1 S;
	}t[N<<1];
	int rt,Id = 0;
	inline void up(int rt){
		t[rt].S = t[t[rt].ls].S + t[t[rt].rs].S;
	}
	inline void build(int &rt,int l,int r){
		rt = ++Id;
		if(l == r) return void(t[rt].S = {inf,l});
		int mid = l + r >> 1;
		build(t[rt].ls,l,mid);
		build(t[rt].rs,mid+1,r);
		up(rt); 
	}
	inline void Upd(int rt,int l,int r,int p,int v){
		if(l == r) return void(t[rt].S.Mn = v);
		int mid = l + r >> 1;
		if(p<=mid) Upd(t[rt].ls,l,mid,p,v);
		else Upd(t[rt].rs,mid+1,r,p,v);
		up(rt); 
	}
	inline Info1 Ask(int rt,int tl,int tr,int ql,int qr){
		if(ql<=tl && tr<=qr) return t[rt].S;
		int mid = tl + tr >> 1;
		if(qr<=mid) return Ask(t[rt].ls,tl,mid,ql,qr);
		if(ql>mid) return Ask(t[rt].rs,mid+1,tr,ql,qr);
		return Ask(t[rt].ls,tl,mid,ql,qr) + Ask(t[rt].rs,mid+1,tr,ql,qr);
	}
}Tp;
multiset<int> S[N];
ll Ans[N],Sum;
struct Segment_Tree3{
	struct Info2{
		int tx,px,ty,py;
	}; 
	struct Tree{
		int ls,rs;
		vector<PII> Add; 
		vector<Info2> Upd;
	}t[N<<1];
	int rt,Id = 0;
	inline void build(int &rt,int l,int r){
		rt = ++Id;
		if(l == r) return ;
		int mid = l + r >> 1;
		build(t[rt].ls,l,mid);
		build(t[rt].rs,mid+1,r);
	}
	inline void Upd(int rt,int tl,int tr,int ql,int qr,PII v){
		if(ql<=tl && tr<=qr) return void(t[rt].Add.push_back(v));
		int mid = tl + tr >> 1;
		if(ql<=mid) Upd(t[rt].ls,tl,mid,ql,qr,v);
		if(qr>mid) Upd(t[rt].rs,mid+1,tr,ql,qr,v);
	}
	inline void Solve(int rt,int l,int r){
		for(PII v : t[rt].Add){
			int tx = v.first,px = v.second;
			if(Tw.Ask(tx,n)>0){
				Tw.Upd(Tw.rt,1,n,tx,n,-1);
				S[tx].insert(px);
				Tp.Upd(Tp.rt,1,n,tx,*S[tx].begin());
				t[rt].Upd.push_back({tx,px,n+1,0});
				Sum += px;
			}else{
				int R = min(n,Tw.Bound(tx,n)+1);
				Info1 A = Tp.Ask(Tp.rt,1,n,1,R);
				if(A.Mn == inf || px <= A.Mn) continue;
				S[A.Pos].erase(S[A.Pos].find(A.Mn));
				S[tx].insert(px);
				Tp.Upd(Tp.rt,1,n,A.Pos,*S[A.Pos].begin());
				Tp.Upd(Tp.rt,1,n,tx,*S[tx].begin());
				Tw.Upd(Tw.rt,1,n,tx,n,-1);
				Tw.Upd(Tw.rt,1,n,A.Pos,n,1);
				Sum += px - A.Mn;
				t[rt].Upd.push_back({tx,px,A.Pos,A.Mn});
			}
		}
		if(l == r) Ans[l] = Sum;
		else{
			int mid = l + r >> 1;
			Solve(t[rt].ls,l,mid);
			Solve(t[rt].rs,mid+1,r);
		}
		reverse(t[rt].Upd.begin(),t[rt].Upd.end());
		for(Info2 v : t[rt].Upd){
			Tw.Upd(Tw.rt,1,n,v.tx,n,1);
			Sum -= v.px - v.py; 
			S[v.tx].erase(S[v.tx].find(v.px));
			Tp.Upd(Tp.rt,1,n,v.tx,*S[v.tx].begin());
			if(v.ty<=n){
				Tw.Upd(Tw.rt,1,n,v.ty,n,-1);
				S[v.ty].insert(v.py);
				Tp.Upd(Tp.rt,1,n,v.ty,*S[v.ty].begin());
			}
		}
	}
}Tq;
string Str; 
set<PII> task[N]; 
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n >> q;
	Tw.build(Tw.rt,1,n);
	Tp.build(Tp.rt,1,n); 
	Tq.build(Tq.rt,1,q);
	for(int i = 1;i<=n;++i) S[i].insert(inf); 
	for(int i = 1;i<=q;++i){
		int t,p;
		cin >> Str >> t >> p;
		if(Str[0] == 'A') task[t].insert({p,i});
		else{
			auto it = task[t].lower_bound({p,0});
			Tq.Upd(Tq.rt,1,q,it->second,i-1,{t,p});
			task[t].erase(it);
		}
	}
	for(int i = 1;i<=n;++i)
		for(PII x : task[i]) Tq.Upd(Tq.rt,1,q,x.second,q,{i,x.first}); 
	Tq.Solve(Tq.rt,1,q);
	for(int i = 1;i<=q;++i) cout << Ans[i] << '\n';
	return 0;
}

```
