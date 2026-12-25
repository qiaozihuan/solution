很显然，这是一个 dp 问题。

由题意知，我们的表达式是 $dp_i=\min(dp_j+v_i\times(sum_i-sum_j)+w_i)$，这个式子显然是一个斜率优化的式子，我们可以化成 $dp_i=\min(dp_j+v_i\times sum_i-v_i\times sum_j+w_i)$，这个式子的 $x$ 显然为 $sum_j$，$y$ 显然为 $dp_j$。由于 $sum_j$ 随着深度单调，我们显然可以维护凸包。

但值得注意的是，这是一个树上问题，所以肯定要支持回滚操作，所以我们必须维护回滚单调栈，同时查询必须使用二分（由于 $v_i$ 没有单调性）。

我当时这样想，然后写了一份 $70$ 分的代码。

~~~cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int n;
long long W[N],V[N];
struct tree {
	vector<pair<int,long long> >adj[N];
	long long sum[N],dp[N];
	int que[N],h=1,d=1;
	long long calc(int a,int b) {
		return (sum[b]-sum[a])*V[b]+W[b]+dp[a];
	}
	long double slope(int a,int b) {
		return (long double)(dp[a]-dp[b])/(long double)(sum[a]-sum[b]);
	}
	void add_edge(int u,int v,long long w) {
		adj[u].push_back({v,w});
		adj[v].push_back({u,w});
	}
	void dfs(int u,int f) {
		for(auto v:adj[u]) {
			if(v.first==f)continue;
			sum[v.first]=sum[u]+v.second;
			dfs(v.first,u);
		}
	}
	void dfs2(int u,int f) {
		for(auto v:adj[u]) {
			if(v.first==f)continue;
			if(h!=d) {
				int L=h,R=d-1;
				while(L<=R) {
					int mid=(L+R)/2;
					if(slope(que[mid],que[mid+1])<=V[v.first])L=mid+1;
					else R=mid-1;
				}
				dp[v.first]=calc(que[L],v.first);
			}
			else
			dp[v.first]=calc(que[h],v.first);
			int save,oldd=d;
			while(h<d&&slope(que[d-1],que[d])>=slope(que[d],v.first))d--;
			save=que[d+1];
			que[++d]=v.first;
			dfs2(v.first,u);
			que[d]=save;
			d=oldd;
		}
	}
}T;
int main() {
	scanf("%d",&n);
	for(int i=1;i<n;i++) {
		int u,v;
		long long w;
		scanf("%d%d%lld",&u,&v,&w);
		T.add_edge(u,v,w);
	}
	for(int i=2;i<=n;i++)scanf("%lld%lld",&W[i],&V[i]);
	T.dfs(1,-1);
	T.que[1]=1;
	T.dp[1]=0;
	T.dfs2(1,-1);
	for(int i=2;i<=n;i++)printf("%lld ",T.dp[i]);
}
~~~

这段代码 tle 了三个点，这是为什么呢？

注意到，代码中的加入可能反复弹出同样的点，最坏的时候复杂度会退化成 $O(n^2)$。这是很不理想的，但是由于我们的单调栈维护的是凸包，所以其斜率具有单调性，我们可以通过二分优化加入，时间复杂度 $O(n\log n)$。

::::info[CODE]
~~~cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+10;
int n;
long long W[N],V[N];
struct tree {
	vector<pair<int,long long> >adj[N];
	long long sum[N],dp[N];
	int que[N],h=1,d=1;
	long long calc(int a,int b) {
		return (sum[b]-sum[a])*V[b]+W[b]+dp[a];
	}
	long double slope(int a,int b) {
		return (long double)(dp[a]-dp[b])/(long double)(sum[a]-sum[b]);
	}
	void add_edge(int u,int v,long long w) {
		adj[u].push_back({v,w});
		adj[v].push_back({u,w});
	}
	void dfs(int u,int f) {
		for(auto v:adj[u]) {
			if(v.first==f)continue;
			sum[v.first]=sum[u]+v.second;
			dfs(v.first,u);
		}
	}
	void dfs2(int u,int f) {
		for(auto v:adj[u]) {
			if(v.first==f)continue;
			if(h!=d) {
				int L=h,R=d-1;
				while(L<=R) {
					int mid=(L+R)/2;
					if(slope(que[mid],que[mid+1])<=V[v.first])L=mid+1;
					else R=mid-1;
				}
				dp[v.first]=calc(que[L],v.first);
			}
			else
			dp[v.first]=calc(que[h],v.first);
			int save,oldd=d;
			int L=h+1,R=d;
			if(slope(que[d-1],que[d])>=slope(que[d],v.first)){
				while(L<=R) {
					int mid=(L+R)/2;
					if(slope(que[mid-1],que[mid])>=slope(que[mid],v.first))R=mid-1;
					else L=mid+1;
				}
			}
			d=R;
			save=que[d+1];
			que[++d]=v.first;
			dfs2(v.first,u);
			que[d]=save;
			d=oldd;
		}
	}
}T;
int main() {
	scanf("%d",&n);
	for(int i=1;i<n;i++) {
		int u,v;
		long long w;
		scanf("%d%d%lld",&u,&v,&w);
		T.add_edge(u,v,w);
	}
	for(int i=2;i<=n;i++)scanf("%lld%lld",&W[i],&V[i]);
	T.dfs(1,-1);
	T.que[1]=1;
	T.dp[1]=0;
	T.dfs2(1,-1);
	for(int i=2;i<=n;i++)printf("%lld ",T.dp[i]);
}
~~~
::::
