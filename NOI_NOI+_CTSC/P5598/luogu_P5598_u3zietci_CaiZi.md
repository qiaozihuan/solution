首先我们要知道 Lucas 定理：$\binom{n}{m}=\binom{\lfloor\frac{n}{p}\rfloor}{\lfloor\frac{m}{p}\rfloor}\binom{n\bmod p}{m\bmod p}$。

然后这个方案数显然是多重组合数，$f(l,r)=\binom{\sum_{i=l}^r a_i}{a_l,a_{l+1},\cdots,a_{r-1},a_r}\bmod p=\frac{(\sum_{i=l}^r a_i)!}{\sum_{i=l}^r a_i!}\bmod p$。

考虑 $O(n^2\log_p(nV))$ 暴力，我们假设算出了 $f(l,r-1)$，则需要 $O(\log_p(nV))$ 得出 $f(l,r)$。

尝试推式子，$\frac{(\sum_{i=l}^r a_i)!}{\sum_{i=l}^r a_i!}=\frac{(\sum_{i=l}^{r-1} a_i)!}{\sum_{i=l}^{r-1} a_i!}\times\frac{(\sum_{i=l}^r a_i)!}{(\sum_{i=l}^{r-1} a_i)!a_r!}$，发现 $\frac{(\sum_{i=l}^r a_i)!}{(\sum_{i=l}^{r-1} a_i)!a_r!}=\binom{\sum_{i=l}^r a_i}{a_r}$，于是就可以 $O(\log_p(nV))$ 从 $f(l,r-1)$ 推到 $f(l,r)$ 了。

我们加上一个很小的优化，当 $f(l,r)=0$ 时跳过这个 $l$，然后你会发现通过了 Subtask #1。我们尝试找到这个 $0$ 是怎么出现的。

记 $s=\sum_{i=l}^{r-1}a_i$，则每次就是将答案乘 $\binom{s+a_r}{a_r}$。考虑 Lucas 定理的另一个形式：设 $s+a_r=x_0p^0+x_1p^1+\cdots+x_kp^k,a_r=y_0p^0+y_1p^1+\cdots+y_kp^k$，且 $0\le x_i,y_i<p$，则有 $\binom{s+a_r}{a_r}=\prod\limits_{i=0}^k\binom{x_i}{y_i}$。不断递归使用 Lucas 定理即可得到。

由上面的小优化可以看出，随机的情况下计算组合数时，有比较多的组合数在计算时存在 $x_i<y_i$，使得 $\binom{x_i}{y_i}=0$，从而使得组合数 $=0$。因为 $p$ 为质数，只有这种情况可能使得组合数 $=0$。

什么情况下会存在 $x_i<y_i$ 呢？显然 $s+a_r$ 需要发生进位，否则 $s+a_r$ 的每一位都是 $a_r$ 的这一位加上一个 $\ge0$ 的数，显然不存在 $x_i<y_i$。

这样有一个好处，每次计算组合数时只需要考虑 $y_i\ne0$ 的 $i$，因为一旦某个位置 $x_i+y_i\ge p$（即第 $i$ 位产生进位），则 $\binom{x_i}{y_i}=0,\binom{s+a_r}{a_r}=0$，延续前面的小优化，这时候直接跳过这个 $l$。否则将 $x_i\gets x_i+y_i$，并将这个组合数乘上 $\binom{x_i}{y_i}$。如果把每个 $y_i\ne0$ 的 $i$ 的贡献都算上了后仍然没有跳过，则得到 $f(l,r)$。到新的 $l$ 时把所有 $x_i$ 清空。

然后你写了一发，发现过了，为什么呢？考虑我们只有 $\log_p(V)$ 个 $i$。对于每个 $l$，每枚举到一个 $y_i$ 时 $x_i$ 至少增大 $1$。因为每个 $x_i$ 都最多只能被增大 $p-1$ 次，所以的 $y_i$ 最大个数的数量级为 $O(p\log_p(V))$。

于是时间复杂度 $O(np\log_p(V))$。

代码展示：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,p,a,C[7][7],t,w[61],s;
vector<pair<int,int>>g[500001];
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n>>p;
	C[0][0]=1;
	for(int i=1;i<=6;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++){
			C[i][j]=(C[i-1][j-1]+C[i-1][j])%p;
		}
	}
	for(int i=1;i<=n;i++){
		cin>>a;
		t=0;
		while(a){
			t++;
			if(a%p){
				g[i].emplace_back(a%p,t);
			}
			a/=p;
		}
	}
	for(int i=1;i<=n;i++){
		t=1;
		for(int i=1;i<=60;i++){
			w[i]=0;
		}
		for(int j=i;j<=n;j++){
			for(pair<int,int>k:g[j]){
				w[k.second]+=k.first;
				if(w[k.second]>=p){
					t=0;
					break;
				}
				t=t*C[w[k.second]][k.first]%p;
			}
			if(t==0){
				break;
			}
			s+=t;
		}
	}
	cout<<s;
	return 0;
}
```
