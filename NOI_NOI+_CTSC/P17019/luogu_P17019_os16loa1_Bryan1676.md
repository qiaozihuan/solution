## [ROI 2026 Day1] 泰莫利亚的调查 题解

模拟赛搬了 RI 大神的线性版本，赛时会了一个猎奇的单 log 做法，写一下。

转化题意为选 $k$ 条不交链最大化权值。

首先给树钦定一个链剖分结构，要求所有选的链必须只包含重链，容易想到重链应该首先连到往下传递链最长的那个儿子上面，问题转化为选 $k$ 个链头，最大化重链上的权值和。

然后发现这个可能有问题，如果一个点选了多个儿子，它的重链应该改一下连到权最大的那个，也就是说，如果一个点目前最大的选择的儿子边长度为 $w$，那么所有权大于 $w$ 的边连的儿子的重链贡献会变成 $len+w'-w$，将每个点的儿子根据连边边权排序重编号一遍直接线段树维护即可。

实现时可以把每个连边权值大于重儿子权的儿子的贡献直接先设为 $len+w'-w_{hson}$，因为反正也不会比重儿子先选到。

给出代码实现：

```
#include<bits/stdc++.h>
using namespace std;

#define int long long
#define PII pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define pb emplace_back
#define ivoid inline void

const int inf=2e9;
const int maxn=1e6+10;
int T,n,fa[maxn],w[maxn],sum[maxn],vis[maxn],m;
int hson[maxn],id[maxn],inv[maxn];
vector<int> son[maxn],bson[maxn];
vector<PII> e[maxn];

struct SegMentTree{
	#define ls u<<1
	#define rs u<<1|1
	#define m0 ((l[u]+r[u])>>1)
	int l[maxn<<2],r[maxn<<2],mx[maxn<<2],pos[maxn<<2],tag[maxn<<2];
	void init(){
		memset(l,0,sizeof(l));
		memset(r,0,sizeof(r));
		memset(mx,0,sizeof(mx));
		memset(pos,0,sizeof(pos));
		memset(tag,0,sizeof(tag));
	}
	void pushdown(int u){
		if(tag[u]){
			mx[ls]+=tag[u];
			mx[rs]+=tag[u];
			tag[ls]+=tag[u];
			tag[rs]+=tag[u];
			tag[u]=0;
		}
	}
	void pushup(int u){
		if(mx[ls]>=mx[rs]) mx[u]=mx[ls],pos[u]=pos[ls];
		else mx[u]=mx[rs],pos[u]=pos[rs];
	}
	void build(int u,int l0,int r0){
		l[u]=l0,r[u]=r0,pos[u]=l0,tag[u]=0;
		if(l0==r0) return mx[u]=sum[inv[l0]],void();
		build(ls,l0,m0);
		build(rs,m0+1,r0);
		pushup(u);
	}
	void change(int u,int pos,int x){
		if(l[u]==r[u]){
//			cout<<"change:"<<l[u]<<" "<<r[u]<<" "<<x<<"\n";
			return mx[u]=x,void();
		}
		pushdown(u);
		if(pos<=m0) change(ls,pos,x);
		else change(rs,pos,x);
		pushup(u);
	}
	void modify(int u,int l0,int r0,int x){
		if(l[u]==l0&&r[u]==r0){
			mx[u]+=x;
			tag[u]+=x;
			return;
		}
		pushdown(u);
		if(r0<=m0) modify(ls,l0,r0,x);
		else if(l0>m0) modify(rs,l0,r0,x);
		else modify(ls,l0,m0,x),modify(rs,m0+1,r0,x);
		pushup(u); 
	}
	int query(){return pos[1];}
	int qpos(int u,int pos){
		if(l[u]==r[u]) return mx[u];
		pushdown(u);
		if(pos<=m0) return qpos(ls,pos);
		else return qpos(rs,pos);
	}
	#undef ls
	#undef rs
	#undef m0
}t;

bool cmp(int a,int b){return w[a]>w[b];}

void dfs(int x){
	for(auto u:e[x]) if(u.fi^fa[x]){
//		cerr<<"son:"<<x<<" "<<u.fi<<"\n";
		son[x].pb(u.fi);
		fa[u.fi]=x;
		w[u.fi]=u.se;
		dfs(u.fi);
	}
}
void dfs1(int x){
	for(auto u:son[x]){
		dfs1(u);
		if(sum[u]+w[u]>sum[hson[x]]+w[hson[x]]) hson[x]=u;
	}
	if(hson[x]) sum[x]=sum[hson[x]]+w[hson[x]];
	else sum[x]=0;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	int sumw=0;
	for(int i=1,a,b,c;i<n;i++){
		cin>>a>>b>>c;
		e[a].pb(mk(b,c));
		e[b].pb(mk(a,c));
		sumw+=c;
	}
	dfs(1);
	dfs1(1);
	if(m==1){
		cout<<2*sumw-sum[1]<<"\n";
		return 0;
	}
	for(int i=1;i<=n;i++) sort(son[i].begin(),son[i].end(),cmp);
	int cnt=0;
	inv[++cnt]=1;
	id[1]=1;
	for(int i=1;i<=n;i++){
		bson[i].clear();
		for(auto u:son[i]) if(u^hson[i]){
			inv[++cnt]=u;
			id[u]=cnt;
			bson[i].pb(u);
		}
	}
	int ans=0;
	t.build(1,1,cnt);
	for(int i=1;i<=n;i++){
		while(!bson[i].empty()&&w[bson[i].back()]<=w[hson[i]]){
			bson[i].pop_back();
		}
		for(auto u:bson[i]) t.change(1,id[u],sum[u]+w[u]);
	}
	int stt=inf;
	for(int _=1;_<=m;_++){
		if(t.mx[1]<=0){
			stt=_;
			break;
		}
		int p=inv[t.query()],f=fa[p],temp=p;
		if(f&&w[p]>vis[f]){
			ans+=(w[p]-vis[f]);
			while(!bson[f].empty()&&w[bson[f].back()]<=w[p]){
				int tmp=bson[f].back();
				t.change(1,id[tmp],sum[tmp]);
				bson[f].pop_back();
			}
			if(!bson[f].empty()){
				int L=id[bson[f][0]],R=id[bson[f].back()];
				t.modify(1,L,R,vis[f]-w[p]);
			}
			vis[f]=w[p];
		}
		ans+=sum[p];
		while(hson[p]){
			vis[p]=w[hson[p]];
			if(!bson[p].empty()){
				int L=id[bson[p][0]],R=id[bson[p].back()];
				t.modify(1,L,R,-w[hson[p]]);
			}
			p=hson[p];
		}
		t.change(1,id[temp],-inf);
		cout<<2*sumw-ans<<"\n";
	}
	for(int i=stt;i<=m;i++) cout<<2*sumw-ans<<"\n";
	return 0;
}
```
