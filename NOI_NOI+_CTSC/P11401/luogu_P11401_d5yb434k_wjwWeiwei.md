对串建出 SAM，则只需对每个结点求出其代表的 endpos 集合对应的魔法值的严格前缀最大值个数。


这个显然可以在 fail 树上做线段树合并，对每个线段树结点维护其内部的前缀最大值集合的个数，最大值，最小值即可均摊做到 $O(n\log n)$。


代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=2e5+5,P=998244353;
const int INF=1e9;
struct node{
	int son[26],fa,len;
}tr[N];
int n,cnt,las;
int a[N];
int cre(int x){tr[++cnt].fa=-1,tr[cnt].len=x;return cnt;}
void init(){cnt=-1,las=cre(0);}
int clone(int x){tr[++cnt]=tr[x];return cnt;}
int rt[N];
void ins(int x){
	int p=las,cur=cre(tr[las].len+1);
	while((~p)&&!tr[p].son[x])tr[p].son[x]=cur,p=tr[p].fa;
	if(p==-1)tr[cur].fa=0;
	else{
		int q=tr[p].son[x];
		if(tr[q].len==tr[p].len+1)tr[cur].fa=q;
		else{
			int nq=clone(q);tr[nq].len=tr[p].len+1;
			tr[q].fa=tr[cur].fa=nq;
			while((~p)&&tr[p].son[x]==q)tr[p].son[x]=nq,p=tr[p].fa;
		}
	}
	las=cur; 
}
basic_string<int>e[N];
string s;
struct SGT{
	#define ls(p) tr[p].ls
	#define rs(p) tr[p].rs
	struct myd{
		int ls,rs,ma,mi,sz;
	}tr[N<<5];
	int pcn;
	inline void pu(int p){
		tr[p].ma=max(tr[ls(p)].ma,tr[rs(p)].ma);
		tr[p].mi=min(tr[ls(p)].mi,tr[rs(p)].mi);
		tr[p].sz=tr[ls(p)].sz+tr[rs(p)].sz;
	}
	void upd(int &p,int l,int r,int x){
		if(!p)p=++pcn;
		if(l==r){
			tr[p].sz++;tr[p].ma=tr[p].mi=a[l]; 
			return ;
		}
		int mid=(l+r)>>1;
		if(x<=mid)upd(tr[p].ls,l,mid,x);
		else upd(tr[p].rs,mid+1,r,x);
		pu(p);
	}
	void era(int &p,int l,int r,int x){
		if(tr[p].mi>x)return ;
		if(l==r){
			tr[p]=tr[0];p=0;
			return ;
		}
		int mid=(l+r)>>1;
		era(ls(p),l,mid,x);
		era(rs(p),mid+1,r,x);
		pu(p);
		if(tr[p].sz==0)tr[p]=tr[0],p=0;
	}
	int merge(int u,int v,int l,int r){
		if(!u||!v)return u|v;
		if(l==r)return assert(0),0;
		int mid=(l+r)>>1;
		ls(u)=merge(ls(u),ls(v),l,mid);
		rs(u)=merge(rs(u),rs(v),mid+1,r);
		era(rs(u),mid+1,r,tr[ls(u)].ma);
		pu(u);
		if(tr[u].sz==0)tr[u]=tr[0],u=0; 
		return u;
	}
}sgt;
ll ans[N];
void dfs(int u){
	for(auto v:e[u]){
		dfs(v);
		rt[u]=sgt.merge(rt[u],rt[v],1,n);
	}
	ans[tr[u].len+1]-=sgt.tr[rt[u]].sz,ans[tr[tr[u].fa].len+1]+=sgt.tr[rt[u]].sz;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>s;
	n=s.length();
	for(int i=1;i<=n;i++)cin>>a[i];
	init();
	for(int i=0;i<n;i++)ins(s[i]-'a');
	int u=0;
	sgt.tr[0]={0,0,-INF,INF,0};
	for(int i=1;i<=n;i++)u=tr[u].son[s[i-1]-'a'],sgt.upd(rt[u],1,n,i);
	for(int i=1;i<=cnt;i++)e[tr[i].fa].push_back(i);
	for(auto v:e[0])dfs(v);
	for(int i=1;i<=n;i++)ans[i]+=ans[i-1],cout<<ans[i]<<" ";
	cout<<"\n";
	return 0;
}
```
