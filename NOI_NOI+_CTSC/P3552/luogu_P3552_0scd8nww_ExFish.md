TLE 的小朋友请注意：请使用高版本 C++。

这道题其实到最后是一个简单题，但是中间的证明过程是比较困难的。首先我们直接建图会发现这个是 $n$ 维超立方体，之前在模拟赛里也见过这个结论。

然后我们就有一个结论是把这个点集分为两个不相交的集合，则两个集合之间的边数不小于两个集合的大小中的较小值。这是因为一条边都有 $2^{n-1}$ 种路径**依次改变路径**，然后就可以证明出上述结论。然后还有在这上面删除 $k$ 条边后最多只有一个 $n\times k$ 以上个点的连通块。为什么呢？假设有两个连通块，它们之间必然有 $n\times k+1$ 条边，但是断不开这么多条边，所以它们是连通的，有就合法了。

知道这些之后你发现其实可以直接用一个 `unordered_set` 来维护访问过的点然后使用上述优化，也就是访问点 $\ge n\times k$ 绝对合法的性质来优化，你就过了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ld long double
#define ONLINE_JUDGE
const int N=1e6+10,M=1010;
int n,k;
char tmp;
ll a[N],st,ed;
unordered_set<ll>vis;
queue<ll>q;
bool link(ll u,ll v){
	if(!(u^v)) return 1;
	while(q.size())
		q.pop();
	vis.clear();
	for(int i=1;i<=k;i++) vis.insert(a[i]);
	q.push(u);
	vis.insert(u);
	int sz=1;
	while(q.size()){
		ll f=q.front();
		q.pop();
		for(ll i=0;i<n;i++){
			ll nxt=f^(1ll<<i);
			if(!(nxt^v)) return 1;
			if(vis.count(nxt)) continue;
			++sz;
			if(sz>n*k) return 1;
			vis.insert(nxt);
			q.push(nxt);
		}
	}
	return 0;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);	
	#ifndef ONLINE_JUDGE
		string FILEIO="P3552";
		freopen((FILEIO+".in").c_str(),"r",stdin);
		freopen((FILEIO+".out").c_str(),"w",stdout); 
	#endif
	cin>>n>>k;
	for(int j=0;j<n;j++){ cin>>tmp; st=(st<<1ll)+tmp-'0'; }
	for(int j=0;j<n;j++){ cin>>tmp; ed=(ed<<1ll)+tmp-'0'; }
	for(int i=1;i<=k;i++)
		for(int j=0;j<n;j++){ cin>>tmp;a[i]=(a[i]<<1ll)+tmp-'0'; }
	if(link(st,ed)&&link(ed,st)) // 不一定一边过去另一边就回得来，因为我们加了 nk 剪枝
		cout<<"TAK";
	else
		cout<<"NIE";
	return 0;
}

```

---

这道题犯低级错误太多了：

1. 把起点终点写成 $n$ 和 $k$ 了一次。
2. 一堆位运算没开 `long long` 挂了若干次。
3. 数组开小了一次。
4. 搜索起点终点一开始两次带入的都一样。
5. 队列忘记清空一次。
