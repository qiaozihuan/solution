2023.11.7 upd：有一处手误。

不是大模拟，胜似大模拟。
#### 【题目描述】
给定一个正整数序列 $a_1,a_2,\cdots,a_n$ ，求

$$\sum_{i=1}^{n}\sum_{j=i}^{n}(j-i+1)\min(a_i,a_{i+1},\cdots,a_j)\max(a_i,a_{i+1},\cdots,a_j)$$

$1 \le n \leq 5\times 10^5$，$1 \le a_i \le 10^8$。

#### 【题目做法】
看到形如 $\sum_{l}\sum_{r}f(l,r)$ 很容易想到分治。

分治区间 $[l,r]$ 时，我们只需要考虑 $L\in [l,mid],R\in (mid,R]$ 的所有区间 $[L,R]$ 对答案的贡献。而 $[L,R]$ 是由左半部分后缀拼接右半部分前缀得到的。

我们**固定左端点** $L$，考虑所有 $R$ 对答案的贡献。

我们考虑最大值，最小值出现的位置，可以分为以下四种：

- A. 最大值在左半区间，最小值在左半区间

- B. 最大值在左半区间，最小值在右半区间

- C. 最大值在右半区间，最小值在左半区间

- D. 最大值在右半区间，最小值在右半区间

记录 $s_{i,0}=\min_{i\le j\le mid}a_j,s_{i,1}=\max_{i\le j\le mid}a_j$。即左半部分的后缀最小和最大值。而任意要统计的区间都需要经过这些。

我们考虑 $[L,mid]$ 的最小值管辖到 $x$，最大值管辖到 $y$，即满足以下柿子的最大的 $x,y$。 
$$\min_{mid<j<x} a_j\ge s_{L,0},\max_{mid<j<y} a_j\le s_{L,1}$$


容易发现：

- 第一种情况是 $R\leq\min(x,y)$。

- 第二种情况是 $x<R\le y$。

- 第三种情况是 $y<R\le x$。

- 第四种情况是 $R>\max(x,y)$。


而分治能优化的点，就是不用一个个的统计。可以一起统计答案。对于这四种情况一个个讨论就好了。下面记 $lmn=s_{L,0},lmx=s_{L,1}$，记录 $g_{i,0}=\min_{mid<j\leq i}a_j,g_{i,1}=\max_{mid<j\le i}a_j$。

第一种情况：

$$\sum_{R=mid+1}^{\min(x,y)} (R-L+1)\times lmn\times lmx$$

可以等差数列快速求。

第二种和第三种类似，这里只写第二种了。

$$\sum_{R=x+1}^{y} (R-L+1)\times g_{R,1}\times lmx$$

不是很好求，可以换一种形式，提取出来 $mid-L+1$ 的常量，剩下部分可以支持任意 $L$ 快速求解。


$$\sum_{R=x+1}^{y} ((mid-L+1)+(R-mid))\times g_{R,1}\times lmx$$

分治中，常常要关注中点 $mid$ 的作用，分离常数项也是很重要的技巧。显然我们可以用前缀和优化快速求解：

$$\left (  \sum_{R=x+1}^{y} (R-mid)\times g_{R,1}+(mid-L+1)\times\sum_{R=x+1}^y g_{R,1}\right ) $$

第三种同理，这里略过，请读者自行推导。

第四种情况：

$$\sum_{R=\max(x,y)+1}^{r} g_{R,0}\times g_{R,1}\times(R-L+1)$$

类似的，拆成：

$$\left (  \sum_{R=\max(x,y)+1}^{r} (R-mid)\times g_{R,0}\times g_{R,1}+(mid-L+1)\times g_{R,0}\times  g_{R,1}\right ) $$

同样可以用前缀和优化。

因此，我们只需要维护以下 $10$ 个值。

左半部分后缀最大最小值 $s_{i,0/1}$；

右半部分前缀最大最小值 $g_{i,0/1}$；

右半部分 $g_{i,0/1}$ 的前缀和；

右半部分 $(g_{i,0}\times g_{i,1}) $ 的前缀和；

右半部分 $g_{i,0}\times (i-mid)$ 的前缀和；

