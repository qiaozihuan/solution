### 题目大意

给出 $q$ 个询问，每次询问给出一个长为 $n$ 的初始全为 $0$ 的序列。

要进行尽量多的操作，每次操作随机选取一个相邻且全为 $0$ 的位置把它赋值为 $1$。

要求最后位置 $k$ 为 $1$ 的概率是多少？

### 做法

#### $\mathcal{O}(n^2)$ 暴力

设 $dp_{i,j}$ 表示长度为 $i$ 第 $j$ 个为 $1$ 的概率。

则转移为：

$$
\begin{aligned}
dp_{i,j}
&= \frac{[j > 1] + [j < i] + \sum_{x=1}^{j-2} dp_{i-x-1, j-x-1} + \sum_{x=j+1}^{i-1} dp_{x-1, j}}{i - 1}.
\end{aligned}
$$

我们逐个解释。

首先 $\frac{1}{i-1}$ 是第一次选择等概率选择 $i-1$ 个相邻的位置。

接着，我们对相邻的位置进行分类讨论，令选择的位置为 $x,x+1$。

1. $x=j-1$ 或者 $x=j$  
   $x=j-1$ 可行当且仅当 $[j > 1]$  
   $x=j$ 可行当且仅当 $[j < i]$。

2. $x \le j-2$  
   此时 $x$ 在 $i$ 左边，相当于撇开左边的一段，只保留右边，所以答案为 $dp_{i-x-1, j-x-1}$  
   总贡献表示为 $\sum_{x=1}^{j-2} dp_{i-x-1, j-x-1}$。

3. $x \ge j+1$  
   和情况 2 同理 答案为 $\sum_{x=j+1}^{i-1} dp_{x-1, j}$。

然后 情况 2 和情况 3 可以分别用两个前缀和优化到 $\mathcal{O}(1)$ 转移。

总时间复杂度为 $\mathcal{O}(n^2)$。

### 优化

我们发现 一个 $n$，$k$ 的询问，答案可以表示为：

$1-(1-dp_{k,1}) \times (1-dp_{n-k+1,1})$。

解释一下：

我们发现 $k$ 左边和 $k$ 右边是互相不影响的，因为 即使 $k-1$ 为 $1$ 也只会让 $k$ 受影响，右边也是同理。

所以我们只要保证在区间 $[1,k]$ 和 $[k,n]$ 中均保证 $k$ 为 $0$ 那么 $k$ 最终一定为 $0$。

此时，你只需要求解 $dp_{i,1}$ 时间复杂度便是 $O(n+q)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e7+5;
const int mod=1e9+7;
int T,f[N],inv[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    inv[1]=1;
	for(int i=2;i<=N;i++){
		inv[i]=(mod-mod/i)*inv[mod%i]%mod;
	}
    f[1]=0,f[2]=1;
    int sum=0;
    for(int i=3;i<N;i++){
        f[i]=inv[i-1]*(sum+1)%mod; // 因为 j=1 所以只需要最后一个转移
        sum=(sum+f[i-1])%mod;
    }
    cin >> T;
    for(int _=1;_<=T;_++){
        int n,k;
        cin >> n >> k;
        cout << "Case #" << _ << ": " << (1-(1-f[k])*(1-f[n-k+1])%mod+mod)%mod << '\n';
    }
    return 0;
}
```
:::
