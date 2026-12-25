难绷，怎么没有和我一样的分治 NTT。

[Link](https://www.luogu.com.cn/problem/P6694)

## 题目大意

给定一个包含 $n$ 个点的圆，每个点有点权 $a_i$，点之间可以连边形成图，不能有自环重边，求所有满足边除了在端点外不相交的图的期望权值和。

其中一个图的权值为所有 $(u,v)\in E$，$a_u\times a_v$ 的和。

对 $998244353$ 取模。

$2\leq n \leq 10^5$，$0\leq a_i \leq 10^6$。

## 题目分析

首先期望可以变成计数除以总方案数，假设大小为 $i$ 的时候方案数为 $f_i$，考虑知道了方案数能否能直接得到权值和，我们枚举点对来计算贡献。

式子即为 $\frac{1}{4f_n}\sum\limits_{i=1}^n \sum\limits_{j=i+1}^n a_i a_j f_{j-i+1}f_{n-(j-i)+1}$。

其中 $\frac{f_{j-i+1}f_{n-(j-i)+1}}{4}$ 其实就是点对的贡献，因为我们连了一条边之后由于不交，所以会把原问题划分成两部分，然后这两部分的是独立的，且可以视作大小为 $x$ 的圆，即便其只是圆上一部分。

然后由于我们钦定了这条边要选，所以要 $\times \frac{1}{2}$，原因是这条边在对应环上是相邻两点之间的边，选不选不影响其他点，所以强制选的方案数恰好就是一半。

注意这里是包含了两个端点的，我写的时候没有注意到，因为你端点即便强定连了一条边之后还是可以继续连的。

令 $g_i = f_{i+1}f_{n-i+1}$，那么上述就可以改写一下，顺带改变一下求和顺序的得到。

$\sum\limits_{j=1}^na_j \sum\limits_{i=1}^{j-1}a_ig_{j-i}$，常数被我省掉了，这个东西显然是可以对后面项卷积算的。

所以我们现在要做的只剩下算 $f$，考虑利用之前的性质，枚举当前 $1$ 号点的连边，情况，那么有。

$f_n = f_{n-1}+\frac{1}{2}\sum\limits_{i=2}^nf_if_{n-i+1}$，表示 $i$ 号点无连边，或者枚举连到了哪里，然后由于一边包含了分割点，另一边没包含所以系数是 $\frac{1}{2}$，把包含 $f_n$ 的拿出来移项得到 $f_n = 2f_{n-1}+\sum\limits_{i=2}^{n-1}f_if_{n-i+1}$。

别的题解到这里还在往下推，但是你看后面那一项很明显就是一个自卷积的形式，所以我们考虑分治 NTT。

具体的，我们先令 $g_i = f_{i+1}$，让后面的式子变的更阳间一点 $g_n = 2g_{n-1}+\sum\limits_{i=1}^n g_ig_{n-i}$，然后分治算，假设当前分治区间为 $[l,r]$，中心为 $mid$，先算 $[l,mid]$，然后用新增的 $g_{[l,mid]}$ 去更新 $g_{[mid+1,r]}$，然后注意不能算重，不能拿两边都是新增的情况去更新。

## Code


```cpp
#include <iostream>
#include <algorithm>
#include <cstdio>
#include <cstring>
#include <cmath>
#include <queue>
#include <vector>
#define int long long
using namespace std;
int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N = 4e5+5;
const int Mod = 998244353;
int G=3,invG = (Mod+1)/G;
int R[N];
int ksm(int x,int y){
	int res = 1;
	while(y){
		if(y&1){
			res = res*x%Mod;
		}
		y>>=1;
		x = x*x%Mod;
	}
	return res;
}
void NTT(int *a,int n,int op){
	for(int i=0;i<n;i++){
		if(R[i]<i){
			swap(a[R[i]],a[i]);
		}
	}
	for(int i=1;i<n;i<<=1){
		int x,y,w,wn,m;
		m = (i<<1);
		wn = ksm(op==1?G:invG,(Mod-1)/m);
		for(int j=0;j<n;j+=m){
			w = 1;
			for(int k=0;k<i;k++){
				x = a[j+k];y = a[j+k+i]*w%Mod;
				a[j+k] = (x+y)%Mod;a[j+k+i] = (x-y+Mod)%Mod;
				w = w*wn%Mod;
			}
		}
	}
	if(op==-1){
		int x = ksm(n,Mod-2);
		for(int i=0;i<n;i++){
			a[i] = a[i]*x%Mod;
		}
	}
}
void add(int &x,int y){
	x+=y;
	x-=(x>=Mod)*Mod;
}
int f[N];
int A[N],B[N],mx;
void init(int len){
	mx = 1;int l = 0;
	while(mx<len){
		mx<<=1;l++;
	}
	for(int i=0;i<mx;i++){
		R[i] = (R[i>>1]>>1)|((i&1)<<(l-1));
	}
}
void mul(int *a,int *b){
	NTT(a,mx,1);NTT(b,mx,1);
	for(int i=0;i<mx;i++){
		a[i] = a[i]*b[i]%Mod;
	}
	NTT(a,mx,-1);
}
void sol(int l,int r){
	if(l==r){
		add(f[l],f[l-1]);
		add(f[r],f[r-1]);
		return;
	}
	int mid = (l+r)/2;
	sol(l,mid);
	init(2*(r-l+1));
	memset(A,0,8*mx);memset(B,0,8*mx);
	for(int i=0;i<mid-l+1;i++){
		A[i] = f[i+l];
	}
	for(int i=1;i<(r-l+1);i++){
		B[i] = f[i];
	}
	mul(A,B);
	for(int i=mid+1;i<=r;i++){
		add(f[i],A[i-l]);
	}
	memset(A,0,8*mx);memset(B,0,8*mx);
	for(int i=0;i<mid-l+1;i++){
		A[i] = f[i+l];
	}
	for(int i=1;i<min(r-l+1,l);i++){
		B[i] = f[i];
	}
	mul(A,B);
	for(int i=mid+1;i<=r;i++){
		add(f[i],A[i-l]);
	}
	sol(mid+1,r);
}
int n,a[N],g[N];
signed main(){
	n = read();
	for(int i=1;i<=n;i++){
		a[i] = read();
	}
	f[0] = 1;
	sol(1,n-1);
	for(int i=n;i>=1;i--){
		f[i] = f[i-1];
	}
	for(int i=1;i<n;i++){
		g[i] = f[i+1]*f[n-i+1]%Mod;
	}
	memcpy(A,a,sizeof(A));
	init(2*n);
	mul(g,A);
	int res = 0;
	for(int i=1;i<=n;i++){
		add(res,a[i]*g[i]%Mod);
	}
	res = res*ksm(4*f[n]%Mod,Mod-2)%Mod;
	cout<<res<<"\n";
	return 0;
}
```
