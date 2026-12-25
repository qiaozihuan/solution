提供两种做法。

# 法一：离线。
把 $a_i,a_i+b_i$ 看成区间 $[a_i,a_i+b_i]$，给他们一个好点的名字：$[l_i,r_i]$。

记 $V$ 为值域，即：$V = \max_{i = 1}^n r_i$。


那么，我们可以改写条件：
$$a_i \le a_j + b_j \Leftrightarrow l_i \le r_j \le V$$

$$ a_j \le a_i + b_i \Leftrightarrow 1 \le l_j \le r_i$$

以 $r,l$ 建个坐标系：

![](https://cdn.luogu.com.cn/upload/image_hosting/8gtvj3zl.png)

红色区域就是 $[l_j,r_j]$ 可以取到的部分。  
我们称红色区域为 $i$ 的关联区域。  
我们把所有的点放入这个平面中。


由此，我们可以发现一个重要的性质：  
若 $f_i = f_j$，$i$ 的关联区域与 $j$ 的关联区域没有重叠。  
这就是说：$f_i = f_j$ 时，有：$[l_i,r_i] \cap [l_j,r_j] =  \varnothing$。

那么，这就提示我们可以枚举 $\text{mex} \in [0,n]$，然后求出所有 $f_i = \text{mex}$ 的 $i$。

但是，我们发现直接求不好求，考虑将其通过一些转化，改为求一个特殊值的 $\text{mex}$。

不难想到，在求 $\text{mex} = x$ 的 $f_i$ 时，把 $f_j \in [0,x-1]$ 的所有点 $[l_j,r_j]$ 删掉，然后改为求 $\text{mex} = 0$ 的是哪些点。

我们看看 $\text{mex} = 0$ 的点有哪些特征？

首先，第一个要计算的 $f_i$ 的 $\text{mex} = 0$。  
然后，如果一个点的 $\text{mex} = 0$，则与其他的 $\text{mex} = 0$ 的区间无交。

容易想到分治。
![](https://cdn.luogu.com.cn/upload/image_hosting/1x1otbb6.png)

如上图，设 $[l,r]$ 为这个平面第一次求解的 $f_i$ 对应的 $[l_i,r_i]$。

那么，这样做就会把平面分成两个小的平面，我们递归求解就行了，终止条件是平面没有一个点。

那么，求一个平面上的最先求解的点，实际就是求所有点下标的最小值，用树套树即可维护。

这样的话，时间复杂度为 $O(n \log^2 n)$

离散化时，要处理每一个点对应的区间不同，这能使你可以用树状数组套线段树，而不是常数很大的线段树套线段树。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5+5,LgN = 18;
const int inf = 1.1e9;
struct Segment_Tree{
	struct Tree{
		int ls,rs,Mn;
	}t[N*LgN*LgN];
	inline void up(int rt){
		t[rt].Mn = min(t[t[rt].ls].Mn,t[t[rt].rs].Mn);
	}
	int Id = 0; 
	inline void Upd(int &rt,int l,int r,int p,int v){
		if(!rt) rt = ++Id;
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
}T;
int LL[N],RR[N],Bel[N],V,n,tmp[N];
int Lmn[N],Rmx[N];
struct Tree_Array{
	int rt[N];
	inline void Upd(int x,int y,int v){
		for(int i = x;i<=V;i += i&-i)
			T.Upd(rt[i],1,V,y,v);
	} 
	inline int Ask(int x,int y){
		int ans = inf;
		for(int i = x;i;i ^= i&-i)
			ans = min(ans,T.Ask(rt[i],1,V,y,x));
		return ans; 
	}
}TT;
int f[N],Ans;
vector<int> L[N],R[N];
inline void Solve(int l,int r){
	if(l > r) return;
	int Id = TT.Ask(r,l);
	if(Id == inf) return ;
	f[Id] = Ans;
	TT.Upd(RR[Id],LL[Id],inf);
	Solve(l,Lmn[Bel[LL[Id]]]-1);
	Solve(Rmx[Bel[RR[Id]]]+1,r);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	T.t[0] = {0,0,inf};
	cin >> n;
	for(int i = 1;i<=n;++i) cin >> LL[i],tmp[i] = LL[i];
	for(int i = 1;i<=n;++i) cin >> RR[i],tmp[i+n] = (RR[i] += LL[i]);
	sort(tmp+1,tmp+2*n+1);
	int len = unique(tmp+1,tmp+2*n+1)-tmp-1;
	for(int i = 1;i<=n;++i){
		LL[i] = lower_bound(tmp+1,tmp+len+1,LL[i])-tmp;
		RR[i] = lower_bound(tmp+1,tmp+len+1,RR[i])-tmp;
		L[LL[i]].push_back(i);
		R[RR[i]].push_back(i);
	} 
	for(int i = 1;i<=len;++i) Lmn[i] = inf;
	for(int i = 1;i<=len;++i){
		for(int x : L[i]){
			LL[x] = ++V;
			Bel[V] = i;
			Lmn[i] = min(Lmn[i],V);
			Rmx[i] = max(Rmx[i],V);
		}
		for(int x : R[i]){
			RR[x] = ++V;
			Bel[V] = i;
			Lmn[i] = min(Lmn[i],V);
			Rmx[i] = max(Rmx[i],V);
		}
	}
	for(int i = 1;i<=n;++i) TT.Upd(RR[i],LL[i],i); 
	for(Ans = 0;Ans<=n;++Ans) Solve(1,V);
	for(int i = 1;i<=n;++i) cout << f[i] << ' ';
	return 0;
}
```

::::

# 法二：在线。

考虑贡献法。

对于一个点 $[l_i,r_i]$，和 $[l_j,r_j]$，$[l_j,r_j]$ 满足：
$$f_j = f_i,r_j = \min_{f_x = f_i,r_x > r_i} r_x$$

这两个点对于整个平面的贡献为 $[r_i+1,l_j-1]$ 的所有子区间,下图橙色部分。
![](https://cdn.luogu.com.cn/upload/image_hosting/1u6388mk.png)

若 $[l,r]$ 对 $[l,r]$ 的所有子区间有贡献，我们称这个点是关键的。

那么我们如果想查询 $\text{mex}$，就可以看哪些关键点对它有影响。

若关键点 $[l',r']$ 对 $[l,r]$ 有贡献，则：$[l,r] \subseteq [l',r']$ 即 $1 \le l' \le l ,r\le r' \le V$。

我们需要一个数据结构维护一个平面，支持单点修改，查矩形最小值。

只能用线段树套线段树，因为坐标不固定。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int> 
#define r first
#define l second
const int N = 5e5+5,LgN = 25;
int l[N],r[N],n,V,f[N],tmp[N];
set<PII> S[N];
struct Segment_Tree{
	struct Tree{
		int ls,rs,Mn;
	}t[N*LgN*LgN];
	inline void up(int rt){
		t[rt].Mn = min(t[t[rt].ls].Mn,t[t[rt].rs].Mn);
	} 
	int Id = 0;
	inline void Upd(int &rt,int l,int r,int p,int v){
		if(!rt) rt = ++Id;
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
}T;
map<int,int> M[N];
multiset<int> w[N];
int Cur;
struct Segment_Tree2{
	struct Tree{
		int ls,rs,rt;
	}t[N<<1];
	int Id = 0,rt;
	inline void build(int &rt,int l,int r){
		rt = ++Id;
		if(l == r) return ;
		int mid = l + r >> 1;
		build(t[rt].ls,l,mid);
		build(t[rt].rs,mid+1,r); 
	} 
	inline void up(int rt,int y){
		int Lmn = T.Ask(t[t[rt].ls].rt,1,V,y,y);
		int Rmn = T.Ask(t[t[rt].rs].rt,1,V,y,y);
		T.Upd(t[rt].rt,1,V,y,min(Lmn,Rmn));
	}
	inline void Upd(int rt,int l,int r,int x,int y,int v){
		if(l == r) return T.Upd(t[rt].rt,1,V,y,v);
		int mid = l + r >> 1;
		if(x<=mid) Upd(t[rt].ls,l,mid,x,y,v);
		else Upd(t[rt].rs,mid+1,r,x,y,v);
		up(rt,y);
	}
	inline int Ask(int rt,int tl,int tr,int ql,int qr,int y){
		if(ql<=tl && tr<=qr) return T.Ask(t[rt].rt,1,V,1,y);
		int mid = tl + tr >> 1;
		if(qr<=mid) return Ask(t[rt].ls,tl,mid,ql,qr,y);
		if(ql>mid) return Ask(t[rt].rs,mid+1,tr,ql,qr,y);
		return min(Ask(t[rt].ls,tl,mid,ql,qr,y),Ask(t[rt].rs,mid+1,tr,ql,qr,y));
	}
}TT;
inline void Add(int LL,int RR,int v){
	if(LL>RR) return ;
	int Id; 
	if(!M[RR][LL]) M[RR][LL] = Id = ++Cur,w[Cur].insert(1e9);
	else Id = M[RR][LL];
	w[Id].insert(v);
	TT.Upd(TT.rt,1,V,RR,LL,*w[Id].begin());
}
inline void Erase(int LL,int RR,int v){
	if(LL>RR) return ;
	int Id = M[RR][LL];
	w[Id].erase(w[Id].find(v));
	TT.Upd(TT.rt,1,V,RR,LL,*w[Id].begin());
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i = 1;i<=n;++i) cin >> l[i];
	for(int i = 1;i<=n;++i) cin >> r[i],r[i] += l[i];
	for(int i = 1;i<=n;++i) tmp[++V] = l[i],tmp[++V] = r[i];
	sort(tmp+1,tmp+V+1);
	V = unique(tmp+1,tmp+V+1)-tmp-1;
	for(int i = 1;i<=n;++i){
		l[i] = lower_bound(tmp+1,tmp+V+1,l[i])-tmp;
		r[i] = lower_bound(tmp+1,tmp+V+1,r[i])-tmp;
	}
	T.t[0] = {0,0,(int)1e9};  
	TT.build(TT.rt,1,V); 
	for(int i = 0;i<=n;++i){
		S[i].insert({0,0}),S[i].insert({V+1,V+1});
		Add(1,V,i);
	} 
	for(int i = 1;i<=n;++i){
		f[i] = TT.Ask(TT.rt,1,V,r[i],V,l[i]); 
		auto it = S[f[i]].insert({r[i],l[i]}).first;
		auto Pre = it;--Pre;
		auto Nxt = it;++Nxt;
		Erase(Pre->r+1,Nxt->l-1,f[i]);
		Add(Pre->r+1,l[i]-1,f[i]);
		Add(r[i]+1,Nxt->l-1,f[i]);
	}
	for(int i = 1;i<=n;++i) cout << f[i] << ' ';
	return 0;
}
```

::::

由于常数过大，无法通过本题。

# 总结
两种做法时空均为 $O(n \log^2 n)$。

可能有更常数更小的在线做法？
