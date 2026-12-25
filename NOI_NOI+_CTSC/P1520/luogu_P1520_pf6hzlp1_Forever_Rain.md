### 单位根与本原单位根

在复数域中，方程 $x^n = 1$ 的 $n$ 个根称为 $n$ 次单位根，记作
$$
\omega_n^k = e^{\frac{2\pi i k}{n}}, \quad k = 0, 1, \dots, n-1.
$$
它们构成一个 $n$ 阶循环群。

对于某个单位根 $\omega$，若存在最小正整数 $d$ 使得 $\omega^d = 1$，则称 $d$ 为 $\omega$ 的阶。若 $\omega$ 的阶恰好为 $n$，则称 $\omega$ 为 $n$ 次本原单位根。

易知 $\omega_n^k$ 是 $n$ 次本原单位根当且仅当 $\gcd(k, n) = 1$。因此，$n$ 次本原单位根的个数为欧拉函数 $\varphi(n)$。

### 分圆多项式

$n$ 次分圆多项式 $\Phi_n(x)$ 是所有 $n$ 次本原单位根构成的多项式：
$$
\Phi_n(x) = \prod_{\substack{1 \le k \le n \\ \gcd(k,n)=1}} \bigl(x - \omega_n^k\bigr).
$$
由定义，$\Phi_n(x)$ 是首一多项式，其次数为 $\varphi(n)$。

首先，明确分圆多项式的定义。设 $n$ 是一个正整数，一个复数 $\zeta$ 如果满足 $\zeta^n = 1$，且对于任意更小的正整数 $k < n$，都有 $\zeta^k \neq 1$，则称 $\zeta$ 为一个 $n$次本原单位根。所有 $n$次本原单位根共有 $\varphi(n)$ 个（$\varphi$ 为欧拉函数）。$n$次分圆多项式 $\Phi_n(x)$ 就是以所有这些本原单位根为根的首一多项式 ：
$$
\Phi_n(x) = \prod_{\substack{1 \le k \le n \\ \gcd(k,n)=1}} (x - \zeta_n^k)
$$
其中 $\zeta_n = e^{2\pi i/n}$。

分圆多项式与多项式 $x^n - 1$ 有极其密切的关系。由于每个 $n$次单位根（即 $x^n-1=0$ 的根）必定是某个 $d$（$d | n$）次本原单位根，因此我们有以下重要的恒等式 ：
$$
x^n - 1 = \prod_{d|n} \Phi_d(x)
$$
这个关系式是后续所有证明的基础。

---

我们可以通过对 $n$ 进行归纳。

当 $n=1$ 时，$\Phi_1(x) = x - 1$，显然是整系数多项式。

假设对于所有小于 $n$ 的正整数 $d$，$\Phi_d(x)$ 都是整系数多项式。

考虑 $n$,由核心关系式，我们有：

$$x^n - 1 = \left( \prod_{\substack{d|n \\ d < n}} \Phi_d(x) \right) \cdot \Phi_n(x)$$
  
令 $P_n(x) = \prod_{d|n, d<n} \Phi_d(x)$。根据归纳假设，$P_n(x)$ 是一些首一整系数多项式的乘积，因此 $P_n(x)$ 本身也是一个首一整系数多项式。

于是，在多项式环 $\mathbb{C}[x]$ 中，我们有：
    $$
    \Phi_n(x) = \frac{x^n - 1}{P_n(x)}
    $$
    这里，$x^n-1$ 是首一整系数多项式，$P_n(x)$ 也是首一整系数多项式。对这两个多项式执行多项式带余除法，其商式 $\Phi_n(x)$ 和余式必定是唯一的。由于除法过程只涉及整数的加减乘除，且最终余式必须为0（因为等式在 $\mathbb{C}[x]$ 中成立），因此商式 $\Phi_n(x)$ 的所有系数必然都是有理数。又因为被除式和除式都是首一整系数的，这个除法实际上只在整数环 $\mathbb{Z}$ 内进行，不会产生分数。更严格地说，高斯引理保证了两个本原多项式（这里系数互素的多项式）的商若是有理系数多项式，则必然是整系数的。因此，$\Phi_n(x)$ 的所有系数都是整数，即 $\Phi_n(x) \in \mathbb{Z}[x]$。

---

假设 $\Phi_n(x)$ 在有理数域 $\mathbb{Q}$ 上可约。那么它可以分解为两个次数较低的首一整系数多项式的乘积。设 $f(x)$ 是其中一个不可约的整系数因式，且 $f(x)$ 是某个 $n$次本原单位根 $\zeta$ 的极小多项式（即所有以 $\zeta$ 为根的有理系数多项式中次数最低、首一的那个）。显然，$f(x)$ 整除 $\Phi_n(x)$。

