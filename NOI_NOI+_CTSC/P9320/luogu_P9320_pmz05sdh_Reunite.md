ODT 简单典题，话说这和 [CF1638E](https://www.luogu.com.cn/problem/CF1638E) 唯一的区别不就是多了一个树上距离的代价。

考虑经典延迟贡献 tag，区间推平就 ODT 暴力维护，考虑一起在推平的时候做掉权值改变的贡献，先记录即将要变成颜色的当前累积权值 $tg_i$，每次加上当前现在权值和于第一次加入这个权值的累积权值的差，即为这一段时间内所有的贡献。树上距离就随便算算就好。因为是一段连续区间，上个 BIT 就行。

复杂度 $O(n\log n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <set>
#define int long long
#define itt set <node> :: iterator
using namespace std;

int n,m,q,tm;
int t[200005];
int tg[200005];
int lg[200005];
int dfn[200005];
int dep[200005];
int mi[20][200005];
vector <int> g[200005];
struct node{int l,r,c,x;};
bool operator < (node p,node q){return p.l==q.l?p.r<q.r:p.l<q.l;}
set <node> st;

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline int get(int u,int v){return dfn[u]<dfn[v]?u:v;}

inline int LCA(int u,int v){
	if(u==v) return u;
	if((u=dfn[u])>(v=dfn[v])) swap(u,v);
	int d=lg[v-u++];
	return get(mi[d][u],mi[d][v-(1<<d)+1]);
}

inline void dfs(int u,int fa){
	dep[u]=dep[fa]+1;
	dfn[u]=++tm;
	mi[0][dfn[u]]=fa;
	for(int v:g[u]) if(v^fa) dfs(v,u);
	return ;
}

inline int dis(int u,int v){return dep[u]+dep[v]-2*dep[LCA(u,v)];}

inline void add(int x,int k){while(x<=m) t[x]+=k,x+=x&-x;return ;}
inline int ask(int x){int s=0;while(x) s+=t[x],x^=x&-x;return s;}
inline void add(int l,int r,int x){add(l,x),add(r+1,-x);return ;}

inline itt split(int R){
	auto it=st.upper_bound({R+1,0,0,0});
	if(it==st.begin()||((*prev(it)).r)<=R) return it;
	it--;
	int l=(*it).l,r=(*it).r,c=(*it).c,x=(*it).x;
	st.erase(it);
	st.insert({l,R,c,x});
	st.insert({R+1,r,c,x});
	return st.find({R+1,r,c,x});
}

inline void merge(int l,int r,int u){
	auto R=split(r),L=split(l-1),it=L;
	while(it!=R){
		int lf=(*it).l,rt=(*it).r,v=(*it).c,x=(*it).x;
		add(lf,rt,tg[v]-x-dis(u,v));
		it++;
	}
	st.erase(L,R);
	st.insert({l,r,u,tg[u]});

	return ;
}

inline int get(int pos){
	auto it=*prev(st.upper_bound({pos+1,0,0,0}));
	return tg[it.c]-it.x;
}

signed main(){
	in(n),in(m),in(q);
	for(int i=1;i<=m;i++){
		int x;
		in(x);
		st.insert({i,i,x,0});
	}
	for(int i=1;i<n;i++){
		int u,v;
		in(u),in(v);
		g[u].emplace_back(v);
		g[v].emplace_back(u);
	}
	for(int i=2;i<=n;i++) lg[i]=lg[i>>1]+1;
	dfs(1,0);
	for(int j=1;j<=lg[n];j++)
		for(int i=1;i+(1<<j)-1<=n;i++)
			mi[j][i]=get(mi[j-1][i],mi[j-1][i+(1<<(j-1))]);
	while(q--){
		char c[3];
		scanf("%s",c+1);
		if(c[1]=='t'){
			int l,r,c;
			in(l),in(r),in(c);
			merge(l,r,c);
		}
		if(c[1]=='e'){
			int u,v;
			in(u),in(v);
			tg[u]+=v;
		}
		if(c[1]=='q'){
			int x;
			in(x);
			printf("%lld\n",ask(x)+get(x));
		}
	}

	return 0;
}
```
