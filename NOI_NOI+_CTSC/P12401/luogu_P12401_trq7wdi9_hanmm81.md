# 闲话

在代码源比赛里遇到了，写了一个既不好写又不好调的 $O(q\log q \log V)$ 做法，不仅有个小错大样例没改出来，还因为那边只开了 1s 时限在那边根本过不去（。

# 思路


假设我们截取了 $[l,r]$ 段，发现对于某一列 $x$，如果 $x$ 与 $n-x+1$ 对称，要么 $l > \max(v_l,v_r)$ 要么 $r \le \min(v_l,v_r)$ 或是 $v_l = v_r$。

维护一个序列 $a_i$ 表示若 $l=i$ 那么 $r$ 最大可到多少，那么所有小于 $\frac{(n+1)}{2}$ 的列 $x$，若 $v_x \not = v_{n-x+1}$，相当于对该序列下标在 $[0,\max(v_l,v_r)]$ 的值与 $\min(v_l,v_r)$ 取最小，因为此时条件 $1$ 和 $3$ 都不满足，为了让条件 $2$ 满足此时必须让 $r \le \min(v_l,v_r)$，然后答案即为：

$$\sum^{v_{\frac{n+1}{2}}}_{i=0}\max(0,a_i-i)$$

这个怎样都能维护，于是我们就会了 $q=0$ 时的做法。

考虑如何做修改，发现每次修改相当于撤销一次操作并加入一次操作，于是直接上线段树分治。但是如果你直接用吉司机来维护的话时间复杂度 $O(q\log q\log^2 V)$，不可过，我们需要在 $O(\log V)$ 的时间内维护全局和前缀取最小。

发现这个序列一定满足单调不降，于是考虑先找出第一个有贡献的地方然后改成全局和与区间覆盖。

为了方便撤销，我们考虑使用主席树，找出第一个有贡献的地方就用线段树上二分，修改大概长这样：

```cpp
inline ll calc(int l,int r,int x){
	if (x < l) return 0;
	else if (x > r) return 1ll*x*(r-l+1)-1ll*(l+r)*(r-l+1)/2;
	else return 1ll*x*(x-l+1)-1ll*(l+x)*(x-l+1)/2;
}
inline int makeNode(int x,int l,int r){
	tr[++ndnum] = {0,0,calc(l,r,x),max(0,x),x};
	return ndnum;
}
void update(int l,int r,int sl,int sr,int x,int id1,int id2){
	if (sl <= l && r <= sr){
		tr[id2] = {0,0,calc(l,r,x),max(0,x),x};
		return;
	}
	int mid = l + (r - l >> 1);
	if (sl <= mid)
      update(l,mid,sl,sr,x,(tr[id1].l ? tr[id1].l : id1),tr[id2].l = makeNode(-1,0,0));
	if (sr > mid)
      update(mid+1,r,sl,sr,x,(tr[id1].r ? tr[id1].r : id1),tr[id2].r = makeNode(-1,0,0));
	if (!tr[id2].l) tr[id2].l = (tr[id1].l ? tr[id1].l : makeNode(tr[id1].flg,l,mid));
	if (!tr[id2].r) tr[id2].r = (tr[id1].r ? tr[id1].r : makeNode(tr[id1].flg,mid+1,r));
	tr[id2].sum = tr[tr[id2].l].sum+tr[tr[id2].r].sum;
	tr[id2].maxx = max(tr[tr[id2].l].maxx,tr[tr[id2].r].maxx);
}
```

然后这道题就做完了，注意**特判 $v_x =v_{n-x+1}$ 的情况以及不要全开 long long**。

# Code