我们需要证明，如果 $\zeta$ 是 $f(x)$ 的根，那么对于任意与 $n$ 互素的整数 $m$，$\zeta^m$ 也是 $f(x)$ 的根。这等价于证明 $\Phi_n(x)$ 本身是不可约的，因为它的根恰好就是所有 $\zeta^m$。

为了证明这一点，我们只需证明：对于任意一个不整除 $n$ 的素数 $p$，如果 $\zeta$ 是 $f(x)$ 的根，那么 $\zeta^p$ 也是 $f(x)$ 的根。这样通过反复应用这个性质，就能覆盖所有与 $n$ 互素的 $m$。

取一个素数 $p$，使得 $p \nmid n$。假设 $\zeta$ 是 $f(x)$ 的根，但 $\zeta^p$ 不是 $f(x)$ 的根。

由于 $\zeta^p$ 仍然是 $n$次本原单位根（因为 $p$ 与 $n$ 互素），它必是 $\Phi_n(x)$ 的根，从而是 $\Phi_n(x)$ 的另一个不可约因式 $g(x)$ 的根。$g(x)$ 也是整系数不可约多项式，且 $g(\zeta^p)=0$。

由 $\zeta$ 的定义，我们有 $f(\zeta)=0$ 且 $g(\zeta^p)=0$。考虑多项式 $h(x) = g(x^p)$。那么 $h(\zeta) = g(\zeta^p)=0$。因为 $f(x)$ 是 $\zeta$ 的极小多项式，所以 $f(x)$ 必须整除 $h(x)$，即存在整系数多项式 $k(x)$ 使得 $g(x^p) = f(x)k(x)$。

现在，我们将这个等式在整数环上模一个素数 $p$ 约化，得到在有限域 $\mathbb{F}_p$ 上的多项式等式。在 $\mathbb{F}_p$ 上，有一个著名的性质（Freshman's dream）：$\bar{g}(x^p) = (\bar{g}(x))^p$，其中 $\bar{g}$ 表示将 $g$ 的系数模 $p$ 得到的 $\mathbb{F}_p$ 上的多项式。因此，上式变为：

$$
        (\bar{g}(x))^p = \bar{f}(x) \bar{k}(x) \quad \text{in } \mathbb{F}_p[x]
        $$
        
这意味着在 $\mathbb{F}_p[x]$ 中，$\bar{f}(x)$ 与 $\bar{g}(x)$ 有公共的不可约因子（即 $\bar{g}(x)$ 的任何一个不可约因子，因为它的 $p$ 次幂能被 $\bar{f}$ 整除）。所以 $\bar{f}(x)$ 和 $\bar{g}(x)$ 在 $\mathbb{F}_p$ 上不互素。然而，我们可以证明多项式 $x^n-1$ 在 $\mathbb{F}_p$ 上没有重根（因为当 $p \nmid n$ 时，$(x^n-1)' = n x^{n-1}$ 与 $x^n-1$ 互素）。而 $\Phi_n(x)$ 整除 $x^n-1$，所以 $\Phi_n(x)$ 在 $\mathbb{F}_p$ 上也没有重根。既然 $\bar{f}(x)$ 和 $\bar{g}(x)$ 都是 $\overline{\Phi_n}(x)$ 的因式，如果它们有公共因子，那么 $\overline{\Phi_n}(x)$ 就有重因子，这与 $\overline{\Phi_n}(x)$ 无重根矛盾。

因此，我们的假设“$\zeta^p$ 不是 $f(x)$ 的根”是错误的。所以 $\zeta^p$ 也必是 $f(x)$ 的根。

由上述步骤可知，$f(x)$ 包含了所有与 $n$ 互素的 $m$ 所对应的本原单位根 $\zeta^m$。而 $\Phi_n(x)$ 的定义就是所有这种根的乘积。因此，$f(x)$ 必然等于 $\Phi_n(x)$。这与我们最初假设 $f(x)$ 是 $\Phi_n(x)$ 的一个真因式相矛盾。所以，$\Phi_n(x)$ 不可能有真因式，即它在有理数域 $\mathbb{Q}$ 上是不可约的。

$\Phi_n(x) \in \mathbb{Z}[x]$，且在有理数域 $\mathbb{Q}$ 上不可约。

---

证明 $x^n - 1 = \prod_{d \mid n} \Phi_d(x)$：

每个 $n$ 次单位根 $\omega$ 都有一个阶 $d$，满足 $d \mid n$，且 $\omega$ 是一个 $d$ 次本原单位根。具体地，若 $\omega = \omega_n^k$，则其阶 $d = \frac{n}{\gcd(k,n)}$。
将全体 $n$ 次单位根按它们的阶 $d$ 分组。对每个 $d \mid n$，阶为 $d$ 的单位根恰是所有 $d$ 次本原单位根，共 $\varphi(d)$ 个。因此

  $$
  x^n - 1 = \prod_{\substack{\omega \\ \omega^n=1}} (x - \omega)
          = \prod_{d \mid n} \prod_{\substack{\omega \\ \text{ord}(\omega)=d}} (x - \omega)
          = \prod_{d \mid n} \Phi_d(x).
  $$
  
