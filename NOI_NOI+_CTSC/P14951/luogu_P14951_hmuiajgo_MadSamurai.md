本题只有一个固定测试点 `fule.in`，只需按给定的 57 个 $n$ 依次输出即可，下面给出一个能够轻松通过 `fule.in` 的构造。

首先可以观察到，每个位置 $i$ 输出 $(a_{1,i},a_{2,i},a_{3,i})$ 共 $3n$ 个数，而要求覆盖集合 $[1,3n]$ 也有 $3n$ 个数。因此只要所有输出都在 $[1,3n]$，就必然是 $1,2,\dots,3n$ 每个数出现且仅出现一次。

由 $a_{1,i}+a_{2,i}=a_{3,i}$ 得 $\sum(a_1+a_2+a_3)=2\sum a_3$， 又因为三行合起来是 $1..3n$ 的排列：$\sum(a_1+a_2+a_3)=1+2+\cdots+3n=\frac{3n(3n+1)}2$，所以：

$$
\sum a_3=\frac{3n(3n+1)}4\in\mathbb Z\Rightarrow 4\mid 3n(3n+1).
$$

因 $\gcd(3,4)=1$，等价于 $4\mid n(3n+1)$，枚举 $n\bmod 4$ 可得只有 $n\equiv0,1\pmod4$ 可能有解；因此 `fule.in` 里 $n\equiv2,3\pmod4$ 的 21 组可直接输出 `fule`。

想把 $1..3n$ 划分为 $n$ 个三元组 $(x,y,z)$ 满足 $x+y=z$。令 $x$ 用掉 $1..n$，把 $y,z$ 放到 $[n+1,3n]$。设存在一种配对：对每个 $d\in[1,n]$ 有一对 $(a_d,b_d)$，满足 $b_d-a_d=d$，且所有 $a_d,b_d$ 正好是 $1..2n$ 的一个排列。这就是**斯科勒姆配对** $^{[1]}$。

:::info[关于斯科勒姆/兰福德配对]
**斯科勒姆配对**（Skolem pairing，也常说斯科勒姆序列/斯科勒姆构造）。英文资料里经常把它和 **兰福德配对**（Langford pairing）放在同一谱系里讨论，尤其会出现 **Langford/Skolem pairings** 这种混用命名：经典兰福德配对的间距定义是“两次出现的 $k$ 相隔 $k$ 个位置”（存在条件 $n\equiv0,3\pmod4$），而这里用的是 Nickerson 变体，即斯科勒姆版本（间距少 1，对应差值条件 $b_d-a_d=d$，存在条件 $n\equiv0,1\pmod4$）。为了不混淆，这里统一用**斯科勒姆配对**指代 $b_d-a_d=d$ 这种配对。参考文献的 PDF 原始论文见文末 $^{[1]}$。由于没有找到研究这个方向的中文公开论文，故只能采用英文论文，注意阅读该论文对于英文水平要求较高。
:::

然后直接映射 $a_1[d]=d,\quad a_2[d]=n+a_d,\quad a_3[d]=n+b_d$。此时 $a_1[d]+a_2[d]=d+(n+a_d)=n+(a_d+d)=n+b_d=a_3[d]$，并且 $a_1$ 覆盖 $1..n$，$a_2,a_3$ 覆盖 $n+1..3n$ 各一次，满足题意。

斯科勒姆配对存在当且仅当 $n\equiv0,1\pmod4$。下面照搬给出论文中提供的显式构造。

当 $n=4k$ 时，生成以下对 $(a,b)$：

$$
(4k+r,8k-r)\ (r=0..2k-1),
$$
$$
(2k+1,6k),\ (2k,4k-1),
$$
$$
(r,4k-1-r)\ (r=1..k-1),
$$
$$
(k,k+1),
$$
$$
(k+2+r,3k-1-r)\ (r=0..k-3).
$$

当 $n=4k+1$ 时，生成以下对 $(a,b)$：

