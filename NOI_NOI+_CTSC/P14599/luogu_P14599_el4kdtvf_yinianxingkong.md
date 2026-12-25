一个考场做法，似乎列出来就是 $O(n)$ 的。

直接设朴素 dp $f_i$ 表示前 $i$ 个数合法的方案数。考虑 $f_i\longleftarrow f_{i-1}$。

不妨用当前所有可行转移减去不合法的转移。

分析什么情况下转移不合法，首先 $(i-len,i]$ 全相同，然后由于 $f_{i-1}$ 是合法的，所以还要 $i-len$ 与 $i-len+1$ 不同。

分类讨论一下。

当 $(i-len,i]$ 全 $-1$ 时上一个数不管填什么都是 $k-1$ 种。

当 $(i-len,i]$ 非 $-1$ 的数有至少两种时不可能存在不合法情况。

唯一卡的点是 $(i-len,i]$ 有且仅有一种填法，这时 $i-len$ 必须和后面的情况不同。$i-len$ 有值时比较好做，考虑 $-1$ 时。

稍加思考一下，记 $nxt_i$ 表示 $i$ 后第一个非 $-1$ 的值的位置，显然我们每个点只需要多预处理填 $nxt_i$ 值的数的方案数，后面减掉即可。

记上面的这个为 $g_i$。你发现 $g_i$ 相当于原来加一个 $-1$ 的转移变成加 $nxt_i$ 位置的数，所以转移是一模一样的。

时间复杂度 $O(n)$。

我在 [BZOJ3269](https://hydro.ac/p/bzoj-P3269) 的做法和这题差不多，感觉从 $i-1$ 转移到 $i$ 给限制的思路也是比较可以推的。

剩下的细节在代码里，考场代码实现方式比较史请见谅，如果对这个思路有更好的想法欢迎找我讨论。

考场代码如下：

```cpp
/*
出发！前进！ 
*/
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
/*
cirno /se /se
furina /se /se
yanami /se /se
yamada /se /se
sayaka /se /se
konata /se /se
蓝仙未未 /se /se 
*/
namespace TYX_YNXK{
	#define il inline
	#define vd void
	#define bl bool
	#define ll long long
	#define ull unsigned ll
	#define db double
	#define ldb long db
	#define pii pair<int,int>
	#define fi first
	#define se second
	#define MP make_pair
	#define pb push_back
	#define N 2000005
	#define INF
	#define DEBUG cerr<<"\tfurina begin:\n"
	#define END cerr<<"\tyanami end.\n"
	#define c ch=getchar()
	il int read(){
		int x=0;bl w=1;char c;
		for(;ch<48||ch>57;c)if(ch=='-')w=0;
		for(;ch>47&&ch<58;c)x=(x<<3)+(x<<1)+(ch^48);
		return w?x:-x;
	}
	#undef c
	const int mod=1000000007;
	il int add(int a,int b){return (a+=b)>=mod&&(a-=mod),a;}
	il int del(int a,int b){return (a-=b)<0&&(a+=mod),a;}
	int n,k,lim,qpowk[N],f[N],g[N],s[N],sz[N],lst[N],nxt[N],ID[N];vector<int>tong[N];
	il bl check(int l,int r){
		if(l>r)return 1;
		int c=s[lst[r]],x=ID[lst[r]],len=r-l+1-(sz[r]-sz[l-1]);
		if(x-len+1>=0&&tong[c][x-len+1]>=l)return 1;
		return 0;
	}
	signed main(){
		n=read(),k=read(),lim=read();
		qpowk[0]=1;for(int i=1;i<=n;i++)qpowk[i]=1ll*k*qpowk[i-1]%mod;
		for(int i=1;i<=n;i++)s[i]=read();
		for(int i=1;i<=n;i++){
			if(~s[i]){
				lst[i]=i,ID[i]=tong[s[i]].size();
				tong[s[i]].pb(i);
				if(tong[s[i]].size()>=lim&&tong[s[i]][tong[s[i]].size()-lim]==i-lim+1)return puts("0"),0;
			}else sz[i]=1,lst[i]=lst[i-1];
			sz[i]+=sz[i-1];
		}
		for(int i=n;i;i--){
			if(~s[i]){
				nxt[i]=i;
			}else nxt[i]=nxt[i+1];
		}
		for(int i=0;i<lim;i++){
			f[i]=qpowk[sz[i]];
			if(!~s[i]&&nxt[i])g[i]=qpowk[sz[i]-1];
		}
		if(sz[lim]==lim){
			f[lim]=del(qpowk[sz[lim]],k);
			if(!~s[lim]&&nxt[lim])g[lim]=del(qpowk[sz[lim]-1],1);
		}else if(check(1,lim)){
			f[lim]=del(qpowk[sz[lim]],1);
			if(!~s[lim]&&nxt[lim]){
				if(s[nxt[lim]]==s[lst[lim]])g[lim]=del(qpowk[sz[lim]-1],1);
				else g[lim]=qpowk[sz[lim]-1];
			}
		}else{
			f[lim]=qpowk[sz[lim]];
			if(!~s[lim]&&nxt[lim])g[lim]=qpowk[sz[lim]-1];
		}
//		printf("f[%d]=%d g[%d]=%d\n",lim,f[lim],lim,g[lim]);
		for(int i=lim+1;i<=n;i++){
			f[i]=f[i-1];
			if(!~s[i])f[i]=1ll*f[i]*k%mod;
			if(sz[i]-sz[i-lim]==lim){
				f[i]=del(f[i],1ll*f[i-lim]*(k-1)%mod);
			}else{
				if(check(i-lim+1,i)){
					int c=s[lst[i]];
					if(~s[i-lim]){
						if(s[i-lim]!=c)f[i]=del(f[i],f[i-lim]);
					}else{
						f[i]=del(f[i],del(f[i-lim],g[i-lim]));
					}
				}
			}
			if(!~s[i]){
				g[i]=f[i-1];
				if(sz[i]-sz[i-lim]==lim||check(i-lim+1,i-1)&&s[lst[i]]==s[nxt[i]]){
					int c=s[nxt[i]];
					if(~s[i-lim]){
						if(s[i-lim]!=c)g[i]=del(g[i],f[i-lim]);
					}else{
						g[i]=del(g[i],del(f[i-lim],g[i-lim]));
					}
				}
			}
//			printf("f[%d]=%d g[%d]=%d\n",i,f[i],i,g[i]);
		}
		printf("%d",f[n]);
		return 0;
	}
}signed main(){
//	freopen("color.in","r",stdin);
//	freopen("color.out","w",stdout);
	TYX_YNXK::main();
	return 0;
}/*
y^2=ax^3+bx+c 椭圆曲线保佑
TL: 1.0s
ML: 512MB
*/
/*
好像是一道容斥的题？当时写了很多比较史的东西。
就是直接朴素 dp f[i] 表示前 i 个数有多少种方案。
考虑 i->i+1，当然首先判掉 0 的情况，那么我们要统计的方案数就是 (i-k,i] 相同且 i-k!=i-k+1 的方案数。

分讨有一点复杂。

现在还差一个点没分讨到——我要求 i-lim 时 s[i-lim] 填某一个数的方案数。
这东西只能 dp。设 g[i] 表示 i 填 nxt[i] 的方案数。
只对 s[i]=-1 考虑。同样考虑上述转移方式，即 f[i]->g[i+1] 就是。
你发现这转移不就多了一坨吗？ 
*/
/*
5 2 3
1 -1 1 -1 2
*/
```
