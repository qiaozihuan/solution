20min 通过，简单套路题。

求最终答案的最大值，发现我们的策略与最终答案有关，因此经典做法，考虑二分答案。这样我们只关心答案是否不小于 mid，可以把不小于 mid 的值改为 $1$，否则改为 $0$。

这是一个队列的形式，直接做比较复杂，考虑模拟手玩一下。我们用 $f(x,y,z)$ 表示三个数的中位数。

对于 $n=7$，我们发现答案为 $f(7,f(1,2,3),f(4,5,6))$。这是一个函数嵌套的形式，本质是一棵树。考虑建树。

想到这一步就很简单了，我们算出每个子树最少需要填入多少个 $1$ 才能让这个子树的根变为 $1$。边界就是 $0,1,+\infty$ 这三种。每次去最小值和次小值就可以转移了。

时间复杂度 $O(N\log V)$。

```c++
#include <bits/stdc++.h>
#define int long long
using namespace std;

int n,m;
const int N=1e6+10;
int a[N],pos[N];
int d[N];
bool vis[N];
int f[N];
vector<int>g[N];
int newp;

int dfs(int u){
	if(u<=n){
		if(vis[u])return (f[u]==0?1000000:0);
		return 1;
	}
	int tmp[3],tot=0;
	for(int v:g[u]){
		tmp[tot]=dfs(v);
		++tot;
	}
	sort(tmp,tmp+3);
	return tmp[0]+tmp[1];
}

bool check(){
	for(int i=1;i<=n;i++)f[i]=0;
	for(int i=1;i<=m;i++)f[pos[i]]=d[i];
	int cnt=0;
	for(int i=m+1;i<=n;i++)cnt+=d[i];
	return dfs(newp)<=cnt;
}

void solve(){
	cin>>n>>m;
	for(int i=1;i<=m;i++)cin>>a[i]>>pos[i],vis[pos[i]]=1;
	for(int i=m+1;i<=n;i++)cin>>a[i];
	int L=1,R=10000000000;
	queue<int>q;
	for(int i=1;i<=n;i++)q.push(i); 
	newp=n;
	while((int)q.size()>1){
		int x=q.front();
		q.pop();
		int y=q.front();
		q.pop();
		int z=q.front();
		q.pop();
		++newp;
		g[newp].push_back(x);
		g[newp].push_back(y);
		g[newp].push_back(z);
		q.push(newp);
	}
	
	while(L<R){
		int mid=(L+R+1)>>1;
		for(int i=1;i<=n;i++)d[i]=(a[i]>=mid);
		if(check())L=mid;
		else R=mid-1;
	}
	cout<<L<<'\n';
}
signed main() {
    freopen("ball.in", "r", stdin);
    freopen("ball.out", "w", stdout);
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

	solve();

    return 0;
}
```
