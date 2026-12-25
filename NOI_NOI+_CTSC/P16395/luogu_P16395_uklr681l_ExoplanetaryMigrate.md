参考 [P2633](https://www.luogu.com.cn/problem/P2633) ，考虑每个点建一棵根到这个点的路径的主席树，维护颜色出现次数。用树上差分的方法就能统计出路径上某个节点维护的区间的出现次数总数（就是 $cnt_x+cnt_y-cnt_{\operatorname{LCA}(x,y)}-cnt_{\operatorname{father}_{\operatorname{LCA}(x,y)}}$）。然后递归查找出现次数不少于 $\frac{|S|}{k}$ 的数，如果当前区间的总出现次数小于这个阈值直接停止递归，否则继续查找。这样单次复杂度与答案个数相关，是 $O(k \log n)$ 的，可以通过。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;
void debug(int u){
	cerr<<u<<"-\n";
}
inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
constexpr int N=500007,TZ=2e7+7;

int rt[N],a[N],b[N];
int tot,len;
struct node{
    int val,lc,rc,cnt;
}tr[TZ];
int cpy(int u){
	tot++;
	tr[tot]=tr[u];
	return tot;
}  
#define lc(u) tr[u].lc
#define rc(u) tr[u].rc
vector<int>G[N];
int update(int u,int l,int r,int x){
	int v=cpy(u);
	tr[v].cnt++;
	if(l==r){
		return v;
	}
	int mid=l+r>>1;
	if(x<=mid)	tr[v].lc=update(tr[u].lc,l,mid,x);
	else tr[v].rc=update(tr[u].rc,mid+1,r,x);
	return v;
}
int f[N],s[N],d[N],hson[N],top[N];
void dfs1(int u,int fa){
	rt[u]=update(rt[fa],1,len,a[u]);
	f[u]=fa;s[u]=1;d[u]=d[fa]+1;
	for(auto v:G[u]){if(v==fa)continue;
		dfs1(v,u);
		s[u]+=s[v];
		if(!hson[u]||s[v]>s[hson[u]])hson[u]=v;
	}
}
void dfs2(int u,int t){
	top[u]=t;if(hson[u]){
		dfs2(hson[u],t);
	}
	for(auto v:G[u]){if(v==hson[u]||v==f[u])continue;
	dfs2(v,v);
	}
}
int LCA(int x,int y){
	while(top[x]!=top[y]){
		if(d[top[x]]<d[top[y]])swap(x,y);
		x=f[top[x]];
	}
	return d[x]<d[y]?x:y;
}
int siz=0;
int ans[N];
void query(int u,int v,int lca,int flca,int l,int r,int sz,int k){
	int cn=tr[u].cnt +tr[v].cnt -tr[lca].cnt -tr[flca].cnt ;
	if(cn*k<=sz){
		return;
	}
	if(l==r){
		ans[++siz]=l;return;
	}
	int mid=l+r>>1;
	query(lc(u),lc(v),lc(lca),lc(flca),l,mid,sz,k);
	query(rc(u),rc(v),rc(lca),rc(flca),mid+1,r,sz,k);
}
signed main(){
//	freopen("T.in","r",stdin);
//	freopen("T.out","w",stdout);
	int T=read();
	while(T--){
		int n=read(),q=read();
		for(int i=1;i<=n;i++)G[i].clear();
		for(int i=1;i<=n;i++){
			a[i]=read();b[i]=a[i];
		}
		sort(b+1,b+1+n);
		len=unique(b+1,b+1+n)-b-1;
		for(int i=1;i<=n;i++){
			a[i]=lower_bound(b+1,b+1+len,a[i])-b;hson[i]=0;
		}
		for(int i=1;i<n;i++){
			int u=read(),v=read();
			G[u].push_back(v);
			G[v].push_back(u);
		}
		dfs1(1,0);
		dfs2(1,1); 
		tot=0;
		while(q--){
			int x=read(),y=read(),k=read();
			int lca=LCA(x,y);
			int flca=f[lca];
			int sz=d[x]+d[y]-2*d[lca]+1;
			siz=0;
			query(rt[x],rt[y],rt[lca],rt[flca],1,len,sz,k);
			if(!siz){
				puts("-1");
			}
			else {
				for(int i=1;i<=siz;i++)printf("%d ",b[ans[i]]);
				puts("");
			}
		}
	}
	return 0;
}

```

:::
