## 思路：
通过**推式子和单调栈**来优化时间复杂度。

令 一个区间的最小众数和为它所有子区间的最小众数之和，
$ch_i=\sum\limits_{j=1}^i (j-1)^2$，$b_i=\sum\limits_{j=1}^i j$。

分情况讨论一下。

### 一个 $a_i$ 所生成的区间的最小众数和。

假设 $a_i=5$。

那么这个 $a_i$ 生成的 $b$ 序列为 $b=\{1,2,3,4,5\}$。

最小众数为 $1$ 的区间有 $\{1\},\{1,2\},\{1,2,3\},\{1,2,3,4\},\{1,2,3,4,5\}$ 共 $5$ 个。

最小众数为 $2$ 的区间有 $\{2\},\{2,3\},\{2,3,4\},\{2,3,4,5\}$ 共 $4$ 个。

最小众数为 $3$ 的区间有 $\{3\},\{3,4\},\{3,4,5\}$ 共 $3$ 个。

最小众数为 $4$ 的区间有 $\{4\},\{4,5\}$ 共 $3$ 个。

最小众数为 $5$ 的区间有 $\{5\}$ 共 $1$ 个。

可以发现 最小众数为 $j$ 的区间有 $a_i-j+1$ 个。

所以 每一个 $a_i$ 所生成的区间的最小众数和之和为
$\sum\limits_{i=1}^n\sum\limits_{j=1}^{a_i}j\times (a_i-j+1)$。

又 $\sum\limits_{j=1}^{a_i}j=b_{a_i}$。

所以上述式子可以转化为 $\sum\limits_{i=1}^nb_{a_i}\times(a_i+1)-ch_{a_i}$。

### 跨 $a_i$ 的区间。
假设说这个区间从 $a_i$ 跨到了 $a_j$。

#### 先看跨相邻两个 $a_i$ 的区间。

举个例子：$\{1,2,3,4,5,1,2,3,4\}$。

现在只看跨 $a_i$ 的区间。

我们不妨假设这种区间的左端点就是这个区间的最小众数。

验证了几个区间后，好像是对的。

那么左端点为 $l$ 的区间的最小众数和就是 $a_j\times l$。

对于所有 $a_i$ ，这样的区间的最小众数和为 $\sum\limits_{i=1}^n\sum\limits_{k=1}^{a_i}k\times a_{i+1}$。

利用 $b$ 数组优化一下，式子变成 $\sum\limits_{i=1}^nb_{a_i}\times a_{i+1}$。

#### 如果这个区间跨了好多个区间呢？
还是举个例子：$\{1,2,3,1,2,1,2,3,4\}$。

如果 $l=3$ 会发现区间 $\{3,1,2,1,2,3\}$ 的最小众数为 $1$，而不是 $3$。

但如果 $l$ 对应的值是 $2$ 时，却不会有这种情况。

复原这个区间的 $a$ 序列：$3,2,4$。

发现，如果 $l$ 对应的值小于等于从 $a_i$ 到 $a_j$ 中的最小值，最小众数仍然是 $l$ ，但如果 $l$ 对应的值大于 $a_i$ 到 $a_j$ 的最小值，最小众数就只能是 $1$。

式子变成 $\sum\limits_{i=1}^n\sum\limits_{j=i+1}^n(b_{minn}+a_i-minn)\times a_j$,其中$minn=\min_{k=1}^{j} a_k$。

但是，有一些区间，例如 $\{2,1\}$，即使 $l$ 对应的值为 $2$，但最小众数仍然为 $1$。

可以发现，当 $l$ 对应的值为 $a$ 时，这种区间的个数为 $a-1$。

那么我们多加的值为 $\sum\limits_{i=1}^n\sum\limits_{j=i+1}^nch_{minn}$。

于是正确的式子是$\sum\limits_{i=1}^n\sum\limits_{j=i+1}^n(b_{minn}+a_i-minn)\times a_j-ch_{minn}$。