```cpp
#include <bits/stdc++.h>
#define maxv 700005
#define maxn 200005
#define ll long long
using namespace std;
struct upd{
	int r,x,tl,tr;
}e[maxn<<1];
struct node{
	int l,r;
	ll sum;
	int maxx,flg;
}tr[maxv<<4];
int n,q,m,a[maxn],to[maxn],cnt,x,y,ndnum,top,root[maxn<<2];
vector<upd> v[maxv<<2];
inline ll calc(int l,int r,int x){
	if (x < l) return 0;
	else if (x > r) return 1ll*x*(r-l+1)-1ll*(l+r)*(r-l+1)/2;
	else return 1ll*x*(x-l+1)-1ll*(l+x)*(x-l+1)/2;
}
inline int makeNode(int x,int l,int r){
	tr[++ndnum] = {0,0,calc(l,r,x),max(0,x),x};
	return ndnum;
}
void update(int l,int r,int sl,int sr,int x,int id1,int id2){
	if (sl <= l && r <= sr){
		tr[id2] = {0,0,calc(l,r,x),max(0,x),x};
		return;
	}
	int mid = l + (r - l >> 1);
	if (sl <= mid)
		update(l,mid,sl,sr,x,(tr[id1].l ? tr[id1].l : id1),tr[id2].l = makeNode(-1,0,0));
	if (sr > mid)
		update(mid+1,r,sl,sr,x,(tr[id1].r ? tr[id1].r : id1),tr[id2].r = makeNode(-1,0,0));
	if (!tr[id2].l) tr[id2].l = (tr[id1].l ? tr[id1].l : makeNode(tr[id1].flg,l,mid));
	if (!tr[id2].r) tr[id2].r = (tr[id1].r ? tr[id1].r : makeNode(tr[id1].flg,mid+1,r));
	tr[id2].sum = tr[tr[id2].l].sum+tr[tr[id2].r].sum;
	tr[id2].maxx = max(tr[tr[id2].l].maxx,tr[tr[id2].r].maxx);
}
ll find(int l,int r,int ql,int qr,int id){
	if (tr[id].flg != -1) return calc(max(l,ql),min(r,qr),tr[id].flg);
	if (ql <= l && r <= qr) return tr[id].sum;
	else{
		int mid = l + (r - l >> 1);
		ll ans = 0;
		if (ql <= mid) ans += find(l,mid,ql,qr,tr[id].l);
		if (qr > mid) ans += find(mid+1,r,ql,qr,tr[id].r);
		return ans;
	}
}
int findp(int l,int r,int p,int id){
	if (tr[id].flg != -1) return l;
	if (l == r) return l;
	else{
		int mid = l + (r - l >> 1);
		if (tr[tr[id].l].maxx > p) return findp(l,mid,p,tr[id].l);
		else return findp(mid+1,r,p,tr[id].r);
	}
}
void tryins(int r,int x){
	r--;
	if (r < 0 || tr[root[top]].maxx <= x) return;
	int l = findp(0,a[m],x,root[top]);
	root[++top] = makeNode(-1,0,0);
	update(0,a[m],l,r,x,root[top-1],root[top]);
}
void change(int l,int r,upd x,int id){
	if (x.tl <= l && r <= x.tr) v[id].push_back(x);
	else{
		int mid = l + (r - l >> 1);
		if (x.tl <= mid) change(l,mid,x,id<<1);
		if (x.tr > mid) change(mid+1,r,x,id<<1|1); 
	}
}
void answer(int l,int r,int id){
	int flg1 = top,flg2 = ndnum;
	for (upd i : v[id]) tryins(i.r,i.x);
	if (l == r) cout << tr[root[top]].sum << "\n";
	else{
		int mid = l + (r - l >> 1);
		answer(l,mid,id<<1),answer(mid+1,r,id<<1|1); 
	}
	top = flg1,ndnum = flg2;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n >> q,m = (n+1)/2;
	for (int i = 1;i <= n;i++) cin >> a[i];
	for (int i = 1;i < m;i++){
		if (a[i] == a[n-i+1]) continue;
		to[i] = to[n-i+1] = ++cnt;
		e[cnt] = {max(a[i],a[n-i+1]),min(a[i],a[n-i+1]),1,0};
	}
	root[++top] = makeNode(a[m],0,a[m]);
	for (int i = 2;i <= q+1;i++){
		cin >> x >> y;
		e[to[x]].tr = i-1;
		a[x] = y;
		if (a[x] == a[n-x+1]) to[x] = to[n-x+1] = 0;
		else e[++cnt] = {max(a[x],a[n-x+1]),min(a[x],a[n-x+1]),i,0},to[x] = to[n-x+1] = cnt; 
	}
	for (int i = 1;i <= cnt;i++){
		if (e[i].tr == 0) e[i].tr = q+1;
		change(1,q+1,e[i],1);
	}
	answer(1,q+1,1);
	cerr << clock();
	return 0;
}
```
