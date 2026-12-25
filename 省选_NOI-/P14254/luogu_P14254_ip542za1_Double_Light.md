首先我们发现一个性质，所选的所有的点深度一定相同。

证明：设 $b_i$ 的深度为 $d_i$。显然 $S_1$ 包含 $d_1$。由于 $S_1$ 为所有其他集合的交，因此所有集合必定包含 $d_1$。又 $b_i$ 的深度一定是 $S_i$ 中最小的，于是有 $d_i\leq d_1$。又因为所有 $b_i$ 深度单调不降，有 $d_i\geq d_1$，因此对于所有 $i=1,2,\dots,k$，都有 $d_i=d_1$。

---

接下来我们考虑枚举 $b_1$，然后计算 $b_2\sim b_n$ 的方案数。考虑一个序列合法的充要条件，也就是满足以下全部条件：

- 所选的所有点深度一定相同。（条件 $1$）
- 第 $i$ 个点的子树深度（定义为子树中最深点的深度，记为 $m_i$）一定要大于等于 $m_1$，并且没选的点中子树深度最大的也要大于等于 $m_1$。（条件 $2$）
- 至少存在一个 $i\neq 1$，使得 $m_i=m_1$（条件 $3$），或者该层没选的点中子树深度最大的等于 $m_1$。（条件 $4$）

其中条件 $2$ 的意义是确保 $S_1$ 被交集所包含，条件 $3,4$ 的意义是确保 $S_1$ 与交集相等，前者强制约束了选出来的某个点对应的集合与 $S_1$ 相等，后者则是约束了 $S_{k+1}$ 的最大值与 $S_1$ 相同。并且交集的最小值必然是 $m_1$，因此也可以保证交集与 $S_1$ 相等。

我们可以预处理所有节点的深度和子树深度，对于 $b_1$，计算出该层深度等于 $m_1$ 的点个数 $cnt_1$ 和大于等于 $m_2$ 的点个数 $cnt_2$。

但是“至少存在”是不好做的，因此我们考虑容斥。原本要求的是满足条件 $1,2$ 且满足条件 $3$ 或 $4$ 的方案数，现在我们用如下方式表示：

- 同时满足条件 $1,2$ 的方案数，
- 减去满足条件 $1,2$ 但不满足条件 $3$ 的方案数，
- 再加上满足条件 $1,2$ 但不满足条件 $3$，却满足条件 $4$ 的方案数

---

我们先考虑第一步。求同时满足条件 $1,2$ 的方案数。

首先我们已经枚举了 $b_1$，那么我们可以在 $cnt_2$ 个数中选择 $k-1$ 个数构成排列，则答案为 $A_{cnt_2}^{k-1}$。

接下来考虑第二步。求满足条件 $1,2$ 但不满足条件 $3$ 的方案数。

那么我们可以选择的 $i$ 一定满足 $m_i>m_1$，同样要选出 $k-1$ 个构成排列。这样的节点个数为 $cnt_2-cnt_1$，于是答案为 $A_{cnt_2-cnt_1}^{k-1}$。

最后是第三步，也就是满足条件 $1,2$ 但不满足条件 $3$，却满足条件 $4$ 的方案数。

我们发现此时一定满足我选走的都是 $m_i>m_1$ 的点（条件 $2$），并且剩下的点中不存在 $m_i>m_1$ 的点（条件 $4$）。那么在这种情况下，$cnt_2-cnt_1$ 需要等于 $k-1$，方案数为 $(k-1)!$（所有满足条件的点构成一个排列）。

---

于是就做完了，但是需要特判两种情况：一是 $cnt_2\leq k$ 或者 $cnt_1=1$，此时根本选不出来合法的方案；二是在第二步的时候要满足 $cnt_2-cnt_1\geq k-1$，否则也无法同时满足条件 $1,2$ 但不满足条件 $3$。

在代码细节方面，可以把同一层的节点放到一个 `vector` 里，按照子树深度排序，二分可以找到 $cnt_1$ 和 $cnt_2$，然后也就没什么难以实现的地方了。

放个赛时代码：

```cpp
#include<iostream>
#include<vector>
#include<algorithm>
#define int long long
using namespace std;
int n,k;
const int mod=998244353;
struct EDGE{
	int u,v,nxt;
}edge[2000005];
int head[1000005],tot;
void add(int u,int v){
	edge[++tot]={u,v,head[u]};
	head[u]=tot;
}
int dep[1000005],maxdep[1000005];
int cnt[1000005];
vector<int>a[1000005];
int fac[1000005],inv[1000005];
int ksm(int x,int y){
	int ans=1;
	while(y){
		if(y%2)ans*=x;
		x*=x;
		y/=2;
		ans%=mod;x%=mod;
	}
	return ans;
}
void dfs(int x,int fa){
	dep[x]=dep[fa]+1;
	maxdep[x]=dep[x];
	cnt[dep[x]]++;
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].v;
		if(v==fa)continue;
		dfs(v,x);
		maxdep[x]=max(maxdep[x],maxdep[v]);
	}
	a[dep[x]].push_back(maxdep[x]);
}
int ans;
signed main(){
	//freopen("divide6.in","r",stdin);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=2;i<=n;i++){
		int u;
		cin>>u;
		add(u,i);add(i,u);
	}
	fac[0]=inv[0]=1;
	for(int i=1;i<=n;i++){
		a[i].push_back(0);
		fac[i]=fac[i-1]*i%mod;
		inv[i]=ksm(fac[i],mod-2);
	}
	dfs(1,0);
	for(int i=2;i<=maxdep[1];i++){
		sort(a[i].begin(),a[i].end());
	}
	for(int i=2;i<=n;i++){
		int d=dep[i];
		int cnt1,cnt2;//  = >= 
		int qwq=a[d].size()-1;
		int l=1,r=qwq,mid;
		while(l<=r){
			mid=(l+r)/2;
			if(a[d][mid]>=maxdep[i])cnt2=mid,r=mid-1;
			else l=mid+1;
		}
		l=1,r=qwq;
		cnt1=qwq+1;
		while(l<=r){
			mid=(l+r)/2;
			if(a[d][mid]>maxdep[i])cnt1=mid,r=mid-1;
			else l=mid+1;
		}
		cnt1=cnt1-cnt2;
		cnt2=qwq-cnt2+1;
		if(cnt2<=k||cnt1==1)continue;
		ans+=fac[cnt2-1]%mod*inv[cnt2-k]%mod;
		ans%=mod;
		if(cnt2-cnt1>=k-1){
			ans+=mod;
			ans-=fac[cnt2-cnt1]%mod*inv[(cnt2-cnt1)-(k-1)]%mod;
			ans%=mod;
		}
		if(cnt2-cnt1==k-1){
			ans+=fac[k-1]%mod;
			ans%=mod;
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