$$
(4k+2+r,8k+2-r)\ (r=0..2k-1),
$$
$$
(2k+1,6k+2),\ (2k+2,4k+1),
$$
$$
(r,4k+1-r)\ (r=1..k),
$$
$$
(k+1,k+2),
$$
$$
(k+2+r,3k+1-r)\ (r=1..k-2).
$$

上面公式在很小的 $k$ 会退化，实际写代码的时候直接特判即可：$n=1$ 用 $(1,2)$；$n=4$ 用 $(7,8),(3,5),(1,4),(2,6)$；$n=5$ 用 $(8,9),(3,5),(1,4),(6,10),(2,7)$。

参考文献：

[[1] Assarpour, A., Bar-Noy, A., & Liu, O. (2015). Counting the Number of Langford Skolem Pairings. ArXiv, abs/1507.00315.](https://arxiv.org/pdf/1507.00315v3)

下面的代码是查阅资料的结果，只能作为研究参考，没有多少赛时价值，但是可以做到在 30ms 之内通过测试。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
const int INF=0x3f3f3f3f;
static inline int gcd_int(int a,int b){while(b){int t=a%b;a=b;b=t;}return a;}
static inline ll lcm_ll(ll a,ll b){return a/gcd_int((int)(a%b), (int)b)*b;}
const int MAXN=32769;
int a2[MAXN+5],a3[MAXN+5];
static inline void ap(int a,int b,int n){
	int d=b-a;
	if(d<=0||d>n)return;
	a2[d]=n+a;
	a3[d]=n+b;
}
static int build(int n){
	if(!(n%4==0||n%4==1))return 0;
	for(int i=1;i<=n;i++)a2[i]=a3[i]=0;
	if(n==1){ap(1,2,n);return 1;}
	if(n==4){
		ap(7,8,n);ap(3,5,n);ap(1,4,n);ap(2,6,n);
		return 1;
	}
	if(n==5){
		ap(8,9,n);ap(3,5,n);ap(1,4,n);ap(6,10,n);ap(2,7,n);
		return 1;
	}
	if(n%4==0){
		int k=n/4;
		for(int r=0;r<=2*k-1;r++)ap(4*k+r,8*k-r,n);
		ap(2*k+1,6*k,n);
		ap(2*k,4*k-1,n);
		for(int r=1;r<=k-1;r++)ap(r,4*k-1-r,n);
		ap(k,k+1,n);
		for(int r=0;r<=k-3;r++)ap(k+2+r,3*k-1-r,n);
	}else{
		int k=(n-1)/4;
		for(int r=0;r<=2*k-1;r++)ap(4*k+2+r,8*k+2-r,n);
		ap(2*k+1,6*k+2,n);
		ap(2*k+2,4*k+1,n);
		for(int r=1;r<=k;r++)ap(r,4*k+1-r,n);
		ap(k+1,k+2,n);
		for(int r=1;r<=k-2;r++)ap(k+2+r,3*k+1-r,n);
	}
	for(int d=1;d<=n;d++)if(!a2[d]||!a3[d])return 0;
	return 1;
}
static const int ns[57]={
	1,2,3,4,5,7,8,9,10,11,15,16,17,31,32,33,63,64,65,99,100,101,127,128,129,
	255,256,257,511,512,513,999,1000,1001,1023,1024,1025,2007,1105,2047,2048,
	2049,4095,4096,4097,8191,8192,8193,9999,10000,10001,16383,16384,16385,32767,
	32768,32769
};
int main(){
	for(int t=0;t<57;t++){
		int n=ns[t];
		if(!build(n)){
			puts("fule");
			continue;
		}
		for(int i=1;i<=n;i++)printf(i==n?"%d\n":"%d ",i);
		for(int i=1;i<=n;i++)printf(i==n?"%d\n":"%d ",a2[i]);
		for(int i=1;i<=n;i++)printf(i==n?"%d\n":"%d ",a3[i]);
	}
	return 0;
}
```
