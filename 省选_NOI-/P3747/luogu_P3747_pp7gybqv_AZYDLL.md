前置知识：欧拉降幂公式（都做到这题了应该没人不会这个吧）。

做这道题之前建议先去做一下 [P4139](https://www.luogu.com.cn/problem/P4139) 和 [P4145](https://www.luogu.com.cn/problem/P4145)。

# 思路

首先看到 $a_i=c^{a_i}$ 的操作。显然经过若干次操作后 $a_i$ 会变成形如 $c^{c^{c^{~\dots^{s_i}}}}$（$s_i$ 为 $a_i$ 的初始值）的指数塔，于是想到每次操作后对于每个被操作的 $a_i$ 可以 $O(\log^2 p)$ 计算它的新值。

然而题目要求最高单次 $O(\log^2 n)$ 区间修改、区间查询，显然要我们维护某个神秘的数据结构。但是我并不会支持区间 $a_i=c^{a_i}$ 的数据结构，于是我想到了 [P4145](https://www.luogu.com.cn/problem/P4145)。

本题与 [P4145](https://www.luogu.com.cn/problem/P4145) 具有一个非常相似的性质：在本题中，每个 $a_i$ 至多被有效地操作 $2 \log p$ 次。此后无论再操作多少次，$a_i$ 的值都不会再发生改变。于是我们可以像 [P4145](https://www.luogu.com.cn/problem/P4145) 一样用并查集跳过已经完成操作的元素，时间复杂度来到 $O(n \log^3 p)$。

但是这个时间复杂度非常危险，极有可能被卡常。注意到本题计算幂时底数是确定的 $c$ 且至多有 $2 \log p$ 个可能的模数，我们可以使用光速幂，一种比快速幂更快的算法。

对于每个可能用到的模数 $p$，我们 $O(\sqrt[]{p})$ 预处理出 $c,c^1, \dots ,c^{\lfloor \sqrt[]{p} \rfloor}$ 与 $c^{\lfloor \sqrt[]{p} \rfloor},c^{2\lfloor \sqrt[]{p} \rfloor}, \dots ,c^{(\lfloor \sqrt[]{p} \rfloor)^2}$。每次要计算 $c^b \bmod p$ 时，可以 $O(1)$ 计算 $c^{b \bmod \lfloor \sqrt[]{p} \rfloor}c^{\left\lfloor \frac{b}{\lfloor \sqrt[]{p} \rfloor} \right\rfloor} \bmod p$。

于是 $O(\log p \sqrt[]{p})$ 对所有可能的模数进行预处理后，总时间复杂度来到 $O(n \log^2 p)$，稳稳通过本题。

最后，注意到本题最多询问 $2 \log p$ 个不同的 $\phi(p)$，我们可以单次 $O(\sqrt[]{p})$ 求 $\phi(p)$ 来代替线性筛，被卡常的朋友可以试一下。

# 代码

```cpp
#include<bits/stdc++.h>
#define MAXK 45
#define MAXN 50005
#define MAXM 10000005
#define MAXP 100000005

using namespace std;
namespace FastIO
{
	inline string _rs()
	{
		string str="";
		int ch=getchar();
		while(ch==' ' || ch=='\n' || ch=='\r') ch=getchar();
		while(ch!=' ' && ch!='\n' && ch!='\r' && ch!=EOF){
			str.push_back(ch);
			ch=getchar();
		}
		return str;
	}
	inline void _ws(string a,char b)
	{
		int len=a.size();
		for(int i=0;i<len;i++) putchar(a[i]);
		putchar(b);
		return ;
	}
	inline int _r()
	{
		int flag=1,ans=0,ch=getchar();
		while((ch<'0' || ch>'9') && ch!=EOF){
			if(ch=='-') flag=-1;
			ch=getchar();
		}
		while(ch>='0' && ch<='9'){
			ans=(ans<<1)+(ans<<3)+(ch^48);
			ch=getchar();
		}
		return flag*ans;
	}
	inline void _w(int a,char b)
	{
		if(a<0) a=-a,putchar('-');
		int sta[22],top=0;
		do{
			sta[top++]=a%10;
			a/=10;
		}while(a);
		while(top) putchar(sta[--top]^48);
		putchar(b);
		return ;
	}
}
using namespace FastIO;

signed phi[MAXP];
int n,m,xp,c,sq,opt,l,r,a[MAXN],b[MAXN],pd[MAXK][MAXN],pd1[MAXK][MAXN],Prime[MAXM],cnt;
long long pw[MAXK][MAXN],pw1[MAXK][MAXN];
bitset<MAXP> isPrime;

struct node{int l,r,dat;};
struct XDTree
{
	node T[MAXN*4];
	void build(int p,int l,int r)
	{
		T[p].l=l,T[p].r=r;
		if(l==r){
			T[p].dat=a[l]%xp;
			return ;
		}
		
		int mid=(l+r)/2;
		build(p*2,l,mid);
		build(p*2+1,mid+1,r);
		T[p].dat=(T[p*2].dat+T[p*2+1].dat)%xp;
		return ;
	}
	void change(int p,int x,int k)
	{
		if(T[p].l==T[p].r){
			T[p].dat=k%xp;
			return ;
		}
		
		int mid=(T[p].l+T[p].r)/2;
		if(x<=mid) change(p*2,x,k);
		else change(p*2+1,x,k);
		T[p].dat=(T[p*2].dat+T[p*2+1].dat)%xp;
		return ;
	}
	int ask(int p,int l,int r)
	{
		if(l<=T[p].l && T[p].r<=r){
			return T[p].dat;
		}
		
		int mid=(T[p].l+T[p].r)/2,ans=0;
		if(l<=mid) ans+=ask(p*2,l,r);
		if(r>mid) ans+=ask(p*2+1,l,r);
		return ans%xp;
	}
} T;

struct BCJ
{
	int fa[MAXN];
	int get(int p)
	{
		if(fa[p]<0) return p;
		return fa[p]=get(fa[p]);
	}
	void merge(int a,int b)
	{
		int a1=get(a),b1=get(b);
		if(a1==b1) return ;
		fa[a1]=b1;
		return ;
	}
} B;

/*
void getPrime()
{
	phi[1]=1;
	for(int i=2;i<=MAXP-5;i++){
		if(isPrime[i]==0){
			phi[i]=i-1;
			Prime[++cnt]=i;
		}
		for(int j=1;j<=cnt && 1LL*i*Prime[j]<=MAXP-5;j++){
			isPrime[i*Prime[j]]=1;
			phi[i*Prime[j]]=phi[i]*(i%Prime[j]==0 ? Prime[j] : Prime[j]-1);
			if(i%Prime[j]==0) break;
		}
	}
	
	return ;
}
*/

int getPhi(int n)
{
	int ans=n,sq=sqrt(n);
	for(int i=2;i<=sq;i++){
		if(n%i==0) ans=ans/i*(i-1);
		while(n%i==0) n/=i;
		sq=sqrt(n);
	}
	if(n>1) ans=ans/n*(n-1);
	return ans;
}

int flag;
int Fpow(int b,int p,int mod)
{
	flag=0;
	int p1=b%sq,p2=b/sq;
	long long ans;
	ans=pw[p][p1]*pw1[p][p2];
	if(ans>=mod) flag=1,ans%=mod;
	flag=max(flag,max(pd[p][p1],pd1[p][p2]));
	return ans;
}

int flag1;
int solve(int ii,int p,int mod)
{
	if(p>b[ii]) return a[ii]%mod+(a[ii]>=mod)*mod;
	if(mod==1 || c==1){
		flag1=1;
		return 1;
	}
	
	int lstPow,nwPow,maxR=min(p+4,b[ii]);
	if(p+4>b[ii]) lstPow=a[ii];
	else lstPow=1;
	for(int i=maxR;i>=p;i--){
		nwPow=Fpow(lstPow,p,mod);
		lstPow=nwPow;
		if(flag) return Fpow(solve(ii,p+1,phi[mod]),p,mod)+mod;
	}
	return lstPow;
}

signed main()
{
	n=_r(),m=_r(),xp=_r(),c=_r();
	for(int i=1;i<=n;i++) a[i]=_r();
	//getPrime();
	int ppp=xp;
	while(1){
		phi[ppp]=getPhi(ppp);
		if(ppp==1) break;
		ppp=phi[ppp];
	}
	T.build(1,1,n);
	memset(B.fa,-1,sizeof(B.fa));
	sq=2*sqrt(2*xp);
	int xp1=xp,cnt1=1;
	while(1){
		pw[cnt1][0]=pw1[cnt1][0]=1;
		int flag114=1;
		for(int i=1;i<=sq;i++){
			pw[cnt1][i]=pw[cnt1][i-1]*c;
			if(pw[cnt1][i]>=xp1) pd[cnt1][i]=1,pw[cnt1][i]%=xp1;
			pd[cnt1][i]=max(pd[cnt1][i],pd[cnt1][i-1]);
		}
		pw1[cnt1][1]=pw[cnt1][sq];
		pd1[cnt1][1]=pd[cnt1][sq];
		for(int i=2;i<=sq;i++){
			pw1[cnt1][i]=pw1[cnt1][i-1]*pw[cnt1][sq];
			if(pw1[cnt1][i]>=xp1) pd1[cnt1][i]=1,pw1[cnt1][i]%=xp1;
			pd1[cnt1][i]=max(pd1[cnt1][i],pd1[cnt1][i-1]);
		}
		if(xp1==1) break;
		xp1=phi[xp1],cnt1++;
	}
	
	for(int i=1;i<=m;i++){
		opt=_r(),l=_r(),r=_r();
		if(opt==0){
			int pp=l;
			while(pp<=r){
				if(B.get(pp)==pp){
					b[pp]++;
					flag1=0;
					T.change(1,pp,Fpow(solve(pp,2,phi[xp]),1,xp));
					if(flag1) B.merge(pp,pp+1),pp=B.get(pp);
					else pp=pp+1;
				}
				else pp=B.get(pp);
			}
		}
		else _w(T.ask(1,l,r),'\n');
	}
	return 0;
}
```
