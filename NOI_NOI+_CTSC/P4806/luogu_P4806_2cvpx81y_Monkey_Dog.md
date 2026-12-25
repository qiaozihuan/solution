由于不管怎么修改，最优情况下图中都会有 $(n-1)$ 条边，因为每次修改都会关闭一条原本开启的边并开启一条没开启的边。

所以可以想到直接跑一遍最小生成树，但是给出了 $D$ 来降低一条道路的费用。所以考虑费用最低，就是把 $D$ 优化给最小生成树中**最大费用的边**。这样，若最小生成树中的最大费用大于 $D$ 则优化掉了$D$ 的价值，费用小于等于 $D$ 就是优化掉了最小生成树中的最大费用。

然后再考虑天数最小。那么最先考虑的是，跑最小生成树时费用一样的道路优先考虑编号小于等于 $(n-1)$ 的，也就是最开始就开启的道路。其次，若最小生成树中的最大费用大于 $D$ 那么怎样都不能优化天数。若小于，就可以找没有在最小生成树中**费用小于 $D$ 的边**来替换在最小生成树中**费用等于最大费用**的边，因为替换后他们的费用都是 $0$ 并且总的贡献优化都是最小生成树中的最大费用。

这里的替换操作可以用并查集实现，剔除原最小生成树中所有费用等于最大费用的边，再来找新的符合条件的边来连，若这条边的两个端点不在同一并查集内，则说明这两个点之间至少有一条边可被替换。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int N=2e5+5;
int n,m,D,fa[N],vs[N];
struct node{int x,y,w,id;};
vector<node> v;
bool cmp(node x,node y){return (x.w==y.w?x.id<y.id:x.w<y.w);}
int ff(int x){
	if(x==fa[x])return x;
	else return fa[x]=ff(fa[x]);
}
signed main(){
	cin>>n>>m>>D;
	for(int i=1,x,y,c;i<=m;i++){
		cin>>x>>y>>c;
		v.push_back({x,y,c,i});
	}
	for(int i=1;i<=n;i++)fa[i]=i;
	sort(v.begin(),v.end(),cmp);
	int ct=0,lst;
	for(int i=0,k=1;k<=n-1&&i<m;i++){
		int x=v[i].x,y=v[i].y;
		if(ff(x)==ff(y))continue;
		k++;
		fa[ff(x)]=ff(y);vs[i]=1;
		if(v[i].id>=n)ct++;lst=i;
	}
	if(v[lst].id>=n){
		for(int i=1;i<=n;i++)fa[i]=i;
		for(int i=0;i<lst;i++)
			if(vs[i]&&v[i].w<v[lst].w)fa[ff(v[i].x)]=ff(v[i].y);
		for(int i=lst+1;i<m;i++)
			if(v[i].w<=D){
				if(v[i].id<n&&ff(v[i].x)!=ff(v[i].y)){
					ct--;break;
				}
			}else break;
	}
	cout<<ct;
}
```
