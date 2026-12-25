假设 $n,m,q$ 同阶。

一个 DAG 如果满足 $1$ 号点可以到达其余任意点当且仅当除了一号点，其余点的入度都 $>0$，证明考虑拓扑排序的过程即可。

那么我们对于每个 $i$，预处理出 $r_i$ 表示对于左端点是 $i$ 的情况，右端点需要 $\ge r_i$ 才能满足条件。这个是简单的，只需要对于每个点维护一个 set，然后每次就是要找到所有点的 set 中的最小值的最大值是多少，再维护一个全局的 set 即可。

然后对于每次询问，不难发现 $l'\le L,r'\ge R$，除了 $l'=L$ 或者 $r'=R$ 的情况，我们发现 $[l',r']$ 必然是上面这 $n$ 个 $[i,r_i]$ 区间中的一个，直接二分出满足 $[L,R]\subset [i,r_i]$ 的区间，然后使用 st 表维护区间最小的 $r_i-i$ 即可。

还有离散化等若干细节，时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,p,u[1100005],v[1100005],w[1100005],q,ans[1100005],l[1100005],r[1100005],x[1100005],dg[1100005],R[1100005],flag,f[1100005][25],pos,lg[1100005],b[1100005];
multiset<int>st[1100005],st2;
vector<int>ve[1100005];
int query(int l,int r){
	int k=lg[r-l+1];
	return min(f[l][k],f[r-(1<<k)+1][k]);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>p;
	for(int i=1;i<=m;i++)cin>>u[i]>>v[i]>>w[i],b[i]=w[i];
	cin>>q;
	for(int i=1;i<=q;i++)cin>>l[i]>>r[i]>>x[i],b[m+2*i-1]=l[i],b[m+2*i]=r[i];
	sort(b+1,b+m+2*q+1);
	for(int i=1;i<=m;i++)w[i]=lower_bound(b+1,b+m+2*q+1,w[i])-b,dg[v[i]]++,st[v[i]].insert(w[i]),ve[w[i]].emplace_back(i);
	for(int i=1;i<=q;i++)l[i]=lower_bound(b+1,b+m+2*q+1,l[i])-b,r[i]=lower_bound(b+1,b+m+2*q+1,r[i])-b;
	for(int i=2;i<=n;i++)if(!dg[i])flag=1;
	if(flag){
		while(q--)cout<<"No\n";
		return 0;
	}
	for(int i=2;i<=n;i++)st2.insert(*st[i].begin());
	for(int i=1;i<=m+2*q;i++)R[i]=1e18;
	for(int i=1;i<=m+2*q;i++){
		for(int x:ve[i-1]){
			st[v[x]].erase(st[v[x]].find(i-1));
			st2.erase(st2.find(i-1));
			if(st[v[x]].size())st2.insert(*st[v[x]].begin());
			else flag=1;
		}
		if(flag)break;
		R[i]=*st2.rbegin(),pos=i,f[i][0]=b[R[i]]-b[i];
	}
	for(int i=2;i<=pos;i++)lg[i]=lg[i>>1]+1;
	for(int i=1;i<=20;i++)for(int j=1;j+(1<<i)-1<=pos;j++)f[j][i]=min(f[j][i-1],f[j+(1<<i-1)][i-1]);
	for(int i=1;i<=q;i++){
		int l=::l[i],r=::r[i],x=::x[i];
		int ans=1e18;
		if(R[l]!=1e18&&b[R[l]]<=b[r]){cout<<"Yes\n";continue;}
		int xx=lower_bound(R+1,R+pos+1,r)-R;
		if(xx<=l&&xx!=pos+1)ans=min(ans,query(xx,min(l,pos)));
		if(xx!=1)ans=min(ans,b[r]-b[xx-1]);
		cout<<(ans-b[r]+b[l]<=x?"Yes\n":"No\n");
	}
	return 0;
}
```
