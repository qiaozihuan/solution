# Solution

将问题稍微转化一下。

有 $S=\sum a_i$ 个小球排成一列，在 $S+1$ 个空隙中放了 $n-1$ 个隔板（允许放在相同隔板中。不过这道题没有）。

而最终目标状态是隔板按照等差数列排列。每次操作可以新增一个隔板或者删掉一个隔板，问最小的操作次数。

这显然就是两个隔板集合的对称差的大小。进一步，只需要求出这两个集合的交的大小。

因此问题再次转化为：给定你 $n$ 个整数 $s_1$、$s_2$、$\cdots$、$s_n$，处理 $q$ 次询问，第 $i$ 次询问形如有多少个 $j$ 满足 $q_j \mid s_i$。

这个问题肯定是不好做的。

但是注意到 $q$ 应当是 $S$ 的因子，所以本质上的 $s$ 和 $q$ 都只有 $O(d(S))$ 个（你可以将 $s$ 转化为 $\gcd(s,S)$），也容易使用狄利克雷前缀和刻画它们的整除关系。

那么现在需要分解质因数。当然你可以 Pollard-Rho。

考虑分解出所有 $\le 10^6$ 的质因子。剩余的数如果 $\neq 1$，质因子一定都 $>10^6$，那么最多 $2$ 个。

所以我们可以设 $v = pq$，其中 $p$ 的所有质因子 $\le 10^6$，$q$ 所有质因子都 $> 10^6$。

显然 $p_1q_1 \mid p_2q_2$ 等价于 $p_1 \mid q_1$ 且 $p_2 \mid q_2$（因为 $p$ 和 $q$ 的质因子集合不交），所以可以暴力枚举 $q$ 之间的整除关系，使用狄利克雷前缀和刻画 $p$ 之间的整除关系。

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,ans[MAXN],a[MAXN],q,qr[MAXN],s,mul=1;
vector<int> p;
map<int,vector<pair<int,int>>> mp;
map<int,vector<int>> upd;
void dfs(int dep,int u,vector<int>& d) {
	if(dep==p.size()) return d.push_back(u),void();
	dfs(dep+1,u,d);
	if((mul/u)%p[dep]==0) dfs(dep,u*p[dep],d);
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>a[i],s+=a[i],a[i]+=a[i-1];
	cin>>q;
	ffor(i,1,q) cin>>qr[i],ans[i]=-1;
	ffor(i,1,n-1) a[i]=__gcd(a[i],s);
	int tmp=s;
	ffor(i,2,1000000) if(tmp%i==0) {
		p.push_back(i);
		while(tmp%i==0) mul*=i,tmp/=i;
	}
	ffor(i,1,q) if(s%qr[i]==0) mp[qr[i]/__gcd(qr[i],mul)].push_back({__gcd(qr[i],mul),i});
	ffor(i,1,n-1) upd[a[i]/__gcd(a[i],mul)].push_back(__gcd(a[i],mul));
	vector<int> d;
	dfs(0,1,d);
	sort(d.begin(),d.end());
	reverse(d.begin(),d.end());
	for(auto mzx:mp) {
		int v1=mzx.first;
		auto vc=mzx.second;
		map<int,int> pre;
		for(auto pr:upd) if(pr.first%v1==0) for(auto id:pr.second) pre[id]++;
		for(auto pid:p) for(auto did:d) if(did%pid==0) pre[did/pid]+=pre[did];
		for(auto pr:vc) ans[pr.second]=pre[pr.first];
	}
	ffor(i,1,q) if(ans[i]==-1) cout<<ans[i]<<'\n';
	else cout<<(n-1+s/qr[i]-1-2*ans[i])<<'\n';
	return 0;
}
```
