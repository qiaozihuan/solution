好题。

但是三个特殊性质没有一个对正解有启发作用的，差评。

从最简单的情况入手：环上有 $0$，也就是断成链了。

显然的观察：如果棋子在链的一端，那么链长为奇数则先手必胜，反之先手必败。这是因为，当前操作者一定只能清空边权，否则对方可以走回来并清空，就输了。

好好好，然后呢？

1. 如果棋子在奇链上，那么两边至少有一边的长度为奇数。先手往其方向走一步并清空边权，必胜。

2. 如果棋子在偶链上，且两边的长度都为奇数，那也是先手必胜。

3. 如果棋子在偶链上，且两边的长度都为偶数，容易发现无论先手如何操作都会让后手换先进入前两种状态，因此先手必败。

于是我们解决了链的情况：如果 $len$ 为奇数，答案为 $len+1$；否则为 $\frac{len}{2}$。

再考虑环。奇环自然是先手必胜，答案为 $len$。偶环呢？

容易发现偶环的情况下谁先清空边权谁就输了。

关键结论：将所有 $a_i$ 同时加一个整数 $M \ge -\min\{a_i\}$，胜负状态必然不变。

证明：如果无法移动，那意味着当前棋子两端都是 $0$。那么所有 $a_i$ 同时加 $1$，必胜方必然可以让对方面对棋子两端都是 $1$ 的情况，那对方不得不清空边权，即胜。可以归纳到加任意整数的情况（要保证 $a_i \ge 0$）

于是我们直接将所有 $a_i$ 减去 $\min\{a_i\}$，就回到了链上的问题。

这些操作均容易用线段树维护，于是本题在 $O(q \log m)$ 的时间内解决。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=300005;
int n,q,a[N];
inline int f(int len){ return (len&1) ? len+1 : len/2; }
struct Node{ int mn,l,r,len,ans; }t[N<<2];
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
inline Node pushup(Node a,Node b){
	Node c;
	c.len=a.len+b.len;
	if(a.mn<b.mn){
		c.mn=a.mn;
		c.l=a.l; c.r=a.r+b.len;
		c.ans=a.ans;
	}
	else if(a.mn>b.mn){
		c.mn=b.mn;
		c.r=b.r; c.l=b.l+a.len;
		c.ans=b.ans;
	}
	else{
		c.mn=a.mn;
		c.l=a.l; c.r=b.r;
		c.ans=a.ans+b.ans+f(a.r+b.l);
	}
	return c;
}
inline void build(int u,int l,int r){
	if(l==r) return t[u].mn=a[l],t[u].len=1,void();
	int mid=l+r>>1;
	build(ls(u),l,mid); build(rs(u),mid+1,r);
	t[u]=pushup(t[ls(u)],t[rs(u)]);
}
inline void update(int u,int l,int r,int x,int y){
	if(l==r) return t[u].mn=y,void();
	int mid=l+r>>1;
	if(x<=mid) update(ls(u),l,mid,x,y); else update(rs(u),mid+1,r,x,y);
	t[u]=pushup(t[ls(u)],t[rs(u)]);
}
inline Node query(int u,int l,int r,int ql,int qr){
	if(l>=ql&&r<=qr) return t[u];
	int mid=l+r>>1;
	if(qr<=mid) return query(ls(u),l,mid,ql,qr);
	if(ql>mid) return query(rs(u),mid+1,r,ql,qr);
	return pushup(query(ls(u),l,mid,ql,qr),query(rs(u),mid+1,r,ql,qr));
}
inline int qry(int l,int r){
	Node ret=query(1,1,n,l,r);
	if(ret.mn&&(ret.len&1)) return ret.len;
	return ret.ans+f(ret.l+ret.r);
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	build(1,1,n);
	while(q--){
		int op; cin>>op;
		if(op==1){
			int x,y; cin>>x>>y;
			update(1,1,n,x,y);
		}
		else{
			int l,r; cin>>l>>r;
			cout<<qry(l,r)<<'\n';
		}
	}
	return 0;
}
```
