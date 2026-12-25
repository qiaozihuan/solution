听说这比赛好题多就来补了，然后写这篇记录一下。

### update:
2025/6/16修改了下标的笔误。
### 题目：
[Link](https://www.luogu.com.cn/problem/P12499)，我觉得形式化题意挺详细了。

### 式子推导：
方便理解起见，我们设对于每组 $f(x,u,v)$ 其中满足处于 $u→v$ 路径上且离 $x$ 最近的点为 $y$，则有 $f(x,u,v)= dis(y,v)$。

原式：
$$
\frac{1}{n}\sum_{x = 1}^{n}f(x,u,v)\ge\frac{1}{2} dis(u,v) + k
$$
通分：
$$
2\times \sum_{x = 1}^{n}f(x,u,v)\ge n\times dis(u,v) + 2\times n\times k
$$
将变量移至一侧：
$$
2\times \sum_{x = 1}^{n}f(x,u,v) -n\times dis(u,v)\ge   2\times n\times k
$$
由于在无向树上，则有：
$$
\text {对于}x \in [1,n] \text {，都有}dis(u,v)=dis(y,u)+dis(y,v)=f(x,u,v)+f(x,v,u)
$$
代入进式子：
$$
2\times \sum_{x = 1}^{n}f(x,u,v) -n\times (f(x,u,v)+f(x,v,u))\ge   2\times n\times k
$$
等价为：
$$
2\times \sum_{x = 1}^{n}f(x,u,v) -\sum_{x = 1}^{n} (f(x,u,v)+f(x,v,u))\ge   2\times n\times k
$$
继续化简：
$$
\sum_{x = 1}^{n}(f(x,u,v) -f(x,v,u))\ge   2\times n\times k
$$
化简到这一步已经差不多了，但因为 $f$ 并不好求，所以我们将前面的式子再次代入：
$$
\sum_{x = 1}^{n}(dis(y,v)-dis(y,u))\ge   2\times n\times k
$$
由于在无向树上，可以用 $x$ 将 $y$ 代掉:
$$
\sum_{x = 1}^{n}((dis(x,v)-dis(x,y))-(dis(x,u)-dis(x,y)))\ge   2\times n\times k
$$
化简:
$$
\sum_{x = 1}^{n}(dis(x,v)-dis(x,u))\ge   2\times n\times k
$$
分开：
$$
\sum_{x = 1}^{n}dis(x,v)-\sum_{x = 1}^{n}dis(x,u)\ge   2\times n\times k
$$
设 $Q(u)=\sum_{x = 1}^{n}dis(x,u)$

则最终式子为:
$$
Q(v)-Q(u)\ge 2\times n\times k
$$
到这里就很好求了，对于每个 $u$ 求一下 $Q(u)$，换根就可以处理。然后 $Q(u)$ 排序之后，每次固定右端点后的这个式子的答案具有单调性，双指针指 $v$ 和 $u$ 就做完了。换根和双指针 $O(n)$，但排序 $O(n\log n)$，总的时间复杂度是 $O(n\log n)$。
### Code:
代码比较简单，但是我写了所以放了。

```
#include<bits/stdc++.h>
using namespace std;
#define ll long long 
const int MAXN=1e6+5;
ll t,n,k;
ll s[MAXN],f[MAXN],dis[MAXN];
struct Edge{
	int v,w;
};
vector<Edge> e[MAXN];
void dfs(int u,int fa){
	for(int i=0;i<e[u].size();i++){
		ll v=e[u][i].v,w=e[u][i].w;
		if(v!=fa){
			dis[v]=dis[u]+w;
			dfs(v,u);
			s[u]+=s[v];
		}
	}
}
void solve(int u,int fa){
	for(int i=0;i<e[u].size();i++){
		ll v=e[u][i].v,w=e[u][i].w;
		if(v!=fa){
			f[v]=f[u]+(n-2*s[v])*w;
			solve(v,u);
		}
	}
}
int main(){
	cin>>t;
	while(t--){
		cin>>n>>k;
		for(int i=1;i<=n;i++) e[i].clear();
		for(int i=1;i<=n-1;i++){
			ll u,v,w;
			cin>>u>>v>>w;
			s[u]=s[v]=1;
			f[u]=f[v]=0;
			dis[u]=dis[v]=0;
			e[u].push_back(Edge{v,w});
			e[v].push_back(Edge{u,w});
		}
		dfs(1,-1);
		for(int i=1;i<=n;i++) f[1]+=dis[i];
		solve(1,-1);
		sort(f+1,f+n+1);
		//cout<<f[1]<<"\n";
		ll l=1,ans=0;
		for(int r=1;r<=n;r++){
			while(f[r]-f[l]>=2*n*k) l++;
			ans+=l-1;
		}
		cout<<ans<<"\n";
	}
	return 0;
}
```