由于每个 $\Phi_d(x)$ 不可约，上式即为 $x^n - 1$ 在整数多项式环上的唯一分解。

推论：要分解 $x^n - 1$，只需对 $n$ 的每个正因子 $d$ 计算出分圆多项式 $\Phi_d(x)$，然后按规则排序输出。

### 分圆多项式的递推计算

由核心等式可得递推关系：
$$
x^n - 1 = \Phi_n(x) \cdot \prod_{\substack{d \mid n \\ d < n}} \Phi_d(x),
$$
因此
$$
\Phi_n(x) = \frac{x^n - 1}{\displaystyle\prod_{\substack{d \mid n \\ d < n}} \Phi_d(x)}.
$$
这表明我们可以从小到大枚举 $n$ 的因子，每次用 $x^d - 1$ 除以所有比 $d$ 小的因子对应的分圆多项式，得到的商就是 $\Phi_d(x)$。

### 多项式除法

我们需要实现整系数多项式的带余除法，这里要求整除，且除数和被除数均为首一多项式（最高次系数为 $1$），但实际中可能遇到系数非 $1$ 的情况，不过由于我们是用 $x^d-1$ 除以一系列首一多项式，商仍然是首一的。

除法原理：给定 $A(x)$ 和 $B(x)$（$\deg A \ge \deg B$），求 $Q(x)$ 使 $A = Q \cdot B$。设

$$
A(x) = a_m x^m + a_{m-1}x^{m-1} + \cdots + a_0, \quad
B(x) = b_t x^t + b_{t-1}x^{t-1} + \cdots + b_0,
$$

且 $b_t \neq 0$。按降幂排列，从最高次开始，逐步消去 $A$ 的最高次项。

那么就有了本题思路。

### 思路

1. 令 $r = A$（复制）。
2. 对 $i$ 从 $m$ 向下到 $t$：
   - 若 $r_i = 0$，跳过。
   - 否则，令 $q_{i-t} = r_i / b_t$（这里系数可能不是整数，但本题中除法的结果总是整数系数，因为 $\Phi_d(x)$ 是整系数且 $x^d-1$ 整除乘积）。
   - 将 $r$ 减去 $q_{i-t} \cdot x^{i-t} B(x)$。
3. 最终 $r$ 应为零多项式，$Q(x)$ 即为所求。

### 代码

```cpp
#include<bits/stdc++.h>
#define vi vector<int>
using namespace std;
vi divp(const vi&a,const vi&b){ // 计算
    int da=a.size()-1,db=b.size()-1;
    vi r=a,q(da-db+1,0);
    for(int i=da;i>=db;--i){
        int t=r[i];
        q[i-db]=t;
        for(int j=0;j<=db;++j)r[i-db+j]-=t*b[j];
    }
    while(q.size()>1&&q.back()==0)q.pop_back();
    return q;
}
int main(){
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    int n;
    cin>>n;
    if(n==1){// 后面的部分会给每个因式加上括号，因此这里加个特判
        cout<<"x-1";
        return 0;
    }
    vi d;  // 找出 n 的所有正因子
    for(int i=1;i*i<=n;++i)if(n%i==0){
        d.push_back(i);
        if(i!=n/i)d.push_back(n/i);
    }
    sort(d.begin(),d.end());
    map<int,vi> p;// 建立映射
    for(int x:d){ // 按升序计算每个因子对应的分圆多项式
        vi cur(x+1,0);
        cur[x]=1;
        cur[0]=-1;
        for(int y:d)if(y<x&&x%y==0)cur=divp(cur,p[y]);
        p[x]=cur;
    }
    vector<vi> v;
    for(auto&i:p)v.push_back(i.second);
    sort(v.begin(),v.end(),[](const vi&a,const vi&b){
        int da=a.size()-1,db=b.size()-1;
        if(da!=db)return da<db;
        for(int i=da;i>=0;--i){
            if(abs(a[i])!=abs(b[i]))return abs(a[i])<abs(b[i]);
            if(a[i]!=b[i])return a[i]<b[i];
        }
        return false;
    });
    string ans;
    for(auto&f:v){// 将每个多项式转换为标准数学表达式
        int deg=f.size()-1;
        string s;
        for(int i=deg;i>=0;--i){
            int c=f[i];if(!c)continue;
            if(s.empty()){
                if(c<0)s+='-';
            }
            else{
                if(c>0)s+='+';
                else s+='-';
            }
            int ac=abs(c);
            if(i==0)s+=to_string(ac);
            else{
                if(ac!=1)s+=to_string(ac);
                s+='x';
                if(i>1)s+='^'+to_string(i);
            }
        }
        ans+='('+s+')';
    }
    cout<<ans;
    return 0;
}
```
