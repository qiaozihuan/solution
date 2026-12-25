一道不错的题。

由于题目要求输出区间并之后的和，直接维护无论用什么都非常困难，所以我们考虑对于每个值维护它对哪些位置有贡献。

考虑用 `set` 维护连续段。假设我当前维护值 $x$，对于两个连续段中间的一段区间，记为 $[L,R]$，$x$ 对区间 $[L,R]$ 是没有贡献的。那么我们在询问的时候就相当于二维数点，那么这个问题就是一个三维偏序问题。

树套树貌似空间会炸（也许写树状数组可以卡？），直接写个 cdq 分治就行了。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1e5+5,V=1e5;
int n,q;
struct node{
	int l,r;
	inline bool operator<(const node&b)const{return r<b.r;} 
};
set<node>f[Maxn];
struct Node{
	int l,r,val;
};
vector<Node>del[Maxn];
Node s[Maxn];
struct Query{
	int l,r,id;
}Q[Maxn];
ll ans[Maxn];
ll t[Maxn];
inline void add(int x,int p){
	for(;x<=n;x+=x&-x)t[x]+=p;
}
inline void clear(int x){
	for(;x<=n;x+=x&-x)t[x]=0;
}
inline ll query(int l){
	ll res=0;
	for(int x=n;x;x-=x&-x)res+=t[x];
	for(int x=l-1;x;x-=x&-x)res-=t[x];
	return res;
}
inline void work(int id,int x,int l,int r){
	int L=l,R=r;
	vector<node>Del;
	auto it=f[x].lower_bound((node){0,l});
	if((*it).l>l){
		auto it1=prev(it);
		if((*it).l<=r)del[id].push_back({(*it1).r+1,(*it).l-1,x});
		del[id].push_back({(*it1).r+1,l-1,-x});
	}
	for(;it!=f[x].end();it++){
		if((*it).l>r){
			auto it1=prev(it);
			if(R>(*it1).r){
				del[id].push_back({(*it1).r+1,(*it).l-1,x});
				del[id].push_back({R+1,(*it).l-1,-x});
			}
			break;
		}
		R=max(R,(*it).r);
		if(Del.empty())L=min(L,(*it).l);
		else del[id].push_back({Del.back().r+1,(*it).l-1,x});
		Del.push_back(*it);
	}
	
	for(node i:Del)f[x].erase(i);
	f[x].insert({L,R});
}
void solve(int l,int r){
	if(l==r)return;
	int mid=l+r>>1;
	solve(l,mid);solve(mid+1,r);
	int len=0;
	for(int i=l;i<=mid;i++)for(Node j:del[i])if(j.l<=j.r)s[++len]=j;
	sort(s+1,s+1+len,[&](Node i,Node j){return i.l<j.l;});
	sort(Q+mid+1,Q+r+1,[&](Query i,Query j){return i.l<j.l;});
	int p=1;
	for(int i=mid+1;i<=r;i++){
		if(ans[Q[i].id]==-1)continue;
		while(p<=len&&s[p].l<=Q[i].l)add(s[p].r,s[p].val),p++;
		ans[Q[i].id]+=query(Q[i].r);
	}
	for(int i=1;i<p;i++)clear(s[i].r);
}
signed main(){
	n=read();q=read();memset(ans,-1,sizeof ans);
	for(int i=1;i<=V;i++)f[i].insert({0,0}),f[i].insert({n+1,n+1});
	for(int i=1;i<=q;i++){
		int op=read();
		if(op==1){
			int l=read(),r=read(),x=read();
			work(i,x,l,r);
		}else{
			ans[i]=0;
			Q[i].l=read();Q[i].r=read();Q[i].id=i;
		}
	}solve(1,q);
	for(int i=1;i<=q;i++)if(~ans[i])printf("%lld\n",ans[i]);
	return 0;
}
/*
11 3
1 6 8 4
2 7 7
2 2 4
*/
```
