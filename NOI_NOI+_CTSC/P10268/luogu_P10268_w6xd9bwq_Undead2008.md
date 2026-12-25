将兼容关系视为边，答案为所有连通块权值的和的平方和减去所有点的权值的平方和。

考虑对 $m$ 分块，对于左右端点在同一个块中的询问直接暴力，对于端点在不同块中的询问按照左端点所在的块为第一关键字，右端点为第二关键字排序。

维护 $L$ 和 $R$ 两个指针表示当前连了下标 $\in (L,R)$ 的边，一并处理左端点在同一个块中的询问：

- 首先先将 $R$ 向右移动，直到大于当前询问的右端点；
- 然后记录当前状态；
- 再将 $L$ 向左移动，直到小于当前询问的左端点；
- 当前的 $(L,R)$ 刚好是所询问的区间；
- 然后还原当前状态为记录的状态。

可以用可撤销并查集来维护这些操作。若块长取 $\sqrt{n}$，时间复杂度 $O(n\sqrt{n}\log n)$。

```cpp
#include"bits/stdc++.h"
using namespace std;
#define int long long
const int maxn = 200010;
const int mo = 1e9+7;
int ksm(int b,int t){
	int ret=1;
	while(t){
		if(t&1)ret=1ll*ret*b%mo;
		b=1ll*b*b%mo,t>>=1;
	}
	return ret;
}
int inv(int x){
	return ksm(x,mo-2);
}
int n,m,q,b,bc,a[maxn],ans,alpha;
int f[maxn],sz[maxn],dep[maxn],Ans[maxn];
struct edge{int u,v;}e[maxn];
stack<pair<pair<int,int>,int> >st;
int ff(int x){return f[x]==x?x:ff(f[x]);}
void merge(int u,int v,int o){
	if((u=ff(u))==(v=ff(v)))return;
	if(dep[u]>dep[v])swap(u,v);
	ans=(ans-sz[u]*sz[u]%mo+mo-sz[v]*sz[v]%mo+mo)%mo;
	int O=(dep[u]==dep[v]);
	f[u]=v,dep[v]+=O,sz[v]=(sz[v]+sz[u])%mo;
	ans=(ans+sz[v]*sz[v]%mo)%mo;
	if(o)st.push({{u,v},O});
}
void cancel(int u,int v,int o){
	ans=(ans-sz[v]*sz[v]%mo+mo)%mo;
	f[u]=u,dep[v]-=o,sz[v]=(sz[v]-sz[u]+mo)%mo;
	ans=(ans+sz[u]*sz[u]%mo+sz[v]*sz[v]%mo)%mo;
}
void Clear(){while(st.size())cancel(st.top().first.first,st.top().first.second,st.top().second),st.pop();}
struct Node{int l,r,Id;};
bool cmp(Node u,Node v){return u.r<v.r;}
vector<Node>vec[maxn];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++)
		cin>>a[i],f[i]=i,sz[i]=a[i],dep[i]=1,
		ans=(ans+sz[i]*sz[i]%mo)%mo;
	alpha=ans;
	for(int i=1;i<=m;i++)
		cin>>e[i].u>>e[i].v;
	b=sqrt(m),bc=m/b;
	for(int i=1,l,r;i<=q;i++){
		cin>>l>>r;
		if(l/b==r/b){
			for(int j=l;j<=r;j++)
				merge(e[j].u,e[j].v,1);
			Ans[i]=(ans-alpha+mo)%mo;
			Clear();
		}else vec[l/b].push_back({l,r,i});
	}
	for(int Id=0;Id<=bc;Id++){
		ans=alpha;
		for(int i=1;i<=n;i++)
			f[i]=i,sz[i]=a[i],dep[i]=1;
		int L=b*(Id+1)-1,R=L+1;
		sort(vec[Id].begin(),vec[Id].end(),cmp);
		for(int j=0;j<vec[Id].size();j++){
			while(R<=vec[Id][j].r)merge(e[R].u,e[R].v,0),R++;
			while(L>=vec[Id][j].l)merge(e[L].u,e[L].v,1),L--;
			Ans[vec[Id][j].Id]=(ans-alpha+mo)%mo;
			Clear();
			L=b*(Id+1)-1;
		}
	}
	for(int i=1;i<=q;i++)
		cout<<1ll*Ans[i]*inv((1ll*n*(n-1))%mo)%mo<<'\n';
}
```
