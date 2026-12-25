设 `E` 为白点，`I` 为黑点。

对一条路径进行观察。不难发现两个黑点间的距离会这样变化：

- 若两个相邻黑点的距离为 $1$，则距离一直为 $1$。
- 否则，设距离为 $k$，则在第 $i$ 天时距离为 $\max(2,\lceil k/2^i\rceil)$。

于是有重要结论：经过 $\log n$ 天后，两点间的距离不再变化。于是可以直接暴力维护 $t_i$，表示一条路径在第 $i$ 天时的长度，用树上倍增暴力合并即可。时间复杂度 $\mathcal{O}(n\log^2 n)$。

推销一下斜二倍增，在处理树上路径问题的时候，比普通倍增好写一百万倍（

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<algorithm>
#include<array>
using namespace std;
typedef long long ll;
const int MAXN=1e5+10;
struct node{
	int ls,rs,c;array<int,17>t;
	node(int ls=0,int rs=0,int c=0):ls(ls),rs(rs),c(c){t.fill(0);}
	node operator+(const node &rhs)const{
		node res;res.c=c|rhs.c;
		if(c)res.ls=ls;else res.ls=ls+rhs.ls;
		if(rhs.c)res.rs=rhs.rs;else res.rs=rhs.rs+rs;
		for(int i=0;i<17;i++)res.t[i]=t[i]+rhs.t[i];
		if(c&&rhs.c){
			int x=rs+rhs.ls;
			if(x>1)for(int i=0;i<17;i++)res.t[i]+=max((x-1>>i+1)+1,2);
			else if(x==1)for(int i=0;i<17;i++)res.t[i]++;
		}
		return res;
	}
}w[MAXN],t[MAXN];
int n,m;char s[MAXN];
vector<int>g[MAXN];int d[MAXN],fa[MAXN],l[MAXN];
inline void init(int u,int f=0){
	d[u]=d[f]+1,fa[u]=f;
	if(s[u]=='E')w[u]=node(1,1,0);
	else w[u]=node(0,1,1);
	int x=f,y=l[x],z=l[y];
	l[u]=d[x]-d[y]==d[y]-d[z]?z:x;
	if(l[u]==x)t[u]=w[u];
	else t[u]=w[u]+t[x]+t[y];
//	printf("%d->%d:%d %d %d\n",u,l[u],t[u].ls,t[u].rs,t[u].c);
//	for(int i=0;i<17;i++)printf("%d ",t[u].t[i]);puts(""); 
	for(int v:g[u])if(v!=f)init(v,u);
}
inline node query(int u,int v){
	node x,y;
	if(d[u]<d[v])swap(u,v);
	for(;d[u]>d[v];){
		if(d[l[u]]<d[v])x=x+w[u],u=fa[u];
		else x=x+t[u],u=l[u];
	}
	for(;u!=v;){
		if(l[u]==l[v])x=x+w[u],y=y+w[v],u=fa[u],v=fa[v];
		else x=x+t[u],y=y+t[v],u=l[u],v=l[v];
	}
	swap(y.ls,y.rs);
	if(s[u]=='I')x=x+node(0,0,1);
	return x+y;
}
int main(){
	scanf("%d%d%s",&n,&m,s+1);
	for(int i=1,u,v;i<n;i++){
		scanf("%d%d",&u,&v);
		g[u].emplace_back(v),g[v].emplace_back(u);
	}
	init(1);
	for(int u,v,T;m--;){
		scanf("%d%d%d",&u,&v,&T);
		if(u==v){puts("1");continue;}
		node _=query(u,v);int ans=1e9;
		if(!_.c){
			for(int i=1;i<=T&&i<=17;i++)ans=min(ans,(_.ls-1>>i)+1+i);
		}else{
//			printf("ls,rs:%d %d\n",_.ls,_.rs);
			for(int i=1;i<=T&&i<=17;i++){
//				printf("%d ",_.t[i-1]);
				int x=_.ls;if(x)x=(x-1>>i)+1;
				int y=_.rs;if(y)y=(y-1>>i)+1;
				ans=min(ans,x+y+_.t[i-1]+i);
			}
//			puts("");
		}
		printf("%d\n",ans);
	}
	return 0;
}
/*
7 3
IEEIEIE
1 2
4 6
5 7
1 3
3 7
3 4
4 5 1
4 5 3
2 5 10
*/
```
