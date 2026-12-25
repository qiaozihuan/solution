> 给定 $n$ 个数的序列 $a_1\sim a_n$。
>
> 首先写下 $a_1$，然后对于每个数选择写在已写下的所有数的左边/右边，得到最终序列。
>
> 问最终序列的**最长严格递增子序列**长度的最大值 $mx$，以及所有最长严格递增子序列长度等于 $mx$ 的序列中，最长严格递增子序列个数的总和。
>
> $n\le 2\times 10^5,a_i\le 10^9$。

看到放左边/右边就想到 LDS/LIS，并猜测贡献一定是 LDS 长度 + LIS 长度的形式。

发现对于最终的**最长严格递增子序列**，设其在原数组的下标为 $i_1,i_2\cdots i_k$，一定有 $i_1>i_2>\cdots >i_t<i_{t+1}<\cdots<i_k$（因为我们每次都从最左/最右边放入），令 $i_t=p$。

显然可以使得 $p$ 以及 $p$ 前面是 $a[p,n]$ 中 $p$ 开头的 LDS 的翻转，$p$ 以及 $p$ 后面是 $a[p,n]$ 中 $p$ 开头的 LIS，此时 LDS 和 LIS 除了共用 $p$ 之外无交集，互不影响，且长度最大。

于是维护 $f_i/g_i$ 表示 $i$ 开头的 LIS/LDS 长度，$cntf_i,cntg_i$ 表示 $i$ 开头的最长 LIS/LDS 数量。

于是 $mx=\max_i\{f_{i}+g_i-1\}$，此时方案数为 $Ans=\Big(\sum[f_i+g_i-1=mx]cntf_i\cdot cntg_i\Big)2^{n-mx}$，因为不在**最长严格递增子序列**中的数以及 $p$ 可以随便放。

时间复杂度 $\mathcal{O}(n\log n)$。
```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 2e5 + 10;
const int mod = 1e9 + 7;

int n,mx=0,ans=0;
int a[MAXN],b[MAXN],cnt=0;
int f[MAXN],g[MAXN];
int cntf[MAXN],cntg[MAXN];

int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=1ll*res*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return res;
}

struct BIT{
	#define lowbit(x) ((x)&(-(x)))
	PII c[MAXN];
	void update(int x,PII k){
		while(x<=cnt){
			if(k.first>c[x].first) c[x]=k;
			else if(k.first==c[x].first) c[x].second=(c[x].second+k.second)%mod;
			x+=lowbit(x);
		}
	}
	PII query(int x){
		PII res={0,0};
		while(x){
			if(c[x].first>res.first) res=c[x];
			else if(c[x].first==res.first) res.second=(res.second+c[x].second)%mod;
			x-=lowbit(x);
		}
		return res;
	}
}T1,T2;

int main(){
	freopen("seq.in","r",stdin);
	freopen("seq.out","w",stdout);
	scanf("%d",&n);
	FL(i,1,n) scanf("%d",&a[i]),b[++cnt]=a[i];
	sort(b+1,b+cnt+1);
	cnt=unique(b+1,b+cnt+1)-b-1;
	FL(i,1,n) a[i]=lower_bound(b+1,b+cnt+1,a[i])-b;
	FR(i,n,1){
		PII t=T1.query(cnt-(a[i]+1)+1);
		f[i]=t.first+1,cntf[i]=(f[i]!=1?t.second:1);
		T1.update(cnt-a[i]+1,{f[i],cntf[i]});
		t=T2.query(a[i]-1);
		g[i]=t.first+1,cntg[i]=(g[i]!=1?t.second:1);
		T2.update(a[i],{g[i],cntg[i]});
		mx=max(mx,f[i]+g[i]-1);
	}
	FL(i,1,n) if(f[i]+g[i]-1==mx) ans=(ans+1ll*cntf[i]*cntg[i]%mod)%mod;
	printf("%d %lld\n",mx,1ll*ans*qpow(2,n-mx)%mod);
}
```
