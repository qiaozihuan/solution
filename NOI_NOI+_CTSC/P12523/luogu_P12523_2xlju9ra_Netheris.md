这题看着比较 hard，但其实只要了解一点儿原根就比较简单了。

询问问的是区间子序列的乘积之和，那么显然答案就是 $\displaystyle\prod_{i=l}^{r}(a_i+1) -1$。

然后我们再看修改操作，$x$ 变成 $x(x+2)$，那么 $x+1$ 就变成了 $(x+1-1)(x+1+1)+1$，平方差打开后得到 $x+1$ 变为 $(x+1)^2$。

所以我们直接考虑维护 $a_i+1$ 的值，修改操作就是区间乘方操作，将每个数 $x$ 变为 $x^{2^k}$；询问操作显然就是查区间乘积了。

这样的时间复杂度是两只 $\log$，应该过不了。

如何优化？我们的时间复杂度瓶颈在于修改时的乘方操作，所以考虑转化此操作。我们都知道，如果我们能把维护的数变成一些同底数的乘方形式，那么我们直接维护指数，时间复杂度就可以变成一只 $\log$ 了。

其实有个东西叫原根，它满足一个非常好的性质：

设 $g$ 为 $p$ 的一个原根，那么对于所有与 $p$ 互质的 $a$，至少存在一个非负整数 $b$，满足 $a \equiv g^b \pmod{p} $。

$10^9+7$ 的一个原根是 $5$，只需用 BSGS 把 $a_i+1$ 变成 $5$ 的若干次方即可。

贴个代码。


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1e6+5;
const int mod=1e9+7,mod1=1e9+6,r=30;
inline int ksm(int a,int k,int mod){
	int res=1;
	for(;k;k>>=1,a=1ll*a*a%mod)
		if(k&1)res=1ll*res*a%mod;
	return res;
}
const int N=4e7;
struct hash_map{
	int a[N][2];
	bitset<N>vis;
	inline void insert(int x,int y){
		int i=x%N;
		while(vis[i])(++i==N)&&(i=0);
		a[i][0]=x;a[i][1]=y;vis[i]=1;
	}
	inline long long find(int x){
		int i=x%N;
		while((vis[i])&&a[i][0]!=x)(++i==N)&&(i=0);
		return vis[i]?a[i][1]:-1;
	}
}f;
int type,ans;
int n,q;
int a[Maxn];
struct Tree{
	int ls,rs,data,tag;
}t[Maxn<<2];
void build(int x,int l,int r){
	t[x].tag=1;if(l==r)return void(t[x].data=a[l]);
	int mid=l+r>>1;
	build(x<<1,l,mid);build(x<<1|1,mid+1,r);
	t[x].data=(t[x<<1].data+t[x<<1|1].data)%mod1;
}
inline void add_(int x,int p){
	t[x].data=1ll*t[x].data*p%mod1;
	t[x].tag=1ll*t[x].tag*p%mod1;
}
inline void spread(int x){
	if(t[x].tag==1)return;
	add_(x<<1,t[x].tag);add_(x<<1|1,t[x].tag);
	t[x].tag=1;
}
void change(int x,int l,int r,int L,int R,int p){
	if(L<=l&&r<=R)return void(add_(x,p));
	int mid=l+r>>1;spread(x);
	if(mid>=L)change(x<<1,l,mid,L,R,p);
	if(mid<R)change(x<<1|1,mid+1,r,L,R,p);
	t[x].data=(t[x<<1].data+t[x<<1|1].data)%mod1;
}
int query(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return t[x].data;
	int mid=l+r>>1,res=0;spread(x);
	if(mid>=L)res=query(x<<1,l,mid,L,R);
	if(mid<R)res=(res+query(x<<1|1,mid+1,r,L,R))%mod1;
	return res;
}
int main(){
	n=read();q=read();type=read();
	int now=1,pw=ksm(5,r,mod),inv=ksm(5,mod-2,mod);
	for(int i=0;i*r<mod;i++)f.insert(now,i*r),now=1ll*now*pw%mod;
	for(int i=1;i<=n;i++){
		a[i]=read()+1;
		int now=1;
		for(int j=0;j<r;j++){
			int tmp=f.find(1ll*a[i]*now%mod);
			if(~tmp){a[i]=tmp+j;break;}
			now=1ll*now*inv%mod;
		}
	}build(1,1,n);
	while(q--){
		int op=read();
		if(op==1){
			int l=read(),r=read(),k=read();
			change(1,1,n,l,r,ksm(2,k,mod-1));
		}else{
			int l=read(),r=read();
			int res=(mod+ksm(5,query(1,1,n,l,r),mod)-1)%mod;
			if(type)ans^=res;
			else printf("%d\n",res);
		}
	}if(type)printf("%d\n",ans);
	return 0;
}
```
