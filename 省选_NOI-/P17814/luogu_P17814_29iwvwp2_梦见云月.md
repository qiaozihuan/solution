启发式合并。

理论上不难看出，当然真看不出我也没办法。

合并过程中暴力有点区，考虑权值线段树，区间表示深度。

这样我们只需要在一个深度区间范围内，查找对应的权值就可以了。

先把轻儿子算完之后，及时撤销。然后去处理重儿子，此时权值线段树中已经包含了重儿子了，只需要不断枚举轻儿子合并并且计算答案即可。

难点在于维护数据结构，感觉没有必要说？

都是板子。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1e9+7;
int n,k;
int val[1000005];
struct node{
	int nex,to;
}e[1000005];
int tot=1;
int he[1000005];
inline void add(int x,int y){
	e[++tot].nex=he[x];
	e[tot].to=y;
	he[x]=tot;
	return;
}
int ans;
int siz[1000005];
int son[1000005];
int dep[1000005];

inline void dfs(int x){
	siz[x]=1;
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		dep[v]=dep[x]+1;
		dfs(v);
		siz[x]+=siz[v];
		if (siz[v]>siz[son[x]]){
			son[x]=v;
		}
	}
	return;
}

int rt[1000005];
int id;
struct Node{
	int ls;
	int rs;
	int sum;
}tree[4000005];


inline void update(int &p,int l,int r,int pos,int w){
    if (!p){
    	p=++id;
	}
    tree[p].sum+=w;
    if (l==r){
    	return;
	}
    int mid=(l+r)/2;
    if (pos<=mid){
    	update(tree[p].ls,l,mid,pos,w);
	}
    else{
    	update(tree[p].rs,mid+1,r,pos,w);
	}
	return;
}

inline int query(int p,int l,int r,int L,int R){
    if (!p || L>r || R<l){
    	return 0;
	}
    if (L<=l && r<=R){
    	return tree[p].sum;
	}
	int mid=(l+r)/2;
	int res=0;
    if (L<=mid){
    	res+=query(tree[p].ls,l,mid,L,R);
	}
    if (R>mid){
    	res+=query(tree[p].rs,mid+1,r,L,R);
	} 
    return res;
}

inline void Add(int x,int w){
    update(rt[val[x]],1,n,dep[x],w);
    for (int i=he[x];i;i=e[i].nex){
    	int v=e[i].to;
    	Add(v,w);
	}
	return;
}
inline void calc(int x,int fa){
    int w=2*val[fa]-val[x];
    int maxd=min(k+2*dep[fa]-dep[x],n);
    if (maxd>=1 && 0<=w && w<=n) {
        ans+=2*query(rt[w],1,n,1,maxd);
    }
    for (int i=he[x];i;i=e[i].nex){
    	int v=e[i].to;
    	calc(v,fa);
	}
	return;
}
inline void solve(int x, int op) {
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		if (v==son[x]){
			continue;
		}
		solve(v,0);
	}
	if (son[x]){
		solve(son[x],1);
	}
	for (int i=he[x];i;i=e[i].nex){
		int v=e[i].to;
		if (v==son[x]){
			continue;
		}
		calc(v,x);
		Add(v,1); 
	}
    update(rt[val[x]],1,n,dep[x],1);
    if (!op){
        Add(x,-1);
    }
    return;
}

signed main(){
    cin>>n>>k;
    for (int i=1;i<=n;i++){
    	cin>>val[i];
	}
    for (int i=2;i<=n;i++){
    	int x;
		cin>>x;
    	add(x,i);
	}
	dep[1]=1;
	dfs(1);
	solve(1,1);
	cout<<ans;
    return 0;
}
```
