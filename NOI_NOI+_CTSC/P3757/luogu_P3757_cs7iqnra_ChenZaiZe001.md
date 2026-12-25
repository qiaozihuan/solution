## 题意描述
给定 $n$ 个点的树，边权为 $<$ 或 $>$。求有多少种将 $1\sim n$ 的正整数填入每个点的方案数，使得每条边两点间的大小关系满足要求。

$n\le3000$。

三倍经验：[P3757](https://www.luogu.com.cn/problem/P3757)、[P4099](https://www.luogu.com.cn/problem/P4099)、[P12639](https://www.luogu.com.cn/problem/P12639)，数据范围递增。

## 题解
与排列有关的题，要求数字不能重复，我脑子里的做法无非就三种：一种是按值从小到大填，一种是容斥，一种是暴力跑匹配或网络流。但是这题为我们开启了一种新思路：相对排名的合并。

设 $f_{i,j}$ 表示以 $i$ 为根的子树中，$i$ 的点权的排名为 $j$ 的方案数。则有 $f_{i,1}=1$。

考虑转移，现在需要将 $v$ 的答案合并到父亲 $u$ 上。设 $u$ 的子树大小为 $siz_u$，$v$ 的子树大小为 $siz_v$，$u$ 在其子树内排名为 $rku$，$v$ 在其子树内排名为 $rkv$，$v$ 子树内比 $u$ 的点权小的数有 $num$ 个。此时合并类似归并排序，图解如下。

![](https://cdn.luogu.com.cn/upload/image_hosting/310vasbj.png)

转移方程：
$$f_{u,rku+num}=\sum_{rku=1}^{siz_u}\sum_{rkv=1}^{siz_v}\sum_{num=0}^{rkv-1}f_{u,rku}f_{v,rkv}\binom{rku-1+num}{num}\binom{siz_u-rku+siz_v-num}{siz_v-num}\quad op=\texttt<$$
$$f_{u,rku+num}=\sum_{rku=1}^{siz_u}\sum_{rkv=1}^{siz_v}\sum_{num=rkv}^{siz_v}f_{u,rku}f_{v,rkv}\binom{rku-1+num}{num}\binom{siz_u-rku+siz_v-num}{siz_v-num}\quad op=\texttt>$$

时间复杂度 $O(n^3)$，此时我们已经通过了 [P3757](https://www.luogu.com.cn/problem/P3757)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 3010
int n,p,siz[N];
char c[N];
vector<pair<char,int> > e[N];
ll fac[N][2],f[N][N],g[N],ans;
const ll P=1e9+7;
ll qpw(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) (res*=a)%=P;
		(a*=a)%=P;
		b>>=1;
	}
	return res;
}
ll C(ll n,ll m){
	return fac[n][0]*fac[m][1]%P*fac[n-m][1]%P;
}
void merge(int u,int v,int rku,int rkv,int num){
	(f[u][rku+num]+=g[rku]*f[v][rkv]%P*C(rku-1+num,num)%P*C(siz[u]-rku+siz[v]-num,siz[v]-num))%=P;
}
void dfs(int u,int fa){
	siz[u]=1;
	f[u][1]=1;
	for(auto it:e[u]){
		int v=it.second;
		char op=it.first;
		if(v==fa) continue;
		dfs(v,u);
		for(int i=1;i<=siz[u]+siz[v];i++) g[i]=f[u][i],f[u][i]=0;
		for(int rku=1;rku<=siz[u];rku++)
			for(int rkv=1;rkv<=siz[v];rkv++)
				if(op=='<')
					for(int num=0;num<rkv;num++)
						merge(u,v,rku,rkv,num);
				else
					for(int num=rkv;num<=siz[v];num++)
						merge(u,v,rku,rkv,num);
		siz[u]+=siz[v];
	}
}
int main(){
	fac[0][0]=1;
	for(int i=1;i<N;i++) fac[i][0]=fac[i-1][0]*i%P;
	fac[N-1][1]=qpw(fac[N-1][0],P-2);
	for(int i=N-1;i>=1;i--) fac[i-1][1]=fac[i][1]*i%P;
	scanf("%d%s",&n,c+2);
	for(int i=2;i<=n;i++) e[i/2].push_back({c[i],i});
	dfs(1,0);
	for(int i=1;i<=n;i++) (ans+=f[1][i])%=P;
	printf("%lld",ans);
}
```

## 优化
观察转移式，发现 $rkv$ 仅在 $f_{v,rkv}$ 这一项中出现。我们将对 $rkv$ 和 $num$ 的求和符号换个位置。
$$f_{u,rku+num}=\sum_{rku=1}^{siz_u}\sum_{num=0}^{siz_v}f_{u,rku}(\sum_{rkv=num+1}^{siz_v}f_{v,rkv})\binom{rku-1+num}{num}\binom{siz_u-rku+siz_v-num}{siz_v-num}\quad op=\texttt<$$
$$f_{u,rku+num}=\sum_{rku=1}^{siz_u}\sum_{num=0}^{siz_v}f_{u,rku}(\sum_{rkv=1}^{num}f_{v,rkv})\binom{rku-1+num}{num}\binom{siz_u-rku+siz_v-num}{siz_v-num}\quad op=\texttt>$$

设 $sum_{v,i}=\sum_{j=1}^if_{v,j}$，前缀和优化即可。

每两个点只会在 LCA 处被合并一次，时间复杂度 $O(n^2)$，可以通过后两题。

[P4099](https://www.luogu.com.cn/problem/P4099) 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 3010
int T,n,u,v,siz[N];
char c;
vector<pair<char,int> > e[N];
ll fac[N][2],f[N][N],g[N],s[N],ans;
const ll P=1e9+7;
ll qpw(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) (res*=a)%=P;
		(a*=a)%=P;
		b>>=1;
	}
	return res;
}
ll C(ll n,ll m){
	return fac[n][0]*fac[m][1]%P*fac[n-m][1]%P;
}
void merge(int u,int v,int rku,int l,int r,int num){
	(f[u][rku+num]+=g[rku]*(s[r]-s[l-1]+P)%P*C(rku-1+num,num)%P*C(siz[u]-rku+siz[v]-num,siz[v]-num))%=P;
}
void dfs(int u,int fa){
	siz[u]=1;
	f[u][1]=1;
	for(auto it:e[u]){
		int v=it.second;
		char op=it.first;
		if(v==fa) continue;
		dfs(v,u);
		for(int i=1;i<=siz[u]+siz[v];i++) g[i]=f[u][i],f[u][i]=0;
		for(int i=1;i<=siz[v];i++) s[i]=(s[i-1]+f[v][i])%P;
		for(int rku=1;rku<=siz[u];rku++)
			for(int num=0;num<=siz[v];num++)
				if(op=='<')
					merge(u,v,rku,num+1,siz[v],num);
				else
					merge(u,v,rku,1,num,num);
		siz[u]+=siz[v];
	}
}
int main(){
	fac[0][0]=1;
	for(int i=1;i<N;i++) fac[i][0]=fac[i-1][0]*i%P;
	fac[N-1][1]=qpw(fac[N-1][0],P-2);
	for(int i=N-1;i>=1;i--) fac[i-1][1]=fac[i][1]*i%P;
	scanf("%d",&T);
	while(T--){
		scanf("%d",&n);
		for(int i=1;i<=n;i++) e[i].clear();
		memset(f,0,sizeof(f));
		for(int i=2;i<=n;i++){
			scanf("%d %c %d",&u,&c,&v);
			u++,v++;
			e[u].push_back({c,v});
			e[v].push_back({'<'^'>'^c,u});
		}
		dfs(1,0);
		ans=0;
		for(int i=1;i<=n;i++) (ans+=f[1][i])%=P;
		printf("%lld\n",ans);
	}
}
```

[P12639](https://www.luogu.com.cn/problem/P12639) 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define N 3010
int n,p,siz[N];
char c;
vector<pair<char,int> > e[N];
ll fac[N][2],f[N][N],g[N],s[N],ans;
const ll P=1e9+7;
ll qpw(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) (res*=a)%=P;
		(a*=a)%=P;
		b>>=1;
	}
	return res;
}
ll C(ll n,ll m){
	return fac[n][0]*fac[m][1]%P*fac[n-m][1]%P;
}
void merge(int u,int v,int rku,int l,int r,int num){
	(f[u][rku+num]+=g[rku]*(s[r]-s[l-1]+P)%P*C(rku-1+num,num)%P*C(siz[u]-rku+siz[v]-num,siz[v]-num))%=P;
}
void dfs(int u,int fa){
	siz[u]=1;
	f[u][1]=1;
	for(auto it:e[u]){
		int v=it.second;
		char op=it.first;
		if(v==fa) continue;
		dfs(v,u);
		for(int i=1;i<=siz[u]+siz[v];i++) g[i]=f[u][i],f[u][i]=0;
		for(int i=1;i<=siz[v];i++) s[i]=(s[i-1]+f[v][i])%P;
		for(int rku=1;rku<=siz[u];rku++)
			for(int num=0;num<=siz[v];num++)
				if(op=='<')
					merge(u,v,rku,num+1,siz[v],num);
				else
					merge(u,v,rku,1,num,num);
		siz[u]+=siz[v];
	}
}
int main(){
	fac[0][0]=1;
	for(int i=1;i<N;i++) fac[i][0]=fac[i-1][0]*i%P;
	fac[N-1][1]=qpw(fac[N-1][0],P-2);
	for(int i=N-1;i>=1;i--) fac[i-1][1]=fac[i][1]*i%P;
	scanf("%d",&n);
	for(int i=2;i<=n;i++){
		scanf("%d %c",&p,&c);
		e[p].push_back({c,i});
	}
	dfs(1,0);
	for(int i=1;i<=n;i++) (ans+=f[1][i])%=P;
	printf("%lld",ans);
}
```
