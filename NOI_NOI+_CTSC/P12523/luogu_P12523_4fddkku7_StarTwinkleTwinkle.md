自己认为是这场比赛唯一可做的题，虽然思考 5min，代码 25min，但卡常 2h。

先想想查询操作。每个数都可以选或不选（不选则 $\times 1$），由乘法原理，可得所有子序列元素之积的和为区间内所有数与 $1$ 之和的乘积。又因为子序列非空，故区间 $[l,r]$ 内的所有非空子序列的元素之积的和为 ${\textstyle\prod_{i=l}^{r}(a_i+1)}-1$。

然后我们再想想修改操作。令 $g_k(a_i)$ 表示执行 $k$ 次 $a_i\gets f(a_i)$ 后所得到的值。考虑对 $g_1(a_i)$ 进行变形：

$$g_1(a_i)=a_i(a_i+2)=a_i^2+2a_i=(a_i+1)^2-1$$

以此类推，可得 $g_k(a_i)=(a_i+1)^{2^k}-1$。

由上，发现都有一部分 $a_i+1$，令 $x_i=a_i+1$，则也就是修改也就是将 $x_i\gets x_i^{2^k}$，查询也就是求出区间乘积与 $1$ 的差。根据费马小定理，修改也就是 $x_i\gets x_i^{2^k\mod (p-1)}$。故我们使用区间乘方，区间求乘积的线段树即可解决。时间复杂度为 $O(n+m\log n\log p)$。

到这里，也仅仅有下位蓝的难度。

由比赛经验，可以知道可恶的出题人卡双老哥，故我们得想一想优化。

设 $g$ 为素数 $p$ 的原根（在本题，$p$ 给定为 $10^9+7$，$p$ 的其中一个原根为 $5$）,然后令 $x_i\gets\operatorname{ind}_{g}{x_i}$（在模 $p$ 意义下），现在，$g^{x_i}\equiv a_i+1\pmod{p}$。

对于修改操作：第 $i$ 个数 $g^{x_i}$ 就会变成 $(g^{x_i})^{2^k}\equiv g^{x_i2^k}\pmod{p}$。

对于查询操作：${\textstyle\prod_{i=l}^{r}(g^{x_i})}-1\equiv g^{\textstyle\sum_{i=l}^{r}x_i}-1\pmod{p}$。

所以，我们只用维护区间乘，区间求和的线段树即可。再加上前面的转换（参考 P11175），总时间复杂度为 $O(\cfrac{p^{0.75}}{\log^{0.5}{p}}+n\log p+m\log n+m\log p)$。

到这里，由于官方不给贴代码，我也不想贴，但~~为了多凑点字~~还是贴上一个吧。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>

#define IOSIZE (1 << 20)
char buf[IOSIZE], *p1 = buf, *p2 = buf;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, IOSIZE, stdin), p1 == p2) ? EOF : *p1++)
inline int read() { int x = 0; char c = '%'; while (c < '0' || c > '9') c = gc(); while (c >= '0' && c <= '9') x = x * 10 + c - '0', c = gc(); return x; }
using namespace std;
inline long long quick_pow(long long x,long long y,int mod){
	x%=mod;
	long long ans=1;
	while(y){if(y&1)(ans*=x)%=mod;(x*=x)%=mod,y>>=1;}
	return ans;
}
const int mod=1e9+7;
const int pmod=1e9+6;
const int g=5,B=sqrt(mod)+1;
int lim;
long long iglim;
int cnt;
int pri[100005],tag[100005],d[100005],ans[100005];
__gnu_pbds::gp_hash_table<int,int>idx;
int calc(int val){
	long long cur=val;
	for(int i=0;i<=mod/lim;++i){
		if(idx[cur])return idx[cur]-1+i*lim;
		cur=cur*iglim;cur%=mod;
	}
}
int solve(int x){
	if(x<=B)return ans[x];
	int q=mod/x,r=mod%x,ret;
	if((r<<1)<=x){
		ret=solve(r)-ans[q]+(pmod>>1);
	}else{
		ret=solve(x-r)-ans[q+1];
	}
	ret%=pmod;
	while(ret<0)ret+=pmod;
	return ret;
}
inline void init()
{
	for(int i=2;i<=B;++i)
	{
		if(!tag[i])pri[++cnt]=i,d[i]=i;
		for(int j=1;j<=cnt&&i*pri[j]<=B;j++){
			tag[i*pri[j]]=1;
			d[i*pri[j]]=pri[j];
			if(i%pri[j]==0)break;
		}
	}
	lim=min(mod,max(1,(int)sqrt(1ll*cnt*mod)));
	long long cur=1;
	for(int i=0;i<lim;++i){
		idx[cur]=i+1;
		cur=(cur<<2)+cur;
		while(cur>=mod)cur-=mod;
	}
	iglim=quick_pow(quick_pow(g,mod-2,mod),lim,mod);
	ans[1]=0;
	for(int i=2;i<=B;++i){
		if(!tag[i])ans[i]=calc(i);
		else ans[i]=(ans[d[i]]+ans[i/d[i]])%(mod-1);
	}
}
int type,n,m,a[2000001<<2];
long long tree[2000001<<2],lazy[2000001<<2];
inline void build(long long root,long long l,long long r){
	if(l==r){tree[root]=a[l];return;}
	build(root<<1,l,(l+r)>>1);
	build(root<<1|1,(l+r+2)>>1,r);
	tree[root]=tree[root<<1]+tree[root<<1|1];
	tree[root]%=pmod;
}
inline void ad(long long root,long long l,long long r,long long v){
	lazy[root]*=v,lazy[root]%=pmod;
	tree[root]*=v,tree[root]%=pmod;
}
inline void push_down(long long root,long long l,long long r){
	if(lazy[root]==1)return;
	ad(root<<1,l,(l+r)>>1,lazy[root]);
	ad(root<<1|1,(l+r+2)>>1,r,lazy[root]);
	lazy[root]=1;
}
inline void update(long long root,long long l,long long r,long long lr,long long rr,long long v){
	if(l>rr||r<lr)return;
	if(lr<=l&&rr>=r){ad(root,l,r,v);return;}
	push_down(root,l,r);
	update(root<<1,l,(l+r)>>1,lr,rr,v);
	update(root<<1|1,(l+r+2)>>1,r,lr,rr,v);
	tree[root]=tree[root<<1]+tree[root<<1|1];
	tree[root]%=pmod;
}
inline long long query(long long root,long long l,long long r,long long lr,long long rr){
	if(l>rr||r<lr)return 0;
	if(lr<=l&&rr>=r)return tree[root];
	push_down(root,l,r);
	return (query(root<<1,l,(l+r)>>1,lr,rr)+query(root<<1|1,(l+r+2)>>1,r,lr,rr))%pmod;
}
signed main(){
	init();
	n=read(),m=read(),type=read();
	for(int i=1;i<=(n<<2);++i)lazy[i]=1;
	for(int i=1;i<=n;i++){
		a[i]=read();
		a[i]++;
		a[i]=solve(a[i]);
	}
	build(1,1,n);
	int op,c,v,b;
	long long sum=0;
	while(m--){
		op=read();
		if(op==1){
			c=read(),v=read(),b=read();
			update(1,1,n,c,v,quick_pow(2ll,b,pmod));
		}
		else{
			c=read(),v=read();
			if(type==0)printf("%lld\n",(quick_pow(g,query(1,1,n,c,v),mod)+pmod)%mod);
			else sum^=(quick_pow(g,query(1,1,n,c,v),mod)+pmod)%mod;
		}

	}
	if(type==1)printf("%lld",sum);
	return 0;
}
```
