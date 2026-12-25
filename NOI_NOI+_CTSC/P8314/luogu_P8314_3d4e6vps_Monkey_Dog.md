显然是二分，二分最终答案为 $x$，希望社区与公园相距的最大值不超过 $x$ 的情况下选最少得公园社区。

考虑贪心策略：在树上从下往上看，对于一个点首先子树内部的情况肯定是已经确定好了的，然后如果子树内距离这个点最远的，没有被匹配公园的社区（包括自己），与这个点这间的距离加上这个点到父亲的距离已经要大于 $x$ 了，并且子树内确定要选的公园社区也不能覆盖到这个没有被匹配的点。也就是说，子树内确定，这个点已经**必须要选**了，这时才会去选这个点（如果不选，那么继续向上考虑的话就更不可能有公园可以覆盖到这个没有被匹配的点了）。这样选完一定会是最少的选点情况。

考虑正确性，如果在没有满足贪心策略的时候就选这个点，也就是没有必须要选这个点的时候就选这个点 $p$，此时显然继续往上找到满足贪心策略的点 $q$，此时的这个 $q$ 一定能够覆盖所有需要被 $p$ 覆盖的点，并且覆盖更多的点，也就是说明 $q$ 点更优。

做法就是 DP，记录 $f_i$ 表示距离 $i$ 点最远的没有匹配的点的深度，$g_i$ 表示距离 $i$ 点最近的选择成为公园的社区的深度，对于每个点，考虑它的两个贪心条件就行。

注意最后要输出 $k$ 个点，并且对于根要是 $f_1$ 有值，那肯定要选一次根。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define X first
#define Y second
const int N=2e5+5;
int f[N],g[N],cnt,dt[N],n,m,P,ap[N];
vector<pair<int,int>> v[N];
vector<int> ans,anns;
void dfs(int x,int fa,int l,int lst){
	int mxf=0,mng=P;
	for(auto i:v[x]){
		if(i.X==fa)continue;
		dt[i.X]=dt[x]+i.Y;
		dfs(i.X,x,l,i.Y);
		mxf=max(mxf,f[i.X]);
		mng=min(mng,g[i.X]);
	}
	mxf=max(mxf,dt[x]);
	if(mng!=P&&l-(mng-dt[x])>=mxf-dt[x])g[x]=mng;
	else if(mxf-dt[x]+lst>l)g[x]=dt[x],cnt++,ans.push_back(x);
	else f[x]=mxf;
}
bool ck(int x){
	for(int i=1;i<=n;i++)f[i]=0,g[i]=P;
	cnt=0;ans.clear();dt[1]=1;
	dfs(1,0,x,0);
	if(f[1])cnt++,ans.push_back(1);
	return cnt<=m; 
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1,x,y,w;i<n;i++)cin>>x>>y>>w,
	v[x].push_back({y,w}),v[y].push_back({x,w}),P+=w;
	P++;
	int l=0,r=P,mid,as;
	while(l<=r){
		mid=(l+r)/2;
		if(ck(mid))as=mid,r=mid-1,anns=ans;
		else l=mid+1;
	}
	cout<<as<<'\n';
	for(int i:anns)cout<<i<<' ',ap[i]=1;
	for(int i=1,j=anns.size()+1;j<=m&&i<=n;i++)if(!ap[i])cout<<i<<' ',j++;
}
```
