一道可爱的数据结构。

如果只有一个文件后缀名的话，那就是树链剖分板子了。

现在有很多个，我们可以考虑给每一个后缀名都开一个线段树，但是这样会炸空间，所以我们需要动态开点。

操作 $1$ 的 LCA 操作此时可以直接用树链剖分实现。操作 $2$ 就是普通的查询，操作 $3$ 就是先跑一遍操作 $2$，再删一次就可以了。

另外对于字符串转编号的操作，我直接用的 `unordered_map`，虽然常数大但是挺方便的。

### AC code

~~代码有点长，过不去不要紧，多调一下就出来了。~~

记住一定要想清楚你用的**这个点原来的编号**还是**这个点的新编号**。


```cpp
#include<bits/stdc++.h>
#define N 500005
using namespace std;
int n,m,syx,dep[N],son[N],top[N],siz[N],f[N],id[N],cnt,rt[N],yhb;
struct Seg{
	int l,r,sum;
}a[N*20];
vector<int>e[N];
unordered_map<string,int>qwq;
void dfs(int u,int fa){
	dep[u]=dep[fa]+1,f[u]=fa;siz[u]=1;
	for(int i=0;i<e[u].size();++i){
		int v=e[u][i];
		if(v!=fa){
			dfs(v,u);siz[u]+=siz[v];
			if(siz[v]>siz[son[u]])son[u]=v;
		}
	}
}
void dfs2(int u,int t){
	id[u]=++cnt;top[u]=t;
	if(!son[u])return;
	dfs2(son[u],t);
	for(int i=0;i<e[u].size();++i){
		int v=e[u][i];
		if(v!=f[u]&&v!=son[u])dfs2(v,v);
	}
}
void pushup(int x){
	a[x].sum=a[a[x].l].sum+a[a[x].r].sum;
}
int update(int x,int l,int r,int k){
	if(!x)x=++yhb;
	//else a[++yhb]=a[x],x=yhb;
	if(l==r)a[x].sum++;
	else{
		int mid=(l+r)>>1;
		if(k<=mid)a[x].l=update(a[x].l,l,mid,k);
		else a[x].r=update(a[x].r,mid+1,r,k);
		pushup(x);
	}
	return x;
}
int query(int x,int l,int r,int ql,int qr){
	if(!x)return 0;
	if(ql<=l&&r<=qr)return a[x].sum;
	int mid=(l+r)>>1,ans=0;
	if(ql<=mid)ans+=query(a[x].l,l,mid,ql,qr);
	if(qr>mid)ans+=query(a[x].r,mid+1,r,ql,qr);
	return ans;
}
int del(int x,int l,int r,int ql,int qr){
	if(!x)return 0;
	if(ql<=l&&r<=qr){
		a[x].sum=0;return 0;
	}
	int mid=(l+r)>>1;
	if(ql<=mid)a[x].l=del(a[x].l,l,mid,ql,qr);
	if(qr>mid)a[x].r=del(a[x].r,mid+1,r,ql,qr);
	pushup(x);
	if(!a[x].sum)return 0;
	return x;
}
int lca(int x,int y){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		x=f[top[x]];
	}
	return dep[x]<dep[y]?x:y;
}
int dist(int x,int y){
	return dep[x]+dep[y]-2*dep[lca(x,y)];
}
int query(int x,int y,int k){
	int ans=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		ans+=query(rt[k],1,n,id[top[x]],id[x]);
		x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	ans+=query(rt[k],1,n,id[x],id[y]);
	return ans;
}
void del(int x,int y,int k){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		rt[k]=del(rt[k],1,n,id[top[x]],id[x]);
		x=f[top[x]];
	}
	if(dep[x]>dep[y])swap(x,y);
	rt[k]=del(rt[k],1,n,id[x],id[y]);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<n;++i){
		int u,v;cin>>u>>v;
		e[u].push_back(v);e[v].push_back(u);
	}
	dfs(1,0);dfs2(1,1); 
	for(int i=1;i<=n;++i){
		int k;cin>>k;
		for(int j=1;j<=k;++j){
			string s;cin>>s;
			if(!qwq.count(s))qwq[s]=++syx;
			rt[qwq[s]]=update(rt[qwq[s]],1,n,id[i]);
		} 
	}
	while(m--){
		string s;
		cin>>s;
		if(s[0]=='q'){
			cin>>s;
			int u,v;cin>>u>>v;
			if(s[1]=='p')cout<<dist(u,v)<<'\n';
			else{
				cin>>s;
				s.erase(0,2);
				if(!qwq.count(s))cout<<"0\n";
				else cout<<query(u,v,qwq[s])<<'\n';
			}
		}
		else{
			cin>>s;int u,v;cin>>u>>v;
			cin>>s;s.erase(0,2);
			if(!qwq.count(s))cout<<"0\n";
			else cout<<query(u,v,qwq[s])<<'\n',del(u,v,qwq[s]);
		}
	}
	return 0;
}
```
