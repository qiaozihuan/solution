666 本来神人做法场切了道紫，被 Solwek 搞成蓝了，凭啥相邻难度能调整。/kk

不管了，我们钦定这题是紫，用紫题做法搞一手，感觉题解区还没有相同的做法。

## 思路

字典序最小，考虑贪心，编号从小到大填排列，那么我们希望每次填的数都尽可能小。

分类讨论，如果当前我们要填的是树边，那么直接就把当前能填的最小值给填进去，这肯定是没有问题的。

如果要填的是非树边，那么我们需要保证它对应的那条链上所有的边权都小于它。那么有一个暴力做法，就是先遍历该链上的所有边，把没填过的边找出来，编号从小到大依次填没填过的最小值即可，填完链之后把这条非树边填了即可。

发现这玩意最坏是 $O(n^2)$ 的，考虑优化一下。

要维护树上链信息，我们直接起手树剖，现在问题转化为：每次对于 $O(\log n)$ 个区间，快速找出其中所有没被填过的边。找出这些边之后，我们是可以先排序然后依次遍历填数的，因为每个数最多被填一次，所以均摊是对的。

这样的结构不禁让我们想到 ODT，初始是全白，每次 `split` 出一些颜色段，取出其中白色段填数，并将整个区间推平为黑色。

但是我们发现，这样去查询的复杂度是 $O(W+B)$ 的，虽然感觉期望复杂度很可能是对的，但是还是太玄乎了。

我们忽然想到一个好办法，既然黑色段对于我们的查询来说是没有贡献的，那我们完全可以直接扔掉所有黑色段，这样每次就只会查询到所有白色段，而 $O(W) \le O(\sum w)$，所以这一部分均摊 $O(n\log n)$。

然后就做完了吗？

每次怎么找能用的最小颜色呢？其实不需要任何手法，我们发现按这个填法，用过的数必然形成一个前缀，那么直接维护当前颜色指针即可。

## 做法

树剖，然后 ODT，注意染完之后不要放回 `set`。

时间复杂度：$O(n\log^2n)$，注意这里双 $\log$ 是来自树剖和 `split` 的。

## 代码

