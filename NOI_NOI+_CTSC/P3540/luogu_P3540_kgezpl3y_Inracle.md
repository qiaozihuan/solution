好题啊！

约定：下面记输入为 $p_1,p_2,...,p_{\frac{n(n-1)}{2}}$，答案为 $a_1,a_2,...,a_n$，均**从小到大**排序。

### Step 1

先判掉 $n=2$ 的情况。

然后现在 $n \ge 3$。显然有 $p_1 = a_1 + a_2 , p_2 = a_1 + a_3$。

那么我们只要知道 $a_2 + a_3$ 是 $p$ 里面的哪个值，就能算出 $a_1,a_2,a_3$ 了。

又因为 $a_2 + a_3$ 只可能大于等于 $a_1 + a_i$，所以 $a_2 + a_3$ 一定在 $p_3 \sim p_n$ 里。

考虑直接枚举这 $n-2$ 个数分别作为 $a_2 + a_3$（注意不要重复枚举同一个值）。

现在我们就算出来了 $a_1,a_2,a_3$。然后的话……

### Step 2

不知道为什么能想到，但我们先证明一个东西：

> **确定 $a_1,a_2,...,a_i$ 后，一定能推出唯一的 $a_{i+1}$，或者判断无解。**

发现把 $a_1,a_2,...,a_i$ 的两两之和从 $p$ 中去掉后，剩下的值里只有

- 两个大于 $a_i$ 的数之和
- 一个小于等于 $a_i$ 的数与一个大于 $a_i$ 的数之和

两种可能，因此，**剩下的值里的最小值一定是 $a_1+a_{i+1}$**，这样就推出来了 $a_{i+1}$。

然后再把 $a_1,a_2,...,a_i$ 与 $a_{i+1}$ 的和从 $p$ 中去掉，如果没有就说明无解。

这样推下去，就可以得到整个 $a$。

### Step 3

上面这个求 $a$ 的过程该怎么优秀地实现呢？

先填入由 Step 1 的枚举算出的 $a_1$（虽然已经算出来了 $a_2$ 和 $a_3$，但是并没有什么必要最开始就填）。

然后每次填入当前的 $a_i$，$a_i$ 的值就是当前 $p$ 数组中剩下的最小值减去 $a_1$ 的值。

如果出现了 $a_{i-1} \ge a_i$ 或 $a_i \le 0$ 的情况就无解。然后在 $p$ 里面删掉新出现的两两之和的值，如果找不到也无解。

因为有 $p_i \le 10^8$ 的限制，而且 $\max \frac{n(n-1)}{2} = 44850 \le 65535$，所以可以直接开一个大小为 $10^8$ 的 `unsigned short` 数组当桶（我懒得去重了）。$p$ 数组中剩下的最小值会越来越大，那么用一个指针移动来维护当前剩下的最小值即可。

这样的话，对于一个 $a_1$，求出 $a$ 数组的值或者判断无解的时间复杂度是 $O(n^2)$ 的。

因为有 $n$ 种可能，所以总时间复杂度是 $O(n^3)$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db double
#define ldb long double
#define Pii pair<int,int>
#define fi first
#define se second
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

using namespace std;
const int N=3e2+10;
const int M=1e8+10;
const int rp=1e6+10;

int n,m,ans,p[N*N],b[N]; unsigned short t[M];
vector<int> vt[N];//存答案
char buf[rp],*p1=buf,*p2=buf;

inline int read()
{
	int x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline char read_ch()
{
	char c=0;
	while((!isalpha(c))&&(!isdigit(c))) c=gc();
	return c;
}

inline int add(int x,int v)//判断 a_x = v 是否非法
{
	if(v<1||v<=b[x-1]) return 1; b[x]=v;
	for(int i=1;i<x;++i)
		if(b[x]+b[i]>=M||(!t[b[x]+b[i]])) return 1;//没有就爆了
		else --t[b[x]+b[i]];//在桶里面删掉这个和
	return 0;
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin>>n; m=n*(n-1)/2;
	for(int i=1;i<=m;++i) cin>>p[i];
	if(n==1) return 1;
	if(n==2)//判之
	{
		cout<<(p[1]-1)/2<<"\n";
		for(int i=1;i<=(p[1]-1)/2;++i)
			cout<<i<<" "<<p[1]-i<<"\n";
		return 0;
	}
	sort(p+1,p+m+1);
	for(int i=3;i<=n;++i)
	{
		if((p[i]==p[i+1]&&i<n)||((p[1]+p[2]+p[i])&1)) continue;//分别是 去重 和 算出来 a_1 不是整数
		for(int j=1;j<=m;++j) t[p[j]]=0;//初始化桶
		for(int j=1;j<=m;++j) ++t[p[j]];
		if(add(1,(p[1]+p[2]+p[i])/2-p[i])) continue; int nw=1;
		for(int j=2;j<=n;++j)
		{
			while(nw<=m&&(!t[p[nw]])) ++nw;//找到目前剩下的最小和
			if(add(j,p[nw]-b[1])) break;//尝试把新的 a_i 加进去
			if(j==n)//加完了！
			{
				++ans;
				for(int j=1;j<=n;++j) vt[ans].push_back(b[j]);
			}
		}
	}
	cout<<ans<<"\n";
	for(int i=1;i<=ans;++i)
	{
		for(auto a:vt[i]) cout<<a<<" ";
		cout<<"\n";
	}
	return 0;
}
```
:::
