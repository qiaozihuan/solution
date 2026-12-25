## Definition
- 我们称度数大于 $\sqrt n$ 的点为关键点，否则称为非关键点。

- 令 $Sig_{i,j}(j\in \lbrace A,B,C\rbrace)$ 表示对于关键点 $i$ 作为端点的边中，另一个端点在 $A$ 或 $B$ 或 $C$ 集合中的边集合。

- 我们称 $AA,AB,BC$ 这样的表示法为一种边跨集合的关系。

- 令 $Ord_i(i\in \lbrace AA,BB,CC,AB,BC,AC\rbrace)$ 表示对于跨集合关系 $i$，两个端点都是非关键点的边集合。

## Observation

### Modification

令修改的点为 $p$。

#### 1.For significant points

注意到 $Sig_{p}$ 不变，所以我们只用考虑与 $p$ 相连的关键点，令这些点为 $s_1,s_2,\dots ,s_k$ 则 $Sig_{s_i}(i\in [1,k])$ 中，$p$ 从一个集合变到了另一个。

#### 2.For ordinary points
直接枚举出边暴力修改

### Query
先在 $Ord_i$ 里找最小值，然后再到所有关键点的 $Sig$ 里找最小值。

所以我们发现我们需要一个支持插入，删除和求最小值的数据结构，可以用 `set` 实现。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=500004,T=500,inf=0x7fffffff;
char op[maxn],belo[maxn],issig[maxn];
int n,m,q,u,v,w,x;
vector< int > sigp;
struct edge{
	int from,to,wei;
	bool operator < (const edge &comp)const{
		if(wei==comp.wei)
			return from*1000000ll+1ll*to<comp.from*1000000ll+1ll*comp.to;
		return wei<comp.wei;
	}
};
vector< edge > g[maxn],ajsig[maxn];
multiset< edge > ord[10],sig[maxn][3];

int get_code(int a,int b){
	if(a>b)
		swap(a,b);
	return a*3+b;
}

void move1(int ver,int st){
	for(edge i:ajsig[ver]){
		sig[i.to][belo[ver]].erase(i);
		sig[i.to][st].insert(i);
	}
}

void move2(int ver,int st){
	for(edge i:g[ver]){
		int tar=i.to;
		edge j=(edge){tar,ver,i.wei};
		if(!issig[tar]){
			ord[get_code(belo[ver],belo[tar])].erase(i);
			ord[get_code(st,belo[tar])].insert(i);
			
			ord[get_code(belo[ver],belo[tar])].erase(j);
			ord[get_code(st,belo[tar])].insert(j);
		}
		else{
			sig[tar][belo[ver]].erase(j);
			sig[tar][st].insert(j);
		}
	}
}

int query(int sta,int stb){
	int ret=inf,_=get_code(sta,stb);
	if(ord[_].size())
		ret=min(ret,ord[_].begin()->wei);
	for(int i:sigp){
		if(belo[i]==sta&&sig[i][stb].size())
			ret=min(ret,sig[i][stb].begin()->wei);
		if(belo[i]==stb&&sig[i][sta].size())
			ret=min(ret,sig[i][sta].begin()->wei);
	}
	return ret;
}

int main(){
	scanf("%d %d",&n,&m);
	while(m--){
		scanf("%d %d %d",&u,&v,&w);
		g[u].push_back((edge){u,v,w});
		g[v].push_back((edge){v,u,w});
	}
	for(int i=1;i<=n;i++)
		if(g[i].size()>=T){
			issig[i]=1;
			sigp.push_back(i);
			for(edge j:g[i])
				sig[i][0].insert(j);
		}
	for(int i=1;i<=n;i++)
		if(issig[i])
			for(edge j:g[i])
				if(issig[j.to])
					ajsig[i].push_back(j);
	for(int i=1;i<=n;i++)
		if(g[i].size()<T)
			for(edge j:g[i])
				if(!issig[j.to])
					ord[0].insert(j);
	scanf("%d",&q);
	while(q--){
		scanf("%s",op);
		if(op[0]=='M'){
			scanf("%d",&x);
			if(issig[x])
				move1(x,op[4]-'A');
			else
				move2(x,op[4]-'A');
			belo[x]=op[4]-'A';
		}
		else{
			int res=query(op[3]-'A',op[4]-'A');
			if(res==inf)
				puts("No Found!");
			else
				printf("%d\n",res);
		}
	}
	return 0;
}
```
