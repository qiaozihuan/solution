### 题意：

给定一个整数列表，要求添加至少 $1$ 个、至多 $K$ 个整数（范围在 $[-10^{18}, 10^{18}]$ 内），使得最终的列表满足：所有元素之和的平方等于所有元素的平方和。

### 思路：

**核心问题**：设初始列表元素之和为 $S$，平方和为 $Q$，定义 $C = Q - S^2$。我们需要添加 $r$ 个元素 $x_1, x_2, \dots, x_r$（$1 \leq r \leq K$），使得添加后满足：
$$
\left(S + \sum_{i=1}^r x_i\right)^2 = Q + \sum_{i=1}^r x_i^2
$$
展开并整理得：
$$
2S \left(\sum_{i=1}^r x_i\right) + 2 \sum_{1 \leq i < j \leq r} x_i x_j = C
$$

#### 分类讨论
1. **当 $K = 1$ 时（只能添加一个元素 $x$）**：
   - 则方程简化为 $2Sx = C$。
   - 若 $C = 0$，添加 $0$ 即可。
   - 若 $S = 0$ 且 $C \neq 0$，无解。
   - 若 $S \neq 0$ 且 $C$ 能被 $2S$ 整除，则添加 $x = \frac{C}{2S}$。
   - 否则无解。

2. **当 $K \geq 2$ 时**：
   - **情况 1：$C = 0$**
     - 若 $S \leq 0$ 且 $1 - 2S \leq K$，添加 $(1 - 2S)$ 个 $1$。
     - 否则，添加一个 $0$。
   - **情况 2：$C \neq 0$**
     - **子情况 1：$S = 0$**
       - 则方程变为 $2 \sum_{1 \leq i < j \leq r} x_i x_j = C$（$r \geq 2$）。
       - 若 $C$ 是偶数，添加 $1$ 和 $\frac{C}{2}$。
       - 否则无解。
     - **子情况 2：$S \neq 0$**
       - 尝试添加一个数：若 $C$ 能被 $2S$ 整除，添加 $x = \frac{C}{2S}$。
       - 否则尝试添加两个数：取 $x = 1 - S$，则 $y = \left \lfloor\frac{C - 2S(1 - S)}{2}\right \rfloor $。
       - 最后尝试枚举 $x \in [-10, 10]$ 且 $x \neq -S$，求解 $y$。
       - 若以上均不满足，无解（理论上不会发生）。

时间复杂度为 $\mathcal{O}(T \cdot N + T \cdot k)$，其中 $T$ 为测试用例数，$N$ 为初始列表长度，$k$ 为常数。处理每个测试用例时，计算 $S$ 和 $Q$ 为 $\mathcal{O}(N)$，后续操作为常数时间。

### 代码：
```cpp
#include<bits/stdc++.h>
#define ll long long//#define ll long long你值得拥有
using namespace std;
const int maxn=1e3+5;
ll t,n,k,a[maxn];
void solve(ll cas)
{
    ll sum=0,sq=0;
    for(ll i=1;i<=n;i++)
    sum+=a[i],sq+=a[i]*a[i];
    ll C=sq-sum*sum;
    if(k==1)
    {
        if(C==0)
        {
            cout<<"Case #"<<cas<<": 0\n";
            return;
        }
        if(sum==0)
        {
            cout<<"Case #"<<cas<<": IMPOSSIBLE\n";
            return;
        }
        if(C%(2*sum)==0)
        {
            ll x=C/(2*sum);
            cout<<"Case #"<<cas<<": "<<x<<"\n";
            return;
        }
        cout<<"Case #"<<cas<<": IMPOSSIBLE\n";
        return;
    }
    if(C==0)
    {
        if(sum<=0&&(1-2*sum)<=k)
        {
            cout<<"Case #"<<cas<<":";
            for(int i=0;i<1-2*sum;i++)
            cout<<" 1";
            cout<<"\n";
            return;
        }
        cout<<"Case #"<<cas<<": 0\n";
        return;
    }
    if(sum==0)
    {
        if(C%2==0)
        {
            cout<<"Case #"<<cas<<": 1 "<<C/2<<"\n";
            return;
        }
        cout<<"Case #"<<cas<<": IMPOSSIBLE\n";
        return;
    }
    if(C%(2*sum)==0)
    {
        ll x=C/(2*sum);
        cout<<"Case #"<<cas<<": "<<x<<"\n";
        return;
    }
    ll tmp=C-2*sum*(1-sum);
    if(tmp%2==0)
    {
        ll x=1-sum,y=tmp/2;
        cout<<"Case #"<<cas<<": "<<x<<" "<<y<<"\n";
        return;
    }
    ll ok=0,ansx,ansy;
    for(ll x=-10;x<=10;x++)
    {
        if(x==-sum)
		continue;
        ll t=C-2*sum*x,d=2*(sum+x);
        if(d==0)
		continue;
        if(t%d==0)
        {
            ok=1,ansx=x,ansy=t/d;
            break;
        }
    }
    if(ok)
    cout<<"Case #"<<cas<<": "<<ansx<<" "<<ansy<<"\n";
    else
    cout<<"Case #"<<cas<<": IMPOSSIBLE\n";
}
int main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);//cincout加速代码
    cin>>t;
    for(ll i=1;i<=t;i++)
    {
        cin>>n>>k;
        for(ll j=1;j<=n;j++)
        cin>>a[j];
        solve(i);
    }
    return 0;
}
```
不容易啊。。。
