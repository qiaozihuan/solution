# Solution

考虑扫描线，并且使用单调栈维护每个颜色的后缀 $\rm min$，问题显然变为：

维护若干个可重集合 $S_{1,2,\cdots,n}$，有下列操作：

1. $S_{i}$ 插入或删除 $x$（对 $l \le i \le r$）；
2. 询问 $S_i$ 的最大值。

这个问题貌似很难直接做，但是注意到**所有删数的操作 $(l,r,x)$，都对应一个加数的操作 $(l,r,x)$ 与之完全相同**，因此可以直接标记永久化，树套树。

复杂度 $O(n \log^2 n + q \log n)$，据说卡常。

学习了题解区用 `priority_queue` 代替 `multiset` 的方法：开两个堆，分别维护删数和加数。

UPD：这个问题直接做也是不难的，但是需要下放标记，大常数 $O(n \log^2 n)$。

-----

实际上，如果把问题抽象出来，很容易发现也可以用整体二分解决。常数很小，也许能过。

鉴于题解区没有整体二分做法，所以我实现了整体二分。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MAXM=1e6+10;
int n,q,c[MAXN],a[MAXN],ans[MAXM];
vector<pair<int,int>> qr[MAXN];
stack<int> st[MAXN];
struct INFO {int op,l,r,v;};
int tr[MAXN];
#define mid (l+r>>1)
void Update(int pos,int v) {
	while(pos<=n) tr[pos]+=v,pos+=pos&-pos;
	return ;	
}
void update(int l,int r,int v){
	return Update(l,v),Update(r+1,-v),void();	
}
int query(int pos) {
	int ans=0;
	while(pos) ans+=tr[pos],pos-=pos&-pos;
	return ans;	
}
void solve(int l,int r,vector<INFO> qr) {
	if(l==r||qr.empty()) {
		for(auto pr:qr) if(pr.op==1) ans[pr.v]=l;
		return ;
	}
	vector<INFO> L,R;
	for(auto pr:qr) {
		if(pr.op==2) {
			if(pr.v>mid) R.push_back(pr),update(pr.l,pr.r,1);
			else L.push_back(pr);
		}
		else if(pr.op==3) {
			if(pr.v>mid) R.push_back(pr),update(pr.l,pr.r,-1);
			else L.push_back(pr);
		}
		else {
			int cnt=query(pr.l);
			if(cnt) R.push_back(pr);
			else L.push_back(pr);
		}
	}
	for(auto pr:R) if(pr.op==2) update(pr.l,pr.r,-1);
	else if(pr.op==3) update(pr.l,pr.r,1);
	vector<INFO>().swap(qr);
	solve(mid+1,r,R),solve(l,mid,L);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>c[i];
	ffor(i,1,n) cin>>a[i];
	vector<INFO> vc;
	ffor(i,1,n) st[i].push(0);
	ffor(i,1,q) {
		int l,r;
		cin>>l>>r,qr[r].push_back({l,i});	
	}
	ffor(i,1,n) {
		while(a[i]<a[st[c[i]].top()]) {
			int u=st[c[i]].top();
			st[c[i]].pop();
			vc.push_back({3,st[c[i]].top()+1,u,a[u]});
		}
		vc.push_back({2,st[c[i]].top()+1,i,a[i]});
		st[c[i]].push(i);
		for(auto pr:qr[i]) vc.push_back({1,pr.first,i,pr.second});
	}
	solve(0,n,vc);
	ffor(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}
```