这个式子与上一个式子（计算一个 $a_i$ 所生成的区间的最小众数和）一合并，变成了 

$\sum\limits_{i=1}^n\sum\limits_{j=i+1}^n(b_{minn}+a_i-minn)\times a_j-ch_{minn}+\sum\limits_{i=1}^nb_{a_i}\times a_{i+1}$，其中 $minn=\min_{k=1}^{j} a_k$。

这个式子的时间复杂度为 $\Theta(n^2)$，瓶颈在于 $minn$ 的计算。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5,mod=998244353;
long long n,a[N],ans,ch[N],b[N];
int main(){
	scanf("%lld",&n);
	for(long long i=1;i<=1e6+1;i++) {
		ch[i]=(ch[i-1]+((i-1)*(i-1))%mod)%mod;
		b[i]=(b[i-1]+i)%mod;
	}
	for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
	for(int i=1;i<=n;i++){
		ans=(ans+(b[a[i]]*(a[i]+1))%mod-ch[a[i]+1]+mod)%mod;
	}
	for(int i=1;i<=n;i++){
		long long minn=a[i];
		for(int j=i+1;j<=n;j++){
			minn=min(a[j],minn);
			ans=(ans+((b[minn]+a[i]-minn)%mod)*a[j]%mod-ch[minn]+mod)%mod;
		}
	}
	printf("%lld",ans);
	return 0;
} 
```

### 单调栈优化。
发现 $minn$ 可以用单调栈优化。

用 $pos_i$ 记录比 $a_i$ 小的第一个数的位置，用 $it$ 记录当前位置。

发现都有 $a_i\times a_j$，用前缀和优化。

令 $aa_i=\sum\limits_{j=1}^i a_i$。

先 $ans+=(aa_n-aa_i)\times a_i$。

如果 $it=i$ 时 $ans+=(b_{minn}-minn)\times (aa_{pos_i-1}-aa_{it})-ch_{minn}\times (pos_{it}-1-it)$。

否则 $ans+=(b_{minn}-minn)\times (aa_{pos_i-1}-aa_{it-1})-ch_{minn}\times (pos_{it}-it)$。

$minn=a_{it}$，$it=pos_{it}$。

## AC代码：

```cpp
#include<bits/stdc++.h> 
using namespace std;
const int N=1e6+5;
const long long mod=998244353;
int n,a[N],pos[N];
long long ans;
__int128 aa[N],ch[N],b[N];
int main() {
	scanf("%lld", &n);
	for(long long i=1; i<=1000002; i++) {
		ch[i]=(ch[i-1]+((i-1)*(i-1))%mod)%mod;
		b[i]=b[i-1]+i;
	}
	stack<pair<int, int> > s;
	for(int i=1;i<=n;i++) {
		scanf("%lld", a+i);
		aa[i]=aa[i-1]+a[i];
	}
	for(int i=n; i; i--) {
		while(s.size()&&s.top().first>=a[i]) {
			s.pop();
		}
		if(s.empty()) pos[i]=n+1;
		else pos[i]=s.top().second;
		s.push(make_pair(a[i], i));
	}
	for(int i=1; i<=n; i++) {
		ans=(ans+(b[a[i]]*(a[i]+1))%mod-ch[a[i]+1]+mod)%mod;
	}
	for(int i=1; i<n; i++) {
		int it=i;
		ans=(ans+(aa[n]-aa[i])*a[i])%mod;
		do { 
			if(i==it) ans=(ans+(b[a[it]]-a[it])*(aa[pos[it]-1]-aa[it])-(ch[a[it]]*(pos[it]-it-1)+mod)%mod)%mod;
			else ans=(ans+(b[a[it]]-a[it])*(aa[pos[it]-1]-aa[it-1])-(ch[a[it]]*(pos[it]-it)+mod)%mod)%mod;
			it=pos[it];
		} while(it<=n);
	}
	printf("%lld",ans);
	return 0;
} 
```
代码的复杂度：最优 $\Theta(n)$,最差 $\Theta(n^2)$。
