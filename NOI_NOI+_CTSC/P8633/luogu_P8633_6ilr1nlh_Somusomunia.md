## 题目大意
对于一张有 $n$ 个节点的图，用 $k$ 种颜色进行染色，求有多少种本质上不同的图。

其中，定义本质相同的图为在重新对节点进行标号后，与原图的染色方式相同。
## 思路
观察这道题的数据范围，$n$ 和 $m$ 较小，考虑直接带入 polya 计算。

$ANS=\frac{1}{n}\sum_{g\in G} {k^{c(g)}}$

首先用 next_permutation 函数遍历所有的置换，再判断置换是否合法，并统计合法置换的数量（即群 $G$ 的大小）。

再遍历统计 $c(g)$，统计置换中的环。

答案就出来了。

复杂度为 $O(m\times n!+|G|\times n)$（虽然也没有快多少，有可能是我不会卡常）。
## code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define f(i) ed[i].first
#define s(i) ed[i].second
const int mod=10007;
int cur=0;
int e[20][20],p[50];
pair<int,int> ed[50];
int n,m,k,u,v,g;
int vis[20];
long long ans=0;
inline int read () {
	int f = 1,num=0;
	char ch = getchar ();
	while (!isdigit (ch)) {if (ch == '-') f *= -1; ch = getchar ();}
	while (isdigit (ch)) num = num * 10 + ch - '0', ch = getchar ();
	return num * f;
}
long long fp(long long bas,long long ind){
	long long ans=1,tmp=bas;
	while(ind){
		if(ind&1) ans=(ans%mod*tmp%mod)%mod;
		tmp=tmp%mod*tmp%mod,ind=ind>>1;
	}
	return ans;
}
inline int ccnt(){
	int cnt=0,nx;
	memset(vis,0,sizeof(vis));
	for(int i=1;i<=n;i++){
		if(vis[i]) continue;
		nx=i;
		do vis[nx]=1,nx=p[nx];
		while(nx!=i);
		cnt++;
	}
	return cnt;
}
bool check(){
	for(int i=1;i<=m;i++) if(!e[p[f(i)]][p[s(i)]]) return true;
	return false;
} 
int main(){
	n=read(),m=read(),k=read();
	for(int i=1;i<=n;i++) p[i]=i;
	for(int i=1;i<=m;i++) u=read(),v=read(),e[u][v]=e[v][u]=1,ed[i]=make_pair(u,v);
	do{
		if(check())continue;
		g++;
		ans=(ans+fp(k,ccnt()))%mod;
	}while(next_permutation(p+1,p+n+1));
	cout<<ans*fp(g,mod-2)%mod;
	return 0;
}
```
