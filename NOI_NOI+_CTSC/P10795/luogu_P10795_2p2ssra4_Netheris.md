提供一种线段树合并做法。

注意到 $t$ 是互不相同的，考虑按 $t$ 降序排列，每次枚举与它右边的节点，如果其的 $t$ 大于当前的 $t$，那么就算贡献。具体的，对于每个点开一颗值域线段树，维护题意中要求满足的条件，即 $v_j\le v_x\le v_i$。算出贡献后，线段树合并即可。

空间复杂度为 $O(n\log v)$，时间复杂度为 $O(n\log v+n\log n)$，其中 $V$ 表示 $v$ 的最大值。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1e5+5;
int n,a[Maxn],b[Maxn];
int head[Maxn],to[Maxn<<1],nxt[Maxn<<1],cnt1;
inline void add(int u,int v){
	to[++cnt1]=v;nxt[cnt1]=head[u];
	head[u]=cnt1;
}
int id[Maxn];
inline bool cmp(int i,int j){return a[i]>a[j];}
int root[Maxn],cnt;
struct Tree{
	int ls,rs,data;
}t[Maxn*100];
int V;
void change(int&x,int l,int r,int d){
	if(!x)x=++cnt;t[x].data++;
	if(l==r)return;
	int mid=l+r>>1;
	if(mid>=d)change(t[x].ls,l,mid,d);
	else change(t[x].rs,mid+1,r,d);
}
int merge(int x,int y,int l,int r){
	if(!x||!y)return x^y;
	if(l==r){t[x].data+=t[y].data;return x;}
	int mid=l+r>>1;
	t[x].ls=merge(t[x].ls,t[y].ls,l,mid);
	t[x].rs=merge(t[x].rs,t[y].rs,mid+1,r);
	t[x].data=t[t[x].ls].data+t[t[x].rs].data;
	return x;
}
int query(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return t[x].data;
	int mid=l+r>>1,res=0;
	if(mid>=L)res=query(t[x].ls,l,mid,L,R);
	if(mid<R)res+=query(t[x].rs,mid+1,r,L,R);
	return res;
}
int f[Maxn];
int find(int x){return f[x]==x?x:f[x]=find(f[x]);}
signed main(){
	n=read();
	for(int i=1;i<=n;i++)a[i]=read(),f[i]=id[i]=i;
	for(int i=1;i<=n;i++)b[i]=read(),V=max(V,b[i]);
	for(int i=1;i<n;i++){
		int u=read(),v=read();
		add(u,v);add(v,u);
	}
	sort(id+1,id+1+n,cmp);
	int ans=0;
	for(int j=1;j<=n;j++){
		int tmp=ans;
		int u=id[j];
		change(root[u],1,V,b[u]);
		for(int i=head[u];i;i=nxt[i]){
			int y=find(to[i]);
			if(a[y]>a[u]){
				int tmp=0;
				ans+=u*query(root[y],1,V,1,b[u])*query(root[u],1,V,b[u],V);
				ans+=u*query(root[u],1,V,1,b[u])*query(root[y],1,V,b[u],V);
				f[y]=u;
				root[u]=merge(root[u],root[y],1,V);
			}
		}
		ans+=u;
	}printf("%lld\n",ans);
	return 0;
}
```
