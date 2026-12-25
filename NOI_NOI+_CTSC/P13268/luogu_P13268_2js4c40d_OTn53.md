题目传送门：[P13268 [GCJ 2014 Finals] Allergy Testing](https://www.luogu.com.cn/problem/P13268)。

::::info[这题要用到的组合数小公式]

$$C_{n+l}^l+C_{n+l+1}^{l+1}+C_{n+l+2}^{l+2}+\cdots+C_{n+r}^r=C_{n+r+1}^{r}-C_{n+l}^{l-1}$$

证明考虑移项然后直接合并即可得到。

::::

首先考虑对天数进行 dp，设 $f_i$ 表示第 $i$ 天能确定过敏食物的个数。 

$$f_i=\begin{cases}
  1 & 1 \le i < a\\
  f_{i-a}+1 & a \le i < b \\
  f_{i-a}+ f_{i-b} & i\ge b
\end{cases}$$

答案即为第一个 $f_i\ge n$ 的 $i$。

我们发现答案的上界可以估计为 $(a+b)\log n$，那么第一档部分分直接暴力即可。

对于 $a,b$ 很大的情况，我们发现这是显然可以二分的，考虑判断 $f_{m}$ 是否 $\ge n$。

将 $f_m=f_{m-a}+f_{m-b}$ 一层层展开，手画一下可以发现有点类似**杨辉三角**，可以尝试使用组合数路径来计算贡献。

首先枚举 $x,y$ 满足 $m-xa-yb< b$，因为均可以产生 $1$ 贡献，对 $f_m$ 的贡献即为 $C_{x+y}^x$，但是如果暴力枚举显然超时。

发现如果枚举 $y$，那么次数大致为 $\frac{(a+b)\log n}{b}=\frac{a}{b}+\log n$ 可以接受，那么我们可以解出 $x$ 的取值范围 $[l,r]$，那么整体对 $f_m$ 的贡献即为 $\sum_{x=l}^r C_{x+y}^x =C_{y+r+1}^{r}-C_{y+l}^{l-1}=C_{y+r+1}^{y+1}-C_{y+l}^{l-1}$。

最后判断 $f_m$ 是否 $\ge n$ 即可。

因为直接暴力计算需要使用高精度，直接使用 Python 即可。

作者这里使用 Deepseek 将 C++ 代码转化为 Python。

::::info[转化前代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
int n,a,b,Cnt;
inline int C(int n,int m){
	if (m<0||m>n) return 0; 
	int ans=1;
	for (int i=1;i<=m;i++) ans*=(n-i+1);
	for (int i=1;i<=m;i++) ans/=i;
	return ans;
}
inline bool check(int m){
	if (m<a) return 1>=n;
	int ans=0;
	for (int y=0;;y++){
		int l=max(0ll,(m-y*b-b)/a+1);
		int r=(m-y*b)/a;
		if (l>r||r<0) break;
		ans+=C(y+r+1,r)-C(y+l,l-1);
	}
	return ans>=n;
}
inline void solve(){
	n=read(),a=read(),b=read();
	int l=0,r=(a+b)*(log2(n)+1),ans=-1;
	while(l<=r){
		int mid=l+r>>1;
		if (check(mid)) ans=mid,r=mid-1;
		else l=mid+1;
	}
	printf("Case #%lld: %lld\n",++Cnt,ans);
}
main(){
	int T=read();
	while(T--) solve();
    return 0;
}
```
::::

::::info[使用 Deepseek 转化成 Python 的代码]

```py
import sys
import math

def read_int():
    return int(sys.stdin.readline().strip())

def comb(n, m):
    """计算组合数C(n, m)"""
    if m < 0 or m > n:
        return 0
    # 使用较小的m计算以减少乘法次数
    m = min(m, n - m)
    res = 1
    for i in range(1, m + 1):
        res = res * (n - i + 1) / i
    return res

def check(m, n, a, b):
    """检查是否存在足够多的方案"""
    if m < a:
        return 1 >= n
    
    ans = 0
    y = 0
    while True:
        # 计算l和r的范围
        l = max(0, (m - y * b - b) // a + 1)
        r = (m - y * b) // a
        
        if l > r or r < 0:
            break
        
        # 累加组合数
        ans += comb(y + r + 1, r) - comb(y + l, l - 1)
        y += 1
        
        # 提前终止，如果已经超过n
        if ans >= n:
            return True
    
    return ans >= n

def solve_case(n, a, b, case_id):
    """解决单个测试用例"""
    # 确定二分查找的右边界
    r = (a + b) * (int(math.log2(n)) + 1)
    l = 0
    ans = -1
    
    while l <= r:
        mid = (l + r) // 2
        if check(mid, n, a, b):
            ans = mid
            r = mid - 1
        else:
            l = mid + 1
    
    return ans

def main():
    T = read_int()
    cnt = 0
    
    for _ in range(T):
        n, a, b = map(int, sys.stdin.readline().split())
        cnt += 1
        result = solve_case(n, a, b, cnt)
        print(f"Case #{cnt}: {result}")

if __name__ == "__main__":
    main()
```

::::
