不难发现发现从一个点乘坐 $x$ 次火车能到达的位置是一段区间，那么考虑倍增。记 $[l_{i,j},r_{i,j}]$ 表示从 $i$ 点乘坐 $2^j$ 次火车能到达的区间，$[l_{i,0},r_{i,0}]$ 即满足 $a_j<b_j$ 且 $i\in[a_j,a_j+k)$ 的最大的 $b_i$，和满足 $a_j>b_j$ 且 $i\in(a_j-k,a_j]$ 的最小的 $b_i$，这可以扫描线求出。然后考虑 $l_{i,j}$ 和 $r_{i,j}$ 的计算，即 $[l_{i,j-1},r_{i,j-1}]$ 跳 $2^{j-1}$ 次能跳到的区间，可得 $\displaystyle[l_{i,j},r_{i,j}]=[\min_{x=l_{i,j-1}}^{r_{i,j-1}}l_{x,j-1},\max_{x=l_{i,j-1}}^{r_{i,j-1}}r_{x,j-1}]$，可以使用线段树简单维护。对于每次询问，按 $j$ 从大到小跳 $2^j$ 步，这里的跳也可以用线段树维护，跳到第一次 $t\in[l,r]$ 即可。时间复杂度 $\mathcal O(n\log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,k,m,q,s,t,a[200005],b[200005],l[100005][25],r[100005][25],lg[100005];
vector<int>ve1[200005],ve2[200005],ve3[200005],ve4[200005];
multiset<int>st;
class Segment_Tree{public:
	struct tree{int l,r,maxx,minx;}tr[400005];
	void pushup(int u){
		tr[u].maxx=max(tr[u<<1].maxx,tr[u<<1|1].maxx);
		tr[u].minx=min(tr[u<<1].minx,tr[u<<1|1].minx);
	}
	void build(int u,int l,int r,int x){
		tr[u].l=l,tr[u].r=r;
		if(l==r){tr[u].maxx=::r[r][x],tr[u].minx=::l[l][x];return;}
		int mid=l+r>>1;
		build(u<<1,l,mid,x),build(u<<1|1,mid+1,r,x);
		pushup(u);
	}
	int query1(int u,int l,int r){
		if(tr[u].l>=l&&tr[u].r<=r)return tr[u].maxx; 
		int mid=tr[u].l+tr[u].r>>1,res=0;
		if(l<=mid)res=max(res,query1(u<<1,l,r));
		if(r>mid)res=max(res,query1(u<<1|1,l,r));
		return res;
	}
	int query2(int u,int l,int r){
		if(tr[u].l>=l&&tr[u].r<=r)return tr[u].minx; 
		int mid=tr[u].l+tr[u].r>>1,res=1e18;
		if(l<=mid)res=min(res,query2(u<<1,l,r));
		if(r>mid)res=min(res,query2(u<<1|1,l,r));
		return res;
	}
}sgt[21];
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>k>>m;
	for(int i=2;i<=n;i++)lg[i]=lg[i>>1]+1;
	for(int i=1;i<=m;i++){
		cin>>a[i]>>b[i];
		if(a[i]<b[i])ve1[a[i]].emplace_back(b[i]),ve2[min(a[i]+k,b[i])].emplace_back(b[i]);
		else ve3[a[i]].emplace_back(b[i]),ve4[max(a[i]-k,b[i])].emplace_back(b[i]);
	}
	for(int i=1;i<=n;i++){
		for(int v:ve1[i])st.insert(v);
		for(int v:ve2[i])st.erase(st.find(v));
		if(!st.size())r[i][0]=i;else r[i][0]=*st.rbegin();
	}
	for(int i=n;i;i--){
		for(int v:ve3[i])st.insert(v);
		for(int v:ve4[i])st.erase(st.find(v));
		if(!st.size())l[i][0]=i;else l[i][0]=*st.begin();
	}
	sgt[0].build(1,1,n,0);
	for(int i=1;i<=20;i++){
		for(int j=1;j<=n;j++)l[j][i]=sgt[i-1].query2(1,l[j][i-1],r[j][i-1]),r[j][i]=sgt[i-1].query1(1,l[j][i-1],r[j][i-1]);
		sgt[i].build(1,1,n,i);
	}
	cin>>q;
	while(q--){
		cin>>s>>t;
		int l=s,r=s,ans=0;
		for(int i=20;~i;i--){
			int x=sgt[i].query2(1,l,r),y=sgt[i].query1(1,l,r);
			if(x<=t&&t<=y)continue;
			l=x,r=y,ans+=1<<i;
		}
		int x=sgt[0].query2(1,l,r),y=sgt[0].query1(1,l,r);
		cout<<(x<=t&&t<=y?ans+1:-1)<<"\n";
	}
}
```
