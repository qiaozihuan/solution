# Solution（清新推式子解法)

#### 形式化题意：

在一条长为1的线段上**独立随机**选择 $n-1$ 个点，将线段划分为 $n$ 段，求其中第 $k$ 小段的期望长度。

#### 前置知识：

若 $X$ 是分布在 $[0,1]$ 之间的一个随机变量，则有
$$E(X) = \displaystyle \int_{t=0}^1 P(X>t) \mathop{}\!\mathrm{d} t$$
解释：对于一个 $X=X_0$，其对右式的贡献为 $\displaystyle \int_{t=0}^1 P(X>t且X=X_0) \mathop{}\!\mathrm{d} t$，恰好为 $P(X=X_0) \times X_0$。

#### 开始解题：

记这 $(n-1)$ 个点从小到大为 $x_1,x_2,...,x_{n-1}$,并定义 $x_0=0,x_n=1$。

记每一段的长度从小到大排序后为 $L_1,L_2,...,L_n$。

##### 求 $L_1$ 的期望

$$ E(L_1) = \displaystyle \int_{t=0}^{\frac{1}{n}} P(L_1>t) \mathop{}\!\mathrm{d} t $$
$$ = \displaystyle \int_{t=0}^{\frac{1}{n}} P(每一段长度>t) \mathop{}\!\mathrm{d} t$$

考虑求 $P(每一段长度>t)$。

对于每一种符合要求的情形，将 $x_1$ 向左平移 $t$，将 $x_2$ 向左平移 $2t$，将 $x_3$ 向左平移 $3t$,...，将 $x_n$ 向左平移 $nt$。

发现每种情形一一对应着在长度为 $(1-nt)$ 的线段上独立随机取 $(n-1)$ 个点。

所以 $P(每一段长度>t) = \frac{(1-nt)^{n-1}}{1^{n-1}}$。

代入上式，容易求得 $E(L_1) = \frac{1}{n^2}$。

##### 求 $L_2$ 的期望（如果能解决这个基本上就大功告成了）

如果直接求会很恶心，因为现在知道了 $L_1$ 的期望，考虑求 $E(L_2-L_1)$。

$$ E(L_2-L_1) = \displaystyle \int_{t=0}^{\frac{1}{n-1}} P(L_2 - L_1>t) \mathop{}\!\mathrm{d} t $$。

为了求 $P(L_2 - L_1>t)$，考虑如下过程

>  依次对从 $2$ 到 $n$ 的每一个 $i$，将 $L_i$ 右端点以及它右边的点向左平移 $t$，这会使 $L_i$ 减少 $t$，其他的 $L$ 不变。

这样，$L_2,L_3,...,L_n$ 都减少了 $t$，$L_1$ 不变。由于 $L_2 - L_1>t$，所以 $L_1,L_2,...,L_n$ 之间**相对大小关系没有改变**（原来最小的间隔在变换后依旧是最小间隔）。由此，我们发现每一种变换后的情形可以唯一地对应回一种变换前的情形。也就是说，这种变换建立了一种一一对应关系。

变换后相当于在长度为 $(1-(n-1)t)$ 的线段上独立随机取 $(n-1)$ 个点。

所以 $P(L_2 - L_1>t) = \frac{(1-(n-1)t)^{n-1}}{1^{n-1}}$。

容易求得 $E(L_2-L_1)=\frac{1}{n(n-1)}$。

根据期望线性组合性，$E(L_2) = E(L_2-L_1) + E(L_1) = \frac{1}{n}(\frac{1}{n}+\frac{1}{n-1})$。

##### 结论

同上，求出 $E(X_k-X_{k-1}) = \frac{1}{n(n-k+1)}$。

累加一下,得 $E(X_k) = \frac{1}{n}(\frac{1}{n}+\frac{1}{n-1}+...+\frac{1}{n-k+1})$。

预处理逆元与逆元前缀和，就可以 $O(1)$ 回答每次询问。

## Code
```cpp
#include <cstdio>
using namespace std;
const int SIZE = 1<<23;
const int mod = 998244353;
const int MAXN = 1e7 + 12;
char buf[SIZE+1],*iS,*iT;
inline char mget()
{
    if (iS==iT) iS = buf,iT = buf + fread(buf,1,SIZE,stdin),*iT = 'E';
    return *(iS++);
}
inline int read()
{
    int x = 0;
    char ch = mget();
    while (ch<'0'||ch>'9') ch = mget();
    while ('0'<=ch&&ch<='9') x = x*10 + ch - '0',ch = mget();
    return x;
}
int t,n,k;
int rev[MAXN],s[MAXN];
int ans;
void init()
{
    int n = 1e7;
    rev[1] = s[1] = 1;
    for (int i=2;i<=n;i++)
    {
        rev[i] = 1ll*rev[mod%i]*(mod-mod/i)%mod; //线性预处理逆元
        s[i] = s[i-1] + rev[i]; //预处理逆元前缀和
        if (s[i]>=mod) s[i] -= mod;
    }
}
int main()
{
    init();
    t = read();
    while (t--)
    {
        n = read(),k = read();
        int cur = s[n] - s[n-k];
        if (cur<0) cur += mod;
        cur = 1ll*cur*rev[n]%mod;
        ans ^= cur;
    }
    printf("%d",ans);
    return 0;
}
```
