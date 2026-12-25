### 题目大意

有一个 $0\sim 2^n-1$ 的排列 $a$，定义它的一个子串 $a_l,a_{l+1},\ldots,a_r$ 是好的，当且仅当在**恰好**交换**一对** $a$ 中的两个元素后能使 $\bigoplus\limits_{i=l}^r a_i = 2^n-1$（$\oplus$ 表示异或运算）。求出 $a$ 有多少子串是好的。

### 思路

对于子串 $a_l,a_{l+1},\ldots,a_r$，设其异或和为 $s = \bigoplus\limits_{i=l}^r a_i$。假设这个子串是好的，当且仅当存在 $x\in[l,r],y\notin[l,r]$，使得 $s\oplus a_x\oplus a_y = 2^n-1$。

发现不太好算，于是考虑**正难则反**。因为子串一共有 $\dfrac{2^n(2^n+1)}{2}$ 个，若我们能统计出不好的子串有多少个，减一下就能得到答案。

下面考虑如何统计不好的子串。根据上面的充要条件，不好的子串应满足以下条件：$\forall x\in[l,r]$，满足 $s\oplus a_x\oplus a_y = 2^n-1$ 的 $y$ 一定在区间 $[l,r]$ 内。因为 $s\oplus a_x$ 一定小于 $2^n-1$，且 $y$ 不在区间 $[l,r]$ 外，则其一定在区间内。

于是，不好的子串一定由若干对满足 $a_x\oplus a_y= s\oplus (2^n-1)$ 的 $x,y$ 构成。我们分类讨论：

- 假设 $s = 2^n - 1$，则有 $a_x = a_y$，那么这个子串本身满足异或和等于 $2^n-1$，我们交换其中任意两个元素即可。所以这个子串是好的，我们不统计；

- 则 $s\neq 2^n - 1$，则子串的长度 $r-l+1$ 一定是偶数（由若干对 $a_x,a_y$ 构成）。继续讨论：
  
- 若区间长度 $r-l+1$ 不是 $4$ 的倍数，则有 $s$ 为奇数对 $a_x,a_y$ 的异或和，即 $s = \bigoplus\limits[s\oplus (2^n-1)] = s\oplus (2^n-1)$，则 $2^n - 1 = 0$，舍去；
  
- 于是区间长度 $r-l+1$ 一定是 $4$ 的倍数，同上，$s$ 是偶数对 $a_x,a_y$ 的异或和，即 $s = \bigoplus\limits[s\oplus (2^n-1)] = 0$。

综上，$a_l,a_{l+1},\ldots,a_r$ 的长度一定是 $4$ 的倍数，且其中有偶数对 $a_x,a_y$（$a_x\oplus a_y = 2^n-1$）。于是，我们就是要统计有多少个长度为 $4$ 的倍数的区间中恰好能分成若干组异或和是 $2^n-1$ 的数对。

要统计这样的子串数量，我们不妨对于所有的 $a_x$，把它和对应的 $a_y$ 赋一个相同的权值，然后计算权值的前缀异或和 $pre$，假设一个子串 $a_l,a_{l+1},\ldots,a_r$ 满足 $pre_{l-1} = pre_r$，则这个子串能被分成若干对 $a_x,a_y$。于是我们对下标模 $4$ 的值分开统计即可。为了避免可能的权值间的影响，权值可以采用随机数。

值得注意的是 $n=1$ 时，没有长度为 $4$ 的倍数的子串，此时 $a=[0,1]$ 或 $a=[1,0]$，答案都是 $2$，特判即可。

### 代码

```cpp
#include<iostream>
#include<cstdio>
#include<ctime>
#include<cstdlib>
#include<map>
#define maxn 1050005
#define ll long long
#define int long long
using namespace std;
int n,a[maxn],rev[maxn]; ll res,sum,ans=0LL,pre[maxn]; map<ll,int> f[5];
signed main(){
	srand(time(0)); scanf("%lld",&n); n=(1<<n); for(int i=1;i<=n;i++) scanf("%lld",&a[i]),rev[a[i]]=i;
	sum=1LL*(n+1)*n/2; if(n==2){printf("%lld",sum-1); return 0;} // 计算总子串个数并特判
	for(int i=1;i<=n;i++) if(!pre[i]) pre[i]=res=1LL*rand()*rand(),pre[rev[(n-1)^a[i]]]=res; // 赋随机权值
	for(int i=1;i<=n;i++) pre[i]^=pre[i-1]; f[0][0]=1; // f[i][j] 统计下标 %4 为 i 的位置的前缀异或和为 i 的个数
	for(int i=1;i<=n;i++){if(f[i%4][pre[i]]) ans+=f[i%4][pre[i]]; f[i%4][pre[i]]++;}
	printf("%lld",sum-ans);
	return 0;
}
```
