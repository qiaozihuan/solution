有意思的题。

贪心的考虑，可以发现，如果不能相等，那么答案的形式一定是，$\exist 1\le j\le m$，$i\lt j$ 的 $p_i$ 都恰好取到，同时存在 $p_{j-1}\ge a_u\gt p_j$ 没被使用，即 $ans=\sum_{i=1}^{j-1} 2^{p_i}+2^{a_u}$。

求出 $a_u$ 了我们就可以得出答案，那么问题在于求出 $a_u$ 的最小值。

我们定义，**如果 $j$ 满足，$\sum_{i=j}^m 2^{p_i}\gt \sum_{a_x\le p_j} 2^{a_x}$，那么 $j$ 是关键的。**

先给出结论，我们找到最小的关键位置 $j$，那么 $a_u=\min_{a_x\gt p_j} a_x$。

首先容易说明这是 $a_u$ 的下界，因为这意味着 $[j,m]$ 的后缀必须用 $\gt p_j$ 的 $a_x$ 覆盖。

现在我们证明去除 $a_u$ 后，$\forall 1\le i\lt j$，$p_i$ 能被恰好表示。

我们先证明如果**不存在关键位置，那么答案一定能取等。**

考虑归纳，可以发现对于 $p_m$，我们一定能取等，那么我们凑出 $p_m$ 后，删除 $p_m$ 和用于凑 $p_m$ 的 $a$ 后，变成了一个 $m-1$ 的子问题，同时仍然不存在关键位置。

那么考虑 $2^{p_j+1}\gt \sum_{i=j}^m 2^{p_i}\gt \sum_{a_x\le p_j} 2^{a_x}$，也就是说，$a_x\le p_j$ 的 $a$ 对于 $\gt p_j$ 的位是没有影响的，那么去除 $a_u$ 和 $p_j\sim p_m$ 后，$[1,j-1]$ 依旧不是关键的，因为 $[j,m]$ 的后缀必定要用一个 $\ge a_u$ 的数来覆盖掉，那么可以类似上面的归纳证明，$[1,j-1]$ 是可以取等的。

那么现在的问题在于比较 $\sum_{i=j}^m 2^{p_i}$ 和 $\sum_{a_x\le p_j} 2^{a_x}$ 的大小。

我们先求出 $\sum 2^{a_i}$ 的 2 进制表示，记为 $S$。

同时，我们对于所有 $v$，求出 $\sum_{a_i\le v}$ $2^{a_i}$ 的 2 进制下最高位，记为 $mx_v$。

那么如果 $mx_{p_j}\gt p_j$，显然 $j$ 不是关键位置。

否则等价于 $S$ 的 $[p_j,0]$ 后缀和 $p$ 的 $[j,m]$ 后缀比较大小，通过一些预处理就可以 $O(m)$ 递推出结果。

时间复杂度 $O(n+V+\sum m)$。

参考代码

```cpp
#include<bits/stdc++.h>
using namespace std;
char buf[1<<23],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<23,stdin),p1==p2)?EOF:*p1++)
template<class rd>
void read(rd &x){
	char c=getchar();
	for(;c<48||c>57;c=getchar());
	for(x=0;c>47&&c<58;c=getchar())x=(x<<1)+(x<<3)+(c^48);
}
const int V=1e6+20,N=V+5,P=998244353;
int n,m,q,a[N],pw[N],c[N],d[N],mx[N],pd[N],pc[N],p[N];
bool f[N];
inline int md(int x){
	return x>=P?x-P:x;
}
void solve(){
	read(m);
	for(int i=1;i<=m;++i)read(p[i]);
	f[m+1]=true;
	int o=m+1,res=0;
	for(int i=m;i;--i){
		if(i<m&&pd[p[i+1]+1]<p[i])f[i+1]=true;
		if(!d[p[i]])f[i]=false;
		else f[i]=f[i+1];
		if(!f[i]&&mx[p[i]]<=p[i])o=i;
	}
	for(int i=1;i<o;++i)res=md(res+pw[p[i]]);
	if(o<=m){
		if(pc[p[o]+1]==-1)res=-1;
		else res=md(res+pw[pc[p[o]+1]]);
	}
	printf("%d\n",res);
}
int main(){
	pw[0]=1;
	for(int i=1;i<N;++i)pw[i]=md(2*pw[i-1]);
	read(n),read(q);
	for(int i=1;i<=n;++i)read(a[i]),++c[a[i]];
	for(int i=0,mp=-1,j;i<=V;++i){
		if(c[i]){
			d[i]+=c[i],j=i;
			while(d[j]>1){
				d[j+1]+=d[j]>>1;
				d[j]&=1,++j;	
			}
			mp=max(mp,j);
		}
		mx[i]=mp;
	}
	pd[V]=pc[V]=-1;
	for(int i=V-1;~i;--i){
		if(d[i])pd[i]=i;
		else pd[i]=pd[i+1];
		if(c[i])pc[i]=i;
		else pc[i]=pc[i+1];
	}
	while(q--)solve();
	return 0;
}
```
