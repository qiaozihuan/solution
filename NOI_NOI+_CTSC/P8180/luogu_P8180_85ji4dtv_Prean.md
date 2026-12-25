如果 $l,r$ 数组是没有被乱序，我们很容易能 $O(n)$ 建笛卡尔树求出答案。且因为 $a$ 数组是排列所以笛卡尔树形态唯一。

但是这里 $l,r$ 打乱了，题目保证至少存在一种方案。

我们发现出题人非常好心给了样例解释，于是看一下样例解释，发现重排后的 $(l_i,r_i)$ 的区间，根节点只会被一个区间包含。

于是我们就可以求出当前根节点后，将 $l,r$ 分到两边去，然后递归建笛卡尔树，这样建出来的树一定是唯一的。

建树办法有很多，可以线段树区间减区间查询最值 $O(n\log n)$。

思考如何线性建树。如果我们把每个正确排序的 $(l_i,r_i)$ 区间集体加一，那么我们得到的就是对应深度的数组。我们可以用这个深度数组得到笛卡尔树的 BFS 序。

我们反向遍历 BFS 序，使用并查集维护深度大于 $k$ 的节点构成的森林，遍历到节点 $u$ 时只需要看 $u+1$ 和 $u-1$ 的联通块最浅节点深度是否比自己恰好大 $1$ 即可。

复杂度 $O(n\alpha(n))$。
```cpp
#include<cstdio>
#include<cctype>
const int M=1e6+5,mod=998244353;
int n,d[M],sz[M],fa[M],inv[M];int CB[M],id[M];
inline int read(){
	int n(0);char s;while(!isdigit(s=getchar()));while(n=n*10+(s^48),isdigit(s=getchar()));return n;
}
inline int Find(int u){
	return fa[u]==u?u:fa[u]=Find(fa[u]);
}
inline void Merge(int x,int y){
	if(sz[x=Find(x)]<sz[y=Find(y)])x^=y^=x^=y;fa[y]=x;sz[x]+=sz[y];
}
signed main(){
	int ans(1);n=read();inv[1]=1;
	for(int i=2;i<=n;++i)inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
	for(int i=1;i<=n;++i)++d[read()+1];for(int i=1;i<=n;++i)--d[read()];
	for(int i=1;i<=n;++i)sz[i]=1,fa[i]=i,ans=1ll*ans*i%mod;
	for(int i=1;i<=n;++i)++CB[d[i]+=d[i-1]];
	for(int i=1;i<=n;++i)CB[i]+=CB[i-1];
	for(int i=n;i>=1;--i)id[CB[d[i]]--]=i;
	for(int i=n;i>=1;--i){
		const int u=id[i];
		if(d[u-1]>d[u])Merge(u-1,u);if(d[u]<d[u+1])Merge(u,u+1);ans=1ll*ans*inv[sz[Find(u)]]%mod;
	}
	printf("%d",ans);
}
```