右半部分 $g_{i,1}\times (i-mid)$ 的前缀和。

#### 【参考代码】
```cpp
// Problem: P6406 [COCI2014-2015#2] Norma
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P6406
// Memory Limit: 64 MB
// Time Limit: 2000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
#define ll long long
#define pb push_back
#define pii pair<int,int>
#define F(i,a,b) for(int i=a;i<=(b);i++)
#define dF(i,a,b) for(int i=a;i>=(b);i--)
#define HH printf("\n")
using namespace std;
int read(){
	int x=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x*f;
}
const int mod=1e9,maxn=500005;
const int inf=2e8;
int n;
ll pre[maxn][8],suf[maxn][2],a[maxn],ans=0;
void add(ll &x,ll y){
	if(y>=mod) y%=mod;
	x+=y,x%=mod;
	if(x<0) x+=mod;
}
void mul(ll &x,ll y){
	if(y>=mod) y%=mod;
	x*=y,x%=mod;
	if(x<0) x+=mod;
}
ll sum(int l,int r){
	return 1ll*(l+r)*(r-l+1)/2;
}
ll calc(int l,int r,int i,int x){
	int mid=(l+r)>>1;
	ll tot=pre[r][3]-pre[x][3];
	ll T=pre[r][2]-pre[x][2];
	if(tot<0) tot+=mod;
	if(T<0) T+=mod;
	mul(T,mid-i+1);
	if(T>=mod) T%=mod;
	add(T,tot);
	if(T>=mod) T-=mod;
	return T;
}
void solve(int l,int r){
	if(l==r) return add(ans,1ll*a[l]*a[l]),void();
	int mid=(l+r)>>1;
	pre[mid][0]=suf[mid+1][0]=inf;
	pre[mid][1]=suf[mid+1][1]=0;
	dF(i,mid,l) suf[i][0]=min(suf[i+1][0],a[i]);
	dF(i,mid,l) suf[i][1]=max(suf[i+1][1],a[i]);
	F(i,mid+1,r) pre[i][0]=min(pre[i-1][0],a[i]);
	F(i,mid+1,r) pre[i][1]=max(pre[i-1][1],a[i]);
	pre[mid][2]=pre[mid][3]=pre[mid][4]=pre[mid][5]=pre[mid][6]=pre[mid][7]=0;
	F(i,mid+1,r){
		ll x=pre[i][0]*pre[i][1];
		F(j,2,7) pre[i][j]=pre[i-1][j];
		add(pre[i][2],x);
		add(pre[i][3],x*(i-mid));
		add(pre[i][4],pre[i][0]*(i-mid));
		add(pre[i][5],pre[i][0]);
		add(pre[i][6],pre[i][1]*(i-mid));
		add(pre[i][7],pre[i][1]);
	}
	int x=mid,y=mid;
	dF(i,mid,l){
		ll mnl=suf[i][0],mxl=suf[i][1];
		for(;x+1<=r&&pre[x+1][0]>=mnl;x++);
		for(;y+1<=r&&pre[y+1][1]<=mxl;y++);
		if(x<=y){
			ans+=calc(l,r,i,y);
			ll len=sum(mid-i+2,x-i+1)%mod;
			mul(len,mnl),mul(len,mxl);
			add(ans,len);
			ll tot=(mid-i+1);
			mul(tot,pre[y][5]-pre[x][5]);
			add(tot,pre[y][4]-pre[x][4]);
			mul(tot,mxl);
			add(ans,tot);
		}
		else{
			ans+=calc(l,r,i,x);
			ll len=sum(mid-i+2,y-i+1)%mod;
			mul(len,mnl),mul(len,mxl);
			add(ans,len);
			ll tot=(mid-i+1);
			mul(tot,pre[x][7]-pre[y][7]);
			add(tot,pre[x][6]-pre[y][6]);
			mul(tot,mnl);
			add(ans,tot);
		}
	}
	solve(l,mid),solve(mid+1,r);
}
signed main(){
	n=read();
	F(i,1,n) a[i]=read();
	solve(1,n);
	printf("%lld",ans);
}
```
