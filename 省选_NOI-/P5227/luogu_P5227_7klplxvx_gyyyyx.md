前置知识：线段树分治，并查集

对于一个无向图的连通性，我们考虑用并查集维护。

但如果是并查集无法处理删边。

想到并查集虽然无法任意删除其中一步，但是可以兼容撤回操作，即只删除最后一次合并操作。

容易想到用线段树分治记录边，然后用可撤销并查集维护图的连通性。

最后判断是否联通可以用一个变量 `cnt` 记录当前有效的边数，每次合并成功就 `++cnt`，到最后如果 `cnt==n-1` 相当于有效的边组成了一棵树，图必联通，否则图不联通。

代码：

```cpp
#include<bits/stdc++.h>
#define N 100005
#define M 200005
using namespace std;
int n,m,q;
struct Edge{int u,v;};
struct Edge E[M<<1];
int lst[M];
vector <int> Node[N<<2];
int fa[N],dep[N],cnt;
stack <int> st1,st2;
bool ans[N];
void Update(int k,int l,int r,int s,int t,int e){
	if(s<=l&&r<=t){
		Node[k].push_back(e);
		return;
	}
	int ls(k<<1),rs(k<<1|1),mid(l+r>>1);
	if(s<=mid) Update(ls,l,mid,s,t,e);
	if(mid<t) Update(rs,mid+1,r,s,t,e);
}
int Find(int x){
	if(fa[x]==x) return x;
	return Find(fa[x]);
}
inline void Merge(int x,int y){
	x=Find(x);y=Find(y);
	if(x^y){
		if(dep[x]>dep[y]) swap(x,y);
		st1.push(x);st2.push(dep[y]);
		fa[x]=y;dep[y]=max(dep[x]+1,dep[y]);
		++cnt;
	}
}
inline void Delete(){
	int x(st1.top());st1.pop();
	int d(st2.top());st2.pop();
	dep[fa[x]]=d;fa[x]=x;--cnt;
}
void Solve(int k,int l,int r){
	int tim(cnt);
	for(int i(0);i<Node[k].size();++i){
		int e(Node[k][i]);
		Merge(E[e].u,E[e].v);
	} tim=cnt-tim;
	if(l==r) ans[l]=bool(cnt>=n-1);
	else{
		int ls(k<<1),rs(k<<1|1),mid(l+r>>1);
		Solve(ls,l,mid);Solve(rs,mid+1,r);
	}
	for(int i(1);i<=tim;++i) Delete();
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i(1);i<=m;++i) scanf("%d%d",&E[i].u,&E[i].v);
	scanf("%d",&q);
	for(int i(1);i<=q;++i){
		int c;scanf("%d",&c);
		for(int j(1);j<=c;++j){
			int x;scanf("%d",&x);
			if(i>1) Update(1,1,q,lst[x]+1,i-1,x);
			lst[x]=i;
		}
	}
	for(int i(1);i<=m;++i) if(lst[i]<q) Update(1,1,q,lst[i]+1,q,i);
	for(int i(1);i<=n;++i) fa[i]=i,dep[i]=1;Solve(1,1,q);
	for(int i(1);i<=q;++i) puts(ans[i]?"Connected":"Disconnected");
	return 0;
}
```
