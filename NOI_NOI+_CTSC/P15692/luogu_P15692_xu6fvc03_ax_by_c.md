三倍经验：https://uoj.ac/problem/310 https://www.luogu.com.cn/problem/P15692 https://codeforces.com/problemset/problem/1906/K

如果你了解集合幂级数（设占位符 $o$，定义 $o^xo^y=o^{x\oplus y}$），容易想到答案为 $\sum[x^jy^j]\prod(x^{a_i}+y^{a_i}+1)$。

我们只关心 $x,y$ 的幂次是否相同，故可以将 $y$ 看作 $x^{-1}$（表示逆元），答案为 $[1]\prod(x^{a_i}+x^{-a_i}+1)$。由于是异或所以逆元就是其本身，故答案为 $[1]\prod(2x^{a_i}+1)$。（事实上也有其他视角来描述得出这个式子的过程，但这并不重要。）

:::info[很久以前写的内容，现在发现太垃圾了]
直接求肯定是不行的，考虑 fwt，$[1]\prod(2x^{a_i}+1)=[1]ifwt(fwt(\prod(2x^{a_i}+1)))$。那么我们只要求出 $fwt(\prod(2x^{a_i}+1))$ 即 $\prod[x^j]fwt(2x^{a_i}+1)$。

根据 fwt 的定义易知 $[x^j]fwt(2x^{a_i}+1)=2(-1)^{\lvert j\cap a_i\rvert}+1$。这个式子只有 $-1,3$ 两种取值，只需求出 $\sum[\lvert j\cap a_i\rvert\equiv 0\pmod 2]$ 就能确定它们的个数。

由于 $\sum[\lvert j\cap a_i\rvert\equiv 0\pmod 2]+\sum[\lvert j\cap a_i\rvert\equiv 1\pmod 2]=n$，只需计算 $\sum[\lvert j\cap a_i\rvert\equiv 0\pmod 2]-\sum[\lvert j\cap a_i\rvert\equiv 1\pmod 2]$，而这就是正常 fwt 解决的问题。

于是就解决了，时间复杂度 $O(V\log V)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
#define ers(S,X) (S).erase((S).find((X)))
#define uset unordered_set
#define umap unordered_map
#define mset multiset
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef double db;
constexpr int mod=998244353;
constexpr int I2=(mod+1)/2;
constexpr int S=(1<<17)+5;
ll ksm(ll a,ll b,ll p){a=a%p;ll r=1;while(b){if(b&1)r=r*a%p;a=a*a%p,b>>=1;}return r%p;}
void XOR_FWT(int n,int *a){
	for(int k=2;k<=(1<<n);k<<=1)for(int i=0;i<(1<<n);i+=k)for(int j=0;j<k>>1;j++){
		int p=a[i|j],q=a[i|j|(k>>1)];
		a[i|j]=(p+q)%mod,a[i|j|(k>>1)]=(p-q+mod)%mod;
	}
}
void XOR_IFWT(int n,int *a){
	for(int k=(1<<n);k>=2;k>>=1)for(int i=0;i<(1<<n);i+=k)for(int j=0;j<k>>1;j++){
		int p=a[i|j],q=a[i|j|(k>>1)];
		a[i|j]=(ll)(p+q)*I2%mod,a[i|j|(k>>1)]=(ll)(p-q+mod)*I2%mod;
	}
}
int n,f[S];
void slv(int _csid,int _csi){
	scanf("%d",&n);
	rep(i,1,n){int x;scanf("%d",&x),f[x]++;}
	XOR_FWT(17,f);
	rep(i,0,(1<<17)-1){
		if(f[i]*2>mod)f[i]-=mod;
		int c0=(n+f[i])/2,c1=(n-f[i])/2;
		f[i]=ksm(3,c0,mod)*ksm(mod-1,c1,mod)%mod;
	}
	XOR_IFWT(17,f);
	printf("%d\n",f[0]);
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=-1;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	// scanf("%d",&csid);
	rep(i,1,T)slv(csid,i);
}
}
int main(){string __name="";if(__name!="")freopen((__name+".in").c_str(),"r",stdin),freopen((__name+".out").c_str(),"w",stdout);ax_by_c::main();return 0;}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
:::

直接将每个值对应的 $2$ 项式乘起来，仍然是 $F_i=(a+bx^i)$ 的形式，然后可以直接算 $A=\prod F$。

考虑设计递归函数解决大小为 $2^n$ 的问题。参考普通 fwt，我们考虑算 $[x^i]A,[x^{i+2^{n-1}}]A$ 的和与差。

可以发现转化之后，第 $n$ 位的 01 就直接变成了一个系数，写出来和 fwt 差不多，这就能递归了。

$T(n)=2T(n-1)+2^n=O(n2^n)$，时间复杂度 $O(V\log V)$，跑的比之前还快。

另外我猜这个东西改成循环版还能快，感觉集合幂级数 $2$ 项式乘积问题算是废了。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
constexpr int mod=998244353,I2=mod+1>>1,S=(1<<17)+5;
inline int red(int x){return x>=mod?x-mod:x;}
inline void inc(int &x,int y){x=red(x+y);}
inline void dec(int &x,int y){x=red(x+mod-y);}
inline int dv2(int x){int t=x>>1;if(x&1)inc(t,I2);return t;}
int a[S],b[S],f[S],sva[S],svb[S];
void calc(int sz,int l){
    if(sz==1)return f[l]=red(a[l]+b[l]),void();
    for(int x=l,y=x+(sz>>1);x<l+(sz>>1);x++,y++){
        sva[y]=a[x],svb[y]=b[x],sva[x]=a[y],svb[x]=b[y];
        int axay=1ll*a[x]*a[y]%mod,bxby=1ll*b[x]*b[y]%mod,axby=1ll*a[x]*b[y]%mod,bxay=1ll*b[x]*a[y]%mod;
        a[x]=red(axay+bxby),b[x]=red(axby+bxay),a[y]=red(axay+mod-bxby),b[y]=red(bxay+mod-axby);
    }
    calc(sz>>1,l),calc(sz>>1,l+(sz>>1));
    for(int x=l,y=x+(sz>>1);x<l+(sz>>1);x++,y++){
        a[x]=sva[y],b[x]=svb[y],a[y]=sva[x],b[y]=svb[x];
        int p=f[x],q=f[y];f[x]=dv2(p+q),f[y]=dv2(red(p+mod-q));
    }
}
int main(){
    // freopen("A.in","r",stdin)-freopen("A.out","w",stdout);
    cin.tie(0)->sync_with_stdio(0);
    rep(i,0,(1<<17)-1)a[i]=1,b[i]=0;
    int n;cin>>n;while(n--){
        int x;cin>>x;
        int p=red(a[x]+red(b[x]<<1)),q=red(red(a[x]<<1)+b[x]);
        a[x]=p,b[x]=q;
    }
    calc(1<<17,0),cout<<f[0]<<'\n';
    return 0;
}
/*
ulimit -v 1048576;ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;time ./%
ulimit -s 1048576
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o %;size %;time ./%
*/
```
