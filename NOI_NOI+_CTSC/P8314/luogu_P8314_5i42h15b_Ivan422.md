赛时思路几乎完全正确，对代码细节的掌握不当导致差一点就能做出来了。题目比较典，这里简要说一下：一棵树，选择 $k$ 个点使得所有点到它们的距离**最大距离最小**。注意有边权，但是数据范围完全不像人 $2\times 10^5$。

一开始我们都会往**重心**的方面想，但是带了边权一般的算法好像就假了？所以我们再次阅读题干，发现距离具有单调性，考虑二分答案。那么我们 check 的就是长度为 $x$ 为限制，最少所需放置的公园数是否 $\le k$。

具体的我们如何 check 呢？考虑**贪心**。具体的，我们考虑在一颗子树内：（图是随机的，不按照真实比例绘制）

![](https://cdn.luogu.com.cn/upload/image_hosting/as1kv87u.png)

从叶子开始考虑，如果**提前用掉公园**，那么当前子树内显然如果没到必要是不会出现**白点**的，那么此时往子树上看，父亲节点显然是会**少到父亲的距离 $l$ 的范围贡献**的，这不优。所以一定要在最极限的情况下用公园。这个贪心思路是简单的，但是我们要维护**一个点子树内最深的白点**，直接获得是困难的。

因此，我们考虑用 DP 的形式来辅助求解。具体的，我们进入 DFS 后，定义两个值：$f_u$ 表示以 $u$ 为根的子树的最大**白点**深度，也就是最大贡献长度。$g_u$ 表示以 $u$ 为根的子树，公园覆盖区域（黄色边和点）还能往父节点撑的距离（如果**为正**那么其**本身其实也以及被覆盖到了**）。那么转移跟着实际意义就可以了。

这避免了二次枚举检查等问题，降低了时间复杂度。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define fi first
#define se second
const int N=2e5+10;
const ll inf=1e12;
int n,k; vector<pair<int,ll>>e[N];
ll f[N],g[N],ckv; vector<int> park; 
bool used[N];
void dfs(int p,int fa){
	f[p]=0; g[p]=-inf;
	for(auto v:e[p])if(v.fi^fa){
		dfs(v.fi,p);
		if(f[v.fi]+v.se>ckv){ // ohno.
			park.push_back(v.fi); 
			f[v.fi]=-inf; // can't update son at all.
			g[v.fi]=ckv; // notice: v can reach ckv, needn't -w. 
		}
		f[p]=max(f[p],f[v.fi]+v.se); // max son move up w.
		g[p]=max(g[p],g[v.fi]-v.se); // max reach -= w, used.
	}
	if(g[p]>=f[p]) f[p]=-inf; // can't updated and reached at all.
	return;
}
bool check(ll x){
	park.clear();
	ckv=x, dfs(1,0);
	if(f[1]>=0) park.push_back(1); // have son that not solved, added.
	if(park.size()>k) return 0;
	return 1;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<n;i++){
		int u,v; ll w;
		cin>>u>>v>>w;
		e[u].push_back({v,w});
		e[v].push_back({u,w});
	}
	ll l=0, r=2e14+5;
	while(l+1<r){
		ll mid=(l+r)/2; 
		if(check(mid)) r=mid;
		else l=mid;
	}
	cout<<r<<"\n"; check(r);
	for(auto v:park) used[v]=1;
	for(int i=1;i<=n&&park.size()<k;i++)
		if(!used[i]) park.push_back(i);
	for(auto v:park) cout<<v<<" ";
	return 0;
}
```
