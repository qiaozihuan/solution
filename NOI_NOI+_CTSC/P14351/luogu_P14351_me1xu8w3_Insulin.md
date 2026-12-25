:::info[题目基本信息]
**省选/NOI-**

**考察：分治、动态规划、决策单调性优化、随机化。**
:::
不妨把每种矿石看作一个匹配。

首先考虑用 $2n$ 次操作求出所有左部点和右部点。发现操作次数差不多是 $1.5n\log n$，考虑整体二分。

进入一个操作区间时，设左部点集合为 $A$ 右部点集合为 $B$。考虑将一半的 $A$ 插进机器里，然后依次插入 $B$ 中元素按照插入后返回值是否变化判断出这一半对应的 $B$。然后删掉机器中的元素，左右递归，这样是 $3n\log n$ 的。

但我们分类讨论后发现操作 $B$ 中元素后返回值的异同与其对应哪一半 $A$ 只与先前 $A$ 中的元素是否在机器中（或者可以说与深度的奇偶性）有关。于是在操作完后可以不用删除，就做到了 $2n+1.5n\log n$，但依旧不够。

考虑不一定要分成两等份，对于不同大小的集合可能有其各自的最优划分方案，考虑 dp。

设 $f_i$ 表示大小为 $i$ 的集合分治操作的最小次数，$\displaystyle f_i=\min_{1\le j<i} \{f_j+f_{i-j}+i+j\}$，$opt_i$ 为相应的最优决策点。这个 dp 据有决策单调性，具体可以通过发现后半部分关于 $i,j$ 的价值函数满足四边形不等式和归纳 $f$ 的凸性进行证明。又因为代价是下凸的，可以 $O(n)$ 简单处理。

但是到这一步优化还不够用。发现在依次插入 $B$ 时，会因为某个集合已满而省去剩下的次数。但是发现这个优化受极端情况影响很大，于是考虑先对标号序列 shuffle 一下。

考虑一个结论：对于一个 $n$ 个元素的随机排列，最小的 $j$ 使得 $1\dots i$ 的位置都被其前缀包含的 $j$ 的期望为 $\frac{i(n+1)}{i+1}$。
:::success[证明]
令 $T$ 为最小的包含 $1\dots i$ 的位置。

显然有 $\displaystyle \Pr(T\le k)=\frac{\binom{k}{i}}{\binom{n}{i}}$，容斥一下得 $\displaystyle \Pr(T=k)=\frac{\binom{k-1}{i-1}}{\binom{n}{i}}$。

$$\begin{aligned}\mathbb{E}[T]&=\sum_{k=1}^n k\Pr(T=k)\\&=\frac{1}{\binom{n}{i}}\sum_{k=1}^nk\binom{k-1}{i-1}\\&=\frac{i}{\binom{n}{i}}\sum_{k=1}^n\binom{k}{i}\\&=\frac{i\binom{n+1}{i+1}}{\binom{n}{i}}\\&=\frac{i(n+1)}{i+1}\\\end{aligned}$$
:::

这样 dp 式子变成了 $\displaystyle f_i=\min_{1\le j<i} \{f_j+f_{i-j}+\frac{j(i+1)}{j+1}+j\}$。推推式子容易像上面一样证出凸性，也能 $O(n)$ 实现。

到这里已经差不多能过了，但是还有几个小常数优化。
:::info[优化]
1. 最后一层集合大小为一的显然不用再操作；
2. 大小为二的可以通过排除法只用两次操作。

注意要根据这些常数优化认为修改一下 dp 的边界。做完所有这些优化实测可以在最后一个包达到 $998000$ 左右的操作次数。
:::

:::info[Code]
```cpp
// Problem: P14351 [JOISC 2019] 矿物 / Minerals
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P14351
// Memory Limit: 256 MB
// Time Limit: 1000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h> 
#define pb push_back
using i64 = long long;
using u64 = unsigned long long;
using u32 = unsigned;
using u128 = unsigned __int128;
using i128 = __int128; 
using namespace std;
mt19937 rnd(rand()); 
int Query(int x);
void Answer(int a,int b);

const int N = 1e5 + 5;

int n,lst,tmp,mat[N],ext[N],opt[N],id[N];
long double f[N];

void ask(int x){
	tmp = Query(id[x]),ext[x] ^= 1;
}

void answer(int x,int y){
	Answer(id[x],id[y]);
}

void solve(vector<int> A,vector<int> B){
	if (A.size() == 1) return mat[A[0]] = B[0],void();
	int m = opt[A.size()];
	vector<int> A1,A2;
	for (int i = 0;i < m;++i){
		ask(A[i]);lst = tmp,A1.pb(A[i]);
	}vector<int> B1,B2;
	for (int i = m;i < A.size();++i) A2.pb(A[i]);
	for (int i = 0;i < B.size();++i){
		if (B1.size() == A1.size()){
			B2.push_back(B[i]);
			continue;
		}else if (B2.size() == A2.size()){
			B1.push_back(B[i]);
			continue;
		}ask(B[i]);
		if (((lst ^ tmp) & 1) ^ ext[A[0]]){
			B1.pb(B[i]);
			if (A.size() == 2){
				B2.pb(B[i + 1]);
				break;
			}
		}else{
			B2.pb(B[i]);
			if (A.size() == 2){
				B1.pb(B[i + 1]);
				break;
			}
		}lst = tmp;
	}lst = tmp;
	solve(A1,B1),solve(A2,B2);
}

void Solve(int NN){
	n = NN,f[2] = 2,opt[2] = 1;
	for (int i = 3;i <= n;++i) f[i] = 1e9;
	for (int i = 3;i <= n;++i){
		for (int j = opt[i - 1];j < i;++j){
			long double c = 1.0 * j * (i + 1) / (j + 1);
			if (f[i] > f[j] + f[i - j] + c + j){
				f[i] = f[j] + f[i - j] + c + j;
				opt[i] = j;
			}else break;
		}
	}vector<int> A,B;
	for (int i = 1;i <= n + n;++i) id[i] = i;
	shuffle(id + 1,id + n + n + 1,rnd);
	for (int i = 1;i <= (n << 1);++i){
		ask(i);
		if (lst ^ tmp) A.pb(i);
		else B.pb(i);
		lst = tmp;	
	}solve(A,B);
	for (int i = 1;i <= (n << 1);++i) if (mat[i]) answer(i,mat[i]);
}
```
:::
