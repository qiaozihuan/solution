既然问题不与我们在店里买了什么东西有关，那么我们就可以直接选择全部买下，这样就可以不重不漏进行统计。

由于限定了路径的总长度，并且总长度很大，我们很容易想到使用矩阵乘法来解决。

但是现在我们有几个问题需要解决：

+ 可以选择不走完 $T$ 次，那么在中途停下的数量如何统计

+ 怎样处理买商品时长度为 $2$ 的路径

+ 如何保证四件商品都有买到

首先对于第一个问题，我们可以再建立一个节点，这个节点可以从一号点转移，可以自己转移到自己。

这样可以直接选择停下来或者继续走，并且停下来就不会再继续走了。

最后统计第一个点和另外创建的点即可。

对于长度为 $2$ 的路径，我们明显可以在每条边上创建一个节点，选择买东西时，我们先走这个节点，再到达真实前往的点。

但是边的数量较多，考虑优化，由于这些创建的节点出度均为一，那么可以直接给把每个出度相同的点视为相同的节点，这样点数控制在了 $2n+1$ 个，其中还有一个前面另外创建的点。

那么如何保证四件商品都被买到？

第一个想法是给每个点加一维买了哪些商品，但是那样点数就太多了，时间复杂度直接爆炸。

但是我们发现我们可以选择少连一些边，从而满足一定买不到某些商品的条件，于是便可以考虑容斥了。

由于商品数量只有四个，我们可以直接枚举某些商品买还是不买，然后把没有完全买到的情况减掉即可。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=5557;
int n,m,T,u[505],v[505],w[505],f[20];
string s;
vector<pair<int,int>> e[20];
int id(char c){
	if(c=='B')return 0;
	if(c=='J')return 1;
	if(c=='M')return 2;
	return 3;
}
int calc(string s){
	int st=0;
	for(int i=0;i<s.size();i++)st|=1<<id(s[i]);
	return st;
}
struct MT{
	int c[60][60],n,m;
	MT(){
		memset(c,0,sizeof(c));
	}
	MT friend operator*(MT a,MT b){
		MT c;
		c.n=a.n,c.m=b.m;
		for(int i=1;i<=a.n;i++){
			for(int j=1;j<=b.m;j++){
				for(int k=1;k<=a.m;k++)c.c[i][j]+=a.c[i][k]*b.c[k][j]%mod;
				c.c[i][j]%=mod;
			}
		}
		return c;
	}
}base,base2,be;
MT ksm(MT x,int b){
	MT s=be;
	while(b){
		if(b&1)s=s*x;
		x=x*x;
		b>>=1;
	}
	return s;
}
void solve(int st){
	base2=base;
	for(int i=0;i<16;i++){
		if((i&st)==i){
			for(auto tmp:e[i]){
				base2.c[tmp.first][tmp.second+n]++;
			}
		}
	}
	MT res=ksm(base2,T);
	f[st]=res.c[1][1]+res.c[1][2*n+1];
	for(int i=0;i<16;i++){
		if(i==st)continue;
		if((i&st)==i)f[st]=(f[st]-f[i]+mod)%mod;
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)base.c[i+n][i]=1;
	base.c[1][2*n+1]=1;
	base.c[2*n+1][2*n+1]=1;
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v>>s;
		e[calc(s)].push_back({u,v});
		base.c[u][v]++;
	}
	cin>>T;
	be.c[1][1]=1,be.n=1,be.m=2*n+1;
	base.n=base.m=2*n+1;
	for(int i=0;i<16;i++)solve(i);
	cout<<f[15]%mod;
	return 0;
}
``````
