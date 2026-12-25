### $\text{Subtask }1$

根据题意，$O(n^2k)$ 预处理 $O(1)$ 处理询问即可，$O(n^2k+q)$。

### $\text{Subtask }2$

尝试打表，发现 $n\times n$ 的矩阵有长为 $p(n)=2^{\lceil\log_2(n)\rceil}$ 的循环节，也就是经过 $p(n)$ 次变化后矩阵不变，那么套用 $\text{Subtask }1$ 的做法可以做到 $O(n^3+q)$。

### $\text{Subtask }3$

可以想到的是，我们想要得到 $f_{p}$ 对 $f_{q,i,j}$ 的贡献位置。如果这些贡献位置很少，我们就可以递归。

对于前缀和而言，一次变化的贡献系数就会牵扯到 $O(n^2)$ 个数。转而考虑差分，我们有 $f_{k,i,j}=f_{k+1,i,j}\oplus f_{k+1,i-1,j}\oplus f_{k+1,i,j-1}\oplus f_{k+1,i-1,j-1}$。

通过一些打表，我们可以发现，当 $r$ 为 $2$ 的次幂时，我们有 $f_{k,i,j}=f_{k+r,i,j}\oplus f_{k+r,i-r,j}\oplus f_{k+r,i,j-r}\oplus f_{k+r,i-r,j-r}$，也就是 $r$ 阶差分可以由当前的 $4$ 个位置的数得到。由于有循环节，$k\pmod{p(n)}$ 次前缀和相当于 $-k\pmod{p(n)}$ 次差分，我们直接递归，则单次询问复杂度为 $O(4^{\operatorname{popcount}(k)})\le O(n^2)$，可以做到 $O(n^2q)$。

:::info[关于打表性质的证明]{open}
首先利用这个性质能证明循环节，因为 $r=p(n)$ 时 $i-r,j-r<0$。

然后关于这个的证明，其实可以非常不讲道理地使用数学归纳法：假设 $f_{k,i,j}=f_{k+r,i,j}\oplus f_{k+r,i-r,j}\oplus f_{k+r,i,j-r}\oplus f_{k+r,i-r,j-r}$ 成立，那么你把后面的每个 $f_{k+r,x,y}$ 用这个规则替换为 $f_{k+2r}$ 的 $4$ 个位置的异或，抵消一下就能得到 $r$ 值为原来两倍时仍然成立。而 $r=1$ 显然成立，那么 $r$ 为二的次幂时就成立。
:::

### $\text{Subtask }4$

接下来的 $f_{k}$ 均指 $k$ 阶差分而非 $k$ 阶前缀和。

容易想到我们需要尽量减小 $\operatorname{popcount}(k)$。设定阈值 $B$，我们可以预处理出所有 $\forall k\in[0,\dfrac{p(n)}{2^B}),f_{k2^B}$，这样对于 $k$ 的询问，我们只需要对后 $B$ 位进行递归，时间复杂度降至 $O(\dfrac{n^3}{2^B}+4^Bq)$。

### $\text{Subtask }5$

$f_{k,i,j}$ 为 $1$，当且仅当二进制下 $i,j\in k$，因为递归过程本质上是对于 $k$ 的每一个为 $1$ 的二进制位，去选择 $i,j$ 要不要减去这个二进制位。

### $\text{Subtask }6$

容易发现 $\text{Subtask }4$ 的预处理部分可以简单地使用 `bitset` 优化，做到 $O(\dfrac{n^3}{\omega2^B}+4^Bq)$。取 $B=4$ 即可通过本题。

### 闲话

可以发现 $\text{Subtask }4$ 到 $\text{Subtask }6$ 根本不用脑子，但是场上时间不够直接倒闭了。哈哈

### Code

很短很好写。可能是为数不多用我的缺省源还能保持 1.5k 以内的题目？

$\text{1.40s/525.57MB}$

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using ull=unsigned long long;
using pii=pair<int,int>;
#define fi first
#define se second
#define mp make_pair
#define debug1(x) cerr<<(#x)<<"="<<(x)<<" "
#define debug2(x) cerr<<(#x)<<"="<<(x)<<"\n"
template<class T>
inline void operator += (vector<T>&a,const T &b){a.emplace_back(b);}
constexpr int maxn=4100,B=4;
bitset<maxn>f[maxn/(1<<B)+1][maxn];
int n,lmt;
void init(std::vector<std::vector<bool>> F,int N){
	n=N;
	for(int i=0;i<n;i++){
		for(int j=0;j<n;j++){
			f[0][i][j]=F[i][j];
		}
	}
	lmt=1;
	while(lmt<n)lmt<<=1;
	for(int T=1;T*(1<<B)<lmt;T++){
		for(int i=0;i<n;i++){
			f[T][i]=f[T-1][i]^(f[T-1][i]<<(1<<B));
			if(i>=(1<<B)){
				f[T][i]^=f[T-1][i-(1<<B)]^(f[T-1][i-(1<<B)]<<(1<<B));
			}
		}
	}
}
#define lowbit(x) ((x)&(-(x)))
inline bool chk(int k,int i,int j){
	if(i<0 or j<0)return 0;
	if(!(k&((1<<B)-1)))return f[k>>B][i][j];
	int lbt=lowbit(k),nk=k^lbt;
	return chk(nk,i,j)^chk(nk,i-lbt,j)^chk(nk,i,j-lbt)^chk(nk,i-lbt,j-lbt);
}
std::vector<bool> query(std::vector<std::array<int,3>> ask){
	vector<bool>pr;
	pr.reserve(ask.size());
	for(const array<int,3>&p:ask){
		pr+=chk((lmt-(p[0]%lmt))%lmt,p[1],p[2]);
	}
	return pr;
}
/*
g++ -std=c++14 -Wall -Wextra -Wshadow -Wconversion
*/
```
