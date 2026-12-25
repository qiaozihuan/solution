# 思路分析

令 $p_u$ 表示 $u$ 的父亲节点。根据 $l_i\le r_i<i$，不难有 $p_u<u$。

设 $u<v$，则 $p_v$ 一定在 $(u,v)$ 的路径上。

考虑证明：若 $p_v$ 不在 $(u,v)$ 路径上，当且仅当 $v$ 时 $u$ 的祖先，根据 $p_u<u$ 可以得到 $u$ 的祖先编号小于 $u$，即 $u>v$，与 $u<v$ 矛盾，故原命题得证。

以上完成本题最为关键的结论证明。

若对于每一次加操作，都暴力完成，复杂度显然是指数级。

不过对于每一种加操作，都可以用 $(u,v)$ 表示（下文均假设 $u<v$）且 $(u,v)$ 的加操作可以转化为 $(u,p_v)$ 的加操作。

若对链 $(a,b)$ 的加操作对链 $(c,d)$ 的加操作有影响，必须满足 $b<d$。且对于 $a\ne b$ 的情况，对链 $(a,c)$ 的加操作和链 $(b,c)$ 的加操作之间不会互相影响。

也就是说，我们以第二维划分所有链，可以分成若干层，当前层只会影响这层之前的层，且层内部之间不会影响。

可以设计出一个递推状物，设 $g_{u,v}$ 表示所有操作对 $(u,v)$ 这条链加上的期望值，则有：

$$g_{u,p_v}\gets g_{u,p_v}+\dfrac{g_{u,v}}{r_v-l_v+1}$$

其实是简单排列组合原理，每一层内部的转移因为无所谓，所以第一维的枚举顺序可以随便来。

递推完所有的 $g_{u,v}$ 后，考虑计算点 $u$ 的答案，根据结论，只要 $v<u$，那么 $(v,u)$ 的路径一定包含 $(p_u,u)$ 这条链，且对于任意 $(a,u),(b,u)$ 之间互不影响，说明 $(a,u),(b,u)$ 代表的加操作独立，可以直接加起来。

因此答案为 $\sum_{v<u}g_{v,u}$。直接做需要枚举每个点的父亲，时间复杂度 $O(n^3)$。


::::info[Code]
```cpp
#include <iostream>
#include <cstdio>
using namespace std;
const int mod=998244353;
const int N=5005;
typedef long long ll;
ll g[N][N],sum,inv[N];
int n,m,l[N],r[N];
ll ksm(ll a,ll b){
	ll ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int main(){
	scanf("%d",&n);
	for(int i=0;i<=n;i++)inv[i]=ksm(i,mod-2);
	for(int i=2;i<=n;i++)scanf("%d %d",l+i,r+i);
	scanf("%d",&m);
	for(int i=1,u,v,w;i<=m;i++){
		scanf("%d %d %d",&u,&v,&w);
		if(u>v)swap(u,v);
		g[u][v]=(g[u][v]+w)%mod;
	}
	for(int j=n;j>=1;j--){
		for(int i=1;i<j;i++){
			for(int k=l[j];k<=r[j];k++){
				if(k>i){
					g[i][k]+=g[i][j]*inv[r[j]-l[j]+1]%mod;
					g[i][k]%=mod;
				}else if(k<i){
					g[k][i]+=g[i][j]*inv[r[j]-l[j]+1]%mod;
					g[k][i]%=mod;
				}
			}
		}
	}
	for(int j=2;j<=n;j++){
		sum=0;
		for(int i=1;i<j;i++){
			sum+=g[i][j];
			sum%=mod;
		}
		printf("%lld ",sum);
	}
	return 0;
} 
```
::::

注意到编码过程中，为了方便讨论，我们始终只对 $u<v$ 的状态操作，因此若出现 $p_v<u$ 的情况，要操作 $g_{p_v,u}$ 而不是 $g_{u,p_v}$。

考虑优化这个过程，把 $g$ 数组当成一个二维平面，代码中 $k>i$ 的部分实际上是对横着的一段加上了一个数。$k<i$ 的部分是对竖着的一段加上了一个数。

可以用二维差分优化，递推的过程中求差分的前缀和数组，因为要求前缀和，所以第一维的枚举顺序也需要确定。

::::info[Code]

```cpp
#include <iostream>
#include <cstdio>
using namespace std;
const int mod=998244353;
const int N=5005;
typedef long long ll;
ll g[N][N],sum,inv[N];
int n,m,l[N],r[N];
const int MAXSIZE=(1<<20);
char buf[1<<20],*p1,*p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,MAXSIZE,stdin),p1==p2)?EOF:*p1++)
inline void read(int &a){
	int x=0,f=1;char ch=gc();
	while(!isdigit(ch)){if(ch=='-')f=-1;ch=gc();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+ch-48,ch=gc();
	return a=x*f,void();
}
inline void add(int l1,int r1,int l2,int r2,ll v){
	g[r1][r2]=(g[r1][r2]+v)%mod;
	g[r1][l2-1]=(g[r1][l2-1]-v)%mod;
	g[l1-1][r2]=(g[l1-1][r2]-v)%mod;
	g[l1-1][l2-1]=(g[l1-1][l2-1]+v)%mod;
	return;
}
int main(){
	read(n);
	inv[1]=inv[0]=1;
    for(int i=2;i<=n;i++)inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	for(int i=2;i<=n;i++)read(l[i]),read(r[i]); 
	read(m);
	for(int i=1,u,v,w;i<=m;i++){
		read(u),read(v),read(w);
		if(u>v)swap(u,v);
		add(u,u,v,v,w);
	}
	for(int j=n;j>=1;j--){
		for(int i=n;i>=1;i--){
			g[i][j]=(g[i][j]+g[i+1][j]+g[i][j+1]-g[i+1][j+1])%mod;
			if(i<j){
				ll val=g[i][j]*inv[r[j]-l[j]+1]%mod;
				if(i>=l[j])add(l[j],min(i,r[j]),i,i,val);
				if(i<=r[j])add(i,i,max(i,l[j]),r[j],val);
			}
		}
	}
	for(int j=2;j<=n;j++){
		sum=0;
		for(int i=1;i<j;i++)sum=(sum+g[i][j])%mod;
		printf("%lld ",(sum%mod+mod)%mod);
	}
	return 0;
}
```
::::

这样，时间复杂度就被优化到 $O(n^2)$ 了。简单卡常即可通过本题。

如有错误，请指出。
