对于这题，我们发现最难处理的是一个点必须正好贡献到它的祖先上面去（如果我们使用 BFS 序之类的方法显然无法正确维护）。于是我们换一个角度：统计一个点子树内的点对它造成了多少贡献。

借鉴这个思路，我们可以对每个点 $x$ 维护一个序列 $a$，$a_i$ 表示 dfn 序为 $i$ 的点对 $x$ 的贡献，计算答案时把 $x$ 子树对应的区间求和即可。进一步地，我们发现这是一个"合并"的过程：如果一个点 $p$ 在某次操作中贡献了另一个点 $q$，那么 $q$ 维护的序列的每个值都会对应地加上 $p$ 此处的值（因为 $p$ 也有可能是已经被很多点贡献过的）。

回到本题，操作是对一个深度同时操作。借此，我们发现同一个深度的点子树的 dfn 序区间不相交，可以考虑对于每个深度的所有点共用一个序列，意义和上面相同，操作 $x$ 移到 $y$ 时把 $x$ 深度维护的序列对位加到 $y$ 维护的序列上即可。每个深度开线段树维护，修改时线段树合并即可，查询就是区间和，单点修直接在当前深度的线段树上改。动态开点即可保证复杂度。

**AC code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lc(x) tr[x].ls
#define rc(x) tr[x].rs
const int N=2e6+5;
int n,h[N],en,a[N],q,rt[N],id;
int df[N],cn,si[N],de[N];
struct E{int to,nx;}e[N];
struct A{int ls,rs,s;}tr[N*30];
void ae(int fr,int to){
	e[++en]={to,h[fr]},h[fr]=en;
}
void pu(int id){
	tr[id].s=tr[lc(id)].s+tr[rc(id)].s;
}
void md(int &p,int l,int r,int x,int v){
	if(!p)p=(++id);
	if(l==r){tr[p].s+=v;return;}
	int mi=l+r>>1;
	if(x<=mi)md(lc(p),l,mi,x,v);
	else md(rc(p),mi+1,r,x,v);
	pu(p);
}
int qr(int &p,int l,int r,int L,int R){
	if(!p)return 0;
	if(L<=l&&r<=R)return tr[p].s;
	int mi=l+r>>1,re=0;
	if(L<=mi)re+=qr(lc(p),l,mi,L,R);
	if(R>mi)re+=qr(rc(p),mi+1,r,L,R);
	return re;
}
int mg(int x,int y,int l,int r){
	if(!x||!y)return x+y;
	if(l==r){
		tr[x].s+=tr[y].s;
		return x;
	}
	int mi=l+r>>1;
	lc(x)=mg(lc(x),lc(y),l,mi);
	rc(x)=mg(rc(x),rc(y),mi+1,r),pu(x);
	return x;
}
void dfs(int x,int fa){
	de[x]=de[fa]+1;
	df[x]=(++cn),si[x]=1;
	for(int i=h[x];i;i=e[i].nx){
		int v=e[i].to;
		if(v==fa)continue;
		dfs(v,x),si[x]+=si[v];
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin>>n;
	for(int i=2,p;i<=n;i++)cin>>p,ae(p,i);
	for(int i=1;i<=n;i++)cin>>a[i];
	cin>>q,de[0]=-1,dfs(1,0);
	for(int i=1;i<=n;i++)
		md(rt[de[i]],1,n,df[i],a[i]);
	while(q--){
		int op,x,y;cin>>op;
		if(op==1){
			cin>>x>>y;
			rt[y]=mg(rt[y],rt[x],1,n),rt[x]=0;
		}else if(op==2){
			cin>>x>>y;
			md(rt[de[x]],1,n,df[x],y);
		}else{
			cin>>x;
			cout<<qr(rt[de[x]],1,n,
				df[x],df[x]+si[x]-1)<<'\n';
		}
	}
	return 0;
}
```
