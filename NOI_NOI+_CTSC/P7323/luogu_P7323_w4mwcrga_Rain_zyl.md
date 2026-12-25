## 题目大意

给定一个有向图，其中边带权，权值为一个颜色的左/右括号。其中，括号会成对出现，即存在 $u\rightarrow v$ 的、边权为颜色为 $w$ 的左括号，则一定存在 $v\rightarrow u$ 的、边权为颜色为 $w$ 的右括号，反之亦然。

求有多少点对 $(x,y)$，其中 $x<y$，满足存在 $x$ 到 $y$ 的一条路径上的边权构成合法的括号序列。

## 题目大意

从这道题的特殊条件“成对出现”着手。若存在 $x\rightarrow y$ 的合法路径，则沿着反向边的 $y\rightarrow x$ 的路径也一定合法。即合法点对满足**可逆性**。

与可逆性能够很好搭配的是传递性，这两个性质同时存在意味着合法点对的关系可以用无向图的连通性描述，即可用集合描绘。

考虑合法括号序列的性质：若 $A$ 合法，$B$ 合法，则 $(A)$ 合法，$AB$ 合法。

$A,B$ 合法能推出 $AB$ 合法，意味着 $(x,y),(y,z)$ 合法能够推出 $(x,z)$ 合法，即带来传递性，结合可逆性，合法点对可以合并。

而 $A$ 合法推出 $(A)$ 合法，意味着一个集合若存在相同颜色的左括号的入边，则可以将其对应的出集合合并，否则无法继续合并。使用 map 维护入边，并采用启发式合并，即可做到 $O(m\log^2m)$，可以通过此题。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(x,y,z) for(int x=(y);x<=(z);x++)
#define repn(x) rep(x,1,n)
#define repm(x) rep(x,1,m)
inline int read(){int s=0,w=1;char c=getchar();while(c<48||c>57) {if(c=='-') w=-1;c=getchar();}while(c>=48&&c<=57)s=(s<<1)+(s<<3)+c-48,c=getchar();return s*w;}
using namespace std;
const int N=3e5+5;
int n,m,k,f[N],siz[N],Siz[N];
inline int find(int x){
	return f[x]==x?x:f[x]=find(f[x]);
}
map<int,int>P[N];
void merge(int x,int y){
	int l=find(x),r=find(y);
	if(l==r)return;
	if(Siz[l]>Siz[r])swap(l,r);
	siz[r]+=siz[l],f[l]=r;
	for(auto y:P[l]){
		x=y.first;
		if(!P[r][x])Siz[r]++,P[r][x]=y.second;
	}
	for(auto y:P[l])merge(P[r][y.first],y.second);
}
void insert(){
	int x=read(),y=read(),w=read(),l=find(x),r=find(y);
	if(!P[r][w])P[r][w]=l,Siz[r]++;
	else merge(P[r][w],l);
}
void Main(){
	n=read(),m=read(),k=read();
	repn(i)f[i]=i,siz[i]=1;
	repm(i)insert();
	ll ans=0;
	repn(i)if(f[i]==i)ans+=1LL*siz[i]*(siz[i]-1)/2;
	cout <<ans;
}
signed main(){ 
	int T=1;
	while(T--)Main();
	return 0;
}
```
