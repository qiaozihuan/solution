# 分析
仅度数为 $2$ 的点可能（自环不删）被删除。考虑导出过程。发现，对于刚好有两条边 $x,y$ 连向不同点 $a,b$ 的点 $i$，我们删去 $i,x,y$ 再在 $a,b$ 间连边的操作并不会改变 $a,b$ 点的度数，这也就意味着处理的先后顺序对于被删除点数并无影响。

自环是特殊情况，此时虽然此点度数为 $2$，但依旧会保留。考虑何时构成自环。注意到自环的点度数一定为 $2$，否则不可能自环，所以只有一个环可能导出自环。

于是，我们可以离线所有询问，按照边权从大到小加边，同时维护度数为 $2$ 的点和环的数量。对于一度数为 $2$ 的点，它们被删除会删去一条边和一个点，对于一环，最后会保留一个度数为 $2$ 的点，也就是实际删除次数会因其少一次。

具体地，可以通过并查集维护并查集内点数和度数为 $2$ 的点，如果这两者相等，等同于构成环。维护有边的点的数目和度数为 $2$ 的点数通过简单加减度数判断即可解决。
# code
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=3e5+5;
int read(){
	int x=0,f=1;char ch=getchar();
	while('0'>ch||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while('0'<=ch&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int n,m,q,id[N],k[N],cntn,cntm,cnt2;
int fa[N],siz[N],ds2[N];
int nn[N],mm[N],d[N];
vector<pii>e[N];
int findfa(int x){return fa[x]==x?x:fa[x]=findfa(fa[x]);}
void merge(int x,int y){
	x=findfa(x);
	y=findfa(y);
	if(x^y){
		if(siz[x]==ds2[x])cntn--,cntm--;
		if(siz[y]==ds2[y])cntn--,cntm--;
		ds2[y]+=ds2[x];
		siz[fa[x]=y]+=siz[x];
		if(siz[y]==ds2[y])cntn++,cntm++;
	} 
	return;
}
void add_deg(int u){
	if(d[u]==0)cntn++;
	if(d[u]==1){
		cnt2++;
		if(++ds2[findfa(u)]==siz[findfa(u)])
			cntn++,cntm++;
	}
	if(d[u]==2){
		cnt2--;
		if(ds2[findfa(u)]--==siz[findfa(u)])
			cntn--,cntm--;
	}
	d[u]++;
	return;
}
inline void add(int w,int v,int u){e[w].emplace_back(u,v);return; }
inline void add(int w){
	for(pii E:e[w]){
		cntm++;
		add_deg(E.fi);
		add_deg(E.se);
		merge(E.fi,E.se);
	}
	return;
}
bool cmp(int x,int y){return k[x]>k[y];}
int main(){
	n=read();m=read();
	for(int i=1;i<=n;i++)siz[fa[i]=i]=1;
	for(int i=1;i<=m;i++)add(read(),read(),read());
	q=read();
	for(int i=1;i<=q;i++)k[id[i]=i]=read();
	sort(id+1,id+q+1,cmp);
	for(int i=1,lst=300000;i<=q;i++){
		while(lst>=k[id[i]])add(lst--);
		nn[id[i]]=cntn-cnt2;
		mm[id[i]]=cntm-cnt2;
	}
	for(int i=1;i<=q;i++)printf("%d %d\n",nn[i],mm[i]);
	return 0;
}
```
