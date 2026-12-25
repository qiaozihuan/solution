# P7482 不条理狂诗曲 题解

------------

[题目传送门](https://www.luogu.com.cn/problem/P7482)。

### 声明：

本题解是对[这篇题解](https://www.luogu.com.cn/article/9qe8j83t)的补充，思路和做法完全一样，代码也差不多。

~~所以都不要来说我抄别人题解来发题解，只是补充说明而已。~~

当然，已经看懂那篇题解的大佬们可以跳过本题解了。

至少本蒟蒻刚开始是没怎么看懂的，所以这里解释有点长便于理解，请耐心阅读。

由于是补充，所以在本题解中会引用那篇题解的话，建议读者二者一起食用效果最佳。

------------

## 题意

此题题目描述简洁无废话，题意见题目描述。

------------

## 解法

### 1.

首先，因为是区间操作，而且区间可合并，考虑分治。

> 然后接下来需要考虑跨过 $l\leq md,r>md$ 的 $f(l,r)$ 贡献。

这句话意思是，对于区间 $[l,r]$，令 $md=\large\left\lfloor\frac{l+r}{2}\right\rfloor$，我们可以将其子区间分为三类：

1. 左端点和右端点都在 $[l,md]$ 上；
2. 左端点和右端点都在 $[md+1,r]$ 上；
3. 左端点在 $[l,md]$ 上，右端点在 $[md+1,r]$ 上。

对于前两种，直接递归到左区间和右区间计算即可，所以下面讨论第三种。

------------

### 2.

> 先左边做一遍 `dp`，右边做一遍 `dp`，设 $f_l(i),g_l(i),f_r(i),g_r(i)$ 表示从 $md/md+1$ `dp` 到 $i$，$md/md+1$ 选或不选的最大和。

这句话意思是，设 $f_l(i),g_l(i),f_r(i),g_r(i)$。

- $f_l(i)$ 表示从 $md$ 往左 `dp` 到 $i$ 的最大和，**其中 $md$ 可以选（非强制选）**。

- $g_l(i)$ 表示从 $md$ 往左 `dp` 到 $i$ 的最大和，**其中 $md$ 强制不能选**。

- $f_r(i)$ 表示从 $md+1$ 往右 `dp` 到 $i$ 的最大和，**其中 $md+1$ 可以选（非强制选）**。

- $g_r(i)$ 表示从 $md+1$ 往右 `dp` 到 $i$ 的最大和，**其中 $md+1$ 强制不能选**。

这四个应该都会求吧，不会求的看其他题解，这里不做展开。

------------

### 3.

易得：

> 答案 $f(a,b)$ 就是 $\max(f_l(a)+g_r(b),g_l(a)+f_r(b))$。

不做解释，不懂的画图理解。

> 考虑决策，若 $f_l(a)+g_r(b)<g_l(a)+f_r(b)$ 则有 $f_r(b)-g_r(b)>f_l(a)-g_l(a)$。

意思是，如果在 $\max$ 运算中取了后者，则满足上述移项后式子。

------------

### 4.

然后由于接下来不好操作，考虑拆开贡献。

> 然后直接左边按照 $f_l(a)-g_l(b)$ 排序，就能找到决策点。

这里应该是那篇题解作者笔误（？），应该是按照 $f_l(a)-g_l(a)$ 排序，不过无所谓，感性理解就行。

意思是，以 $f_l(a)-g_l(a)$ 为权值，从小到大排序。

然后对于每一个 $b$（也就是枚举 $b$），在排序后的数组中二分查找最后一个比 $f_r(b)-g_r(b)$ 小的 $f_l(a)-g_l(a)$ 的位置，假设记为 $k$。

接下来就找到一共有多少对 $a,b$ 满足 $f_r(b)-g_r(b)>f_l(a)-g_l(a)$（即 $k$ 对）。

那么就知道了原来的 $\max(f_l(a)+g_r(b),g_l(a)+f_r(b))$ 中取后者的个数（即 $k$）；

也就是知道了 $g_l(a)+f_r(b)$ 对于答案的贡献次数（即 $k$）。

由于是枚举的 $b$，则答案加上 $f_r(b)\times k+\sum_{i=1}^{k}g_l(i)$。

其中 $\sum$ 部分可以考虑使用前缀和与后缀和预处理出来，也就是原文的：

> 然后维护一下 $f_l(x)$ 的前缀和和 $g_l(x)$ 的后缀和即可。

最后别忘记取模。

------------

### 5.

对于 $\max(f_l(a)+g_r(b),g_l(a)+f_r(b))$ 中取前者的情况，同理可得，不做展开解释。

详见代码：

------------

## AC 代码

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
#define int long long
int in()
{
	int k=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')
	{
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
	return k*f;
}
void out(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x<10)putchar(x+'0');
	else out(x/10),putchar(x%10+'0');
}
const int N=1e5+10,mod=1e9+7;
int ans=0;
int a[N],fl[N],fr[N],gl[N],gr[N],sf[N],sg[N];
struct nod
{
	int f,g;
	bool operator<(nod a)const
	{
		return f-g<a.f-a.g; // 以 fl[x]-gl[x] 为权值从小到大排序
	}
}F[N];
void solve(int l,int r)
{
	int mid=(l+r)>>1;
	if(l==r)
	{
		ans=(ans+a[l])%mod; // 就一个点，直接返回
		return;
	}
	else solve(l,mid),solve(mid+1,r); // 先递归
	fl[mid+1]=0,fl[mid]=a[mid];
	for(int i=mid-1;i>=l;i--)fl[i]=max(fl[i+1],fl[i+2]+a[i]); // 计算 fl
	gl[mid]=0,gl[mid-1]=a[mid-1];
	for(int i=mid-2;i>=l;i--)gl[i]=max(gl[i+1],gl[i+2]+a[i]);// 计算 gl
	fr[mid]=0,fr[mid+1]=a[mid+1];
	for(int i=mid+2;i<=r;i++)fr[i]=max(fr[i-1],fr[i-2]+a[i]);// 计算 fr
	gr[mid+1]=0,gr[mid+2]=a[mid+2];
	for(int i=mid+3;i<=r;i++)gr[i]=max(gr[i-1],gr[i-2]+a[i]); // 计算 gr
	int s=0;
	for(int i=l;i<=mid;i++)F[++s]=(nod){fl[i],gl[i]};
	sort(F+1,F+s+1); // 排序
	for(int i=1;i<=s;i++)sf[i]=sf[i-1]+F[i].f,sg[i]=sg[i-1]+F[i].g; // 前后缀和预处理
	for(int i=mid+1;i<=r;i++)
	{
		int k=lower_bound(F+1,F+s+1,(nod){fr[i],gr[i]})-F-1; // 二分查找位置 k
		ans=(ans+(sf[s]-sf[k])+gr[i]%mod*(s-k))%mod; // 计算 max 中取前者对答案的贡献
		ans=(ans+sg[k]+fr[i]%mod*k)%mod; // 计算 max 中取后者对答案的贡献
	}
}
signed main()
{
	int n=in();
	for(int i=1;i<=n;i++)a[i]=in();
	solve(1,n);
	out(ans),putchar('\n');
	return 0;
}
```

~~说句闲话：研究珂学的最好方法是：~~

~~看了我的题解，并且 A 了这道题。~~

~~祝你们成功（滑稽 (ಡωಡ)~~

------------

## 后记

1. 先膜拜 [Leap_Frog](https://www.luogu.com.cn/user/44805) 大佬 %%% sto orz，因为 ta 的题解使我受益匪浅。
2. 本题解如有解释错误，欢迎提出修改；如有解释不清，欢迎提问。
3. 注意：

> 十年 oi 一场空，不开 long long 见祖宗！
4. 给个关注呗，给个赞呗，帮忙顶到前排呗 QWQ