```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
#define DB double
#define LL long long
#define comp complex<double>
#define int long long
//#define int __int128
//const int mod=1e9+7;
//const int mod=998244353;
const LL inf=0x3f3f3f3f,INF=0x3f3f3f3f3f3f3f3f,Inf=0x66ccff66ccff;
const DB pi=acos(-1);
namespace FastIO{
	inline int read(int mod=0){
		int x=0,f=1;char ch=getchar();
		if(mod==0){while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}}
		else{while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x*10%mod+ch-48)%mod;ch=getchar();}}
		return x*f;}
	#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
	char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
	inline int rd(){
		int x=0,f=1;char ch=getchar();
		while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
		return x*f;
	}//8(:D
}
using namespace FastIO;
using namespace std;
set<PII>st;
vector<PII>tmp;
vector<int>id;
struct Edge{int u,v,w;bool b;}edg[300005];
vector<PII>g[300005];
int fa[300005],siz[300005],dep[300005];
int hson[300005],top[300005],dfn[300005],nfd[300005];
int tofa[300005],ans[300005],tot=0;
void dfs1(int x,int fat){
	fa[x]=fat,dep[x]=dep[fat]+1,siz[x]=1;
	for(PII pii:g[x]){
		int y=pii.first;
		if(y==fat)continue;tofa[y]=pii.second;
		dfs1(y,x),siz[x]+=siz[y];
		if(siz[y]>siz[hson[x]])hson[x]=y;
	}
}
void dfs2(int x,int fat){
	dfn[x]=++tot,nfd[tot]=x;
	if(hson[x])top[hson[x]]=top[x],dfs2(hson[x],x);
	for(PII pii:g[x]){
		int y=pii.first;
		if(y==fat||y==hson[x])continue;
		top[y]=y,dfs2(y,x);
	}
}
bool vis[300005];
bool check(int m){
	for(int i=1;i<=m;++i)vis[edg[i].w]=1;
	for(int i=1;i<=m;++i)if(!vis[i])return 0;
	return 1;
}
signed main(){
	int n=read(0),m=read(0);
	for(int i=1;i<=m;++i)edg[i].u=read(0),edg[i].v=read(0);
	for(int i=1;i<n;++i){
		int id=read(0);edg[id].b=1;
		g[edg[id].u].push_back({edg[id].v,id});
		g[edg[id].v].push_back({edg[id].u,id});
	}dfs1(1,0),top[1]=1,dfs2(1,0),st.insert({1,n}),tot=0;
	for(int i=1;i<=m;++i){
		if(edg[i].b){
			if(edg[i].w)continue;
			else{
				if(dep[edg[i].u]<dep[edg[i].v])swap(edg[i].u,edg[i].v);
				int l=dfn[edg[i].u],r=dfn[edg[i].u];
				auto it=st.lower_bound(make_pair(l,0));
				if(it!=st.begin()){--it;
					int ll=(*it).first,rr=(*it).second;
					if(rr>=l)st.erase(it),st.insert({l,rr}),st.insert({ll,l-1});
				}
				it=st.lower_bound(make_pair(r+1,0));
				if(it!=st.begin()){--it;
					int ll=(*it).first,rr=(*it).second;
					if(rr>r)st.erase(it),st.insert({ll,r}),st.insert({r+1,rr});
				}tmp.clear();
				auto itl=st.lower_bound(make_pair(l,0)),itr=st.lower_bound(make_pair(r+1,0));
				while(itl!=itr)tmp.push_back(*itl),++itl;
				for(PII pii:tmp)st.erase(pii);
				edg[i].w=++tot;
			}
		}
		else{
			id.clear();
			int x=edg[i].u,y=edg[i].v;
			while(top[x]!=top[y]){
				if(dep[top[x]]<dep[top[y]])swap(x,y);
				int l=dfn[top[x]],r=dfn[x];
				auto it=st.lower_bound(make_pair(l,0));
				if(it!=st.begin()){--it;
					int ll=(*it).first,rr=(*it).second;
					if(rr>=l)st.erase(it),st.insert({l,rr}),st.insert({ll,l-1});
				}
				it=st.lower_bound(make_pair(r+1,0));
				if(it!=st.begin()){--it;
					int ll=(*it).first,rr=(*it).second;
					if(rr>r)st.erase(it),st.insert({ll,r}),st.insert({r+1,rr});
				}tmp.clear();
				auto itl=st.lower_bound(make_pair(l,0)),itr=st.lower_bound(make_pair(r+1,0));
				while(itl!=itr)tmp.push_back(*itl),++itl;
				for(PII pii:tmp){
					for(int i=pii.first;i<=pii.second;++i)
						id.push_back(tofa[nfd[i]]);
					st.erase(pii);
				}
				x=fa[top[x]];
			}
			if(dep[x]<dep[y])swap(x,y);
			if(x!=y){
				int l=dfn[y]+1,r=dfn[x];
				auto it=st.lower_bound(make_pair(l,0));
				if(it!=st.begin()){--it;
					int ll=(*it).first,rr=(*it).second;
					if(rr>=l)st.erase(it),st.insert({l,rr}),st.insert({ll,l-1});
				}
				it=st.lower_bound(make_pair(r+1,0));
				if(it!=st.begin()){--it;
					int ll=(*it).first,rr=(*it).second;
					if(rr>r)st.erase(it),st.insert({ll,r}),st.insert({r+1,rr});
				}tmp.clear();
				auto itl=st.lower_bound(make_pair(l,0)),itr=st.lower_bound(make_pair(r+1,0));
				while(itl!=itr)tmp.push_back(*itl),++itl;
				for(PII pii:tmp){
					for(int i=pii.first;i<=pii.second;++i)
						id.push_back(tofa[nfd[i]]);
					st.erase(pii);
				}
			}
			sort(id.begin(),id.end());
			for(int j:id)edg[j].w=++tot;
			edg[i].w=++tot;
		}
	}
	if(!check(m)){
		while(1);
	}
	for(int i=1;i<=m;++i)printf("%lld ",edg[i].w);
	printf("\n");
	return 0;
}
```
