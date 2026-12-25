这个区间的权值是一个经典问题，可以采用莫比乌斯反演来解决：

$$\sum_{b_1=1}^{a_l}\sum_{b_2=1}^{a_{l+1}}\sum_{b_3=1}^{a_{l+2}}\dots \sum_{b_{r-l+1}=1}^{a_r}[\gcd(b_1,b_{2},\dots,b_{r-l+1})=1]$$

$$=\sum_{b_1=1}^{a_l}\sum_{b_2=1}^{a_{l+1}}\sum_{b_3=1}^{a_{l+2}}\dots \sum_{b_{r-l+1}=1}^{a_r}\sum_{d|\gcd(b_1,b_{2},\dots,b_{r-l+1})}\mu(d)$$

$$=\sum_{d=1}^V\mu(d)\prod_{i=l}^r\lfloor \frac{a_i}d \rfloor$$

也就是说我们需要求下面这个式子：

$$\sum_{l=1}^n \sum_{r=l}^n \sum_{d=1}^V\mu(d)\prod_{k=l}^r\lfloor \frac{a_k}d \rfloor$$

变换求和顺序：

$$\sum_{d=1}^V\mu(d) \sum_{l=1}^n \sum_{r=l}^n \prod_{k=l}^r\lfloor \frac{a_k}d \rfloor$$

考虑枚举 $d=1\sim V$，同时动态维护后面的东西。注意到单个 $\lfloor \frac{a_k}d \rfloor$ 的变化次数为 $O(\sqrt n)$ 量级（默认 $n,V$ 同阶，下文同理），所以所有的 $\lfloor \frac{a_k}d \rfloor$ 的变化次数总和为 $O(n\sqrt n)$。

接下来我们把问题转化为维护一个数据结构，支持以下两种操作：

- 单点修改。

- 求全局所有子区间的积的和。

这个问题可以采用线段树解决，具体来说，线段树每个节点维护区间的积、前缀积的和、后缀积的和以及答案，容易进行信息的合并。

至此我们做到了 $O(n\sqrt n \log n)$，理论上可以通过，但因常数太大 TLE 了，所以我们添加一个优化：设立一个阈值 $B$，当 $d$ 增加时会影响的点超过 $B$ 个，我们直接暴力把线段树重构，取 $B=6000$ 就可以轻松通过此题。

```cpp
#include<bits/stdc++.h>
#define N 70005
using namespace std;
const int mod=998244353;
int n,b[N],V=N-5,pre[N*4],suf[N*4],a[N*4],mul[N*4];
int inv[N],ans;
vector<int>e[N];
int qpow(int x,int y){
	int ans=1;
	while(y){
		if(y&1)ans=1ll*ans*x%mod;
		x=1ll*x*x%mod;y>>=1; 
	}
	return ans;
}
void pushup(int x){
	mul[x]=1ll*mul[x*2]*mul[x*2+1]%mod;
	a[x]=(a[x*2]+a[x*2+1]+1ll*suf[x*2]*pre[x*2+1])%mod;
	suf[x]=(1ll*suf[x*2]*mul[x*2+1]+suf[x*2+1])%mod;
	pre[x]=(1ll*pre[x*2+1]*mul[x*2]+pre[x*2])%mod;
}
void build(int x,int l,int r,int d){
	if(l==r){
		a[x]=pre[x]=suf[x]=mul[x]=b[l]/d;return;
	}
	int mid=(l+r)>>1;
	build(x*2,l,mid,d);build(x*2+1,mid+1,r,d);
	pushup(x);
}
void update(int x,int l,int r,int k,int v){
	if(l==r){
		pre[x]=1ll*pre[x]*v%mod;suf[x]=1ll*suf[x]*v%mod;
		a[x]=1ll*a[x]*v%mod;mul[x]=1ll*mul[x]*v%mod;return;
	}
	int mid=(l+r)>>1;
	if(k<=mid)update(x*2,l,mid,k,v);
	else update(x*2+1,mid+1,r,k,v);
	pushup(x);
}
int mu[N],vis[N],p[N],cnt,B=6000;
void init(int n){
	mu[1]=1;
	for(int i=2;i<=n;++i){
		if(!vis[i])p[++cnt]=i,mu[i]=-1;
		for(int j=1;j<=cnt&&i*p[j]<=n;++j){
			vis[i*p[j]]=1;
			if(i%p[j]==0){
				mu[i*p[j]]=0;break;
			}
			mu[i*p[j]]=mu[i]*mu[p[j]]; 
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;b[0]=1;
	init(V);
	for(int i=1;i<=n;++i)cin>>b[i];
	for(int i=1;i<=V;++i)inv[i]=qpow(i,mod-2);
	for(int i=1;i<=n;++i){
		int x=b[i];
		for(int l=1,r;l<=x;l=r+1){
			r=x/(x/l);e[l].push_back(i);
		}
		e[b[i]+1].push_back(i);
	}
	for(int i=1;i<=V;++i){
		if(i==1||e[i].size()>B)build(1,1,n,i);
		else{
			for(int j:e[i]){
				int lst,now;
				if(i!=1)lst=b[j]/(i-1);
				else lst=1;
				now=b[j]/i;
				update(1,1,n,j,1ll*now*inv[lst]%mod);
			}
		}
		ans=(ans+1ll*mu[i]*a[1]+mod)%mod;
	}
	cout<<ans;
	return 0;
}
```
