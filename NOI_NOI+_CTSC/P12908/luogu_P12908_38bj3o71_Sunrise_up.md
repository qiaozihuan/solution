求点赞 qwq！

双倍经验 CF1510I。

upd：修了一下题解；补充了此方法的正确性证明。保证个人贡献大于 AI。

## 思路

你看到 $1.3<2$，那你应该就会知道确定性算法可能不行。若两人每局预测相反，对手总能让你跟随的那位猜错，使你每局都错（$m$ 次），而 $b\approx \dfrac{m}{2}$，当 $m$ 较大时 $m>1.3b+100$。

所以你会想到随机化，这里提供两种策略：

- 只信任当前错误最少的参与者，若预测不同时则选择多数票，平局时随机选择。但这在某些情况下会导致错误率高于最佳参与者，所以不可取。

- 我们用加权概率随机选择。为每个参与者分配权重 $\beta^x$，其中 $x$ 是该参与者的错误次数，$\beta$ 是一个介于 $0.65$ 和 $0.85$ 之间的常数。

我们采用第二个策略，维护每个参与者的错误次数 $e_i$，定义权重 $w_i=\beta^{e_i}$（取 $\beta=\dfrac34$）。设 $S_0,S_1$ 分别为预测 $0$ 和预测 $1$ 者的权重和，Izzy 以概率 $\dfrac{S_0}{S_0+S_1}$ 输出 $0$。

主要步骤包括：

- 计算每个参与者的当前错误次数。
- 计算选择 $0$ 和 $1$ 的加权投票和。
- 根据加权概率随机选择预测结果。
- 根据实际结果更新参与者的错误次数。

可以证明，在大多数情况下，结果远小于 $b\cdot1.3+100$。

:::info[正确性证明]

**引理**：设本局 Izzy 猜错的概率为 $p$，则本局猜错的参与者的权重和恰为 $p\cdot W$，其中 $W=S_0+S_1$。

**证明**：若答案为 $0$，猜错者是预测 $1$ 的人，权重和为 $S_1$，而 Izzy 输出 $1$（即猜错）的概率正是 $\dfrac{S_1}{W}$。答案为 $1$ 时对称。$\square$

于是公布答案后，猜错者权重乘以 $\beta$：

$$
W' = W-(1-\beta)\,pW = W\bigl(1-(1-\beta)p\bigr).
$$

对全部 $m$ 局取对数并累加（用 $\ln(1-x)\le -x$）：

$$
\ln\frac{W_m}{W_0}\le -(1-\beta)\sum_{t=1}^m p_t .
$$

另一方面取错误最少的参与者，其错误数为 $b$，故 $W_m\ge \beta^b$，又 $W_0=n$：

$$
\ln\frac{W_m}{W_0}\ge -b\ln\tfrac1\beta-\ln n .
$$

两式联立得

$$
\mathbb E[M]=\sum_{t=1}^m p_t\le \frac{b\ln(1/\beta)+\ln n}{1-\beta}.
$$

代入 $\beta=\frac34$、$\ln\frac43\approx0.2877$、$n\le1000$：

$$
\mathbb E[M]\le 1.151\,b+4\ln n\le 1.151\,b+27.63 .
$$

与上限 $1.3b+100$ 相比，

$$
t=(1.3b+100)-\mathbb E[M]\ge 0.149\,b+72.4>0 .
$$

所以极大概率不会超出上界，有很多余量。

由于题目保证了输入的预测与结果与 Izzy 的输出无关，因此 $p_t$ 是确定值，各局的错误指示变量独立，且 $\mathrm{Var}(M)\le\mathbb E[M]$。由 Bernstein 不等式，

$$
\Pr\bigl(M\ge \mathbb E[M]+t\bigr)\le
\exp\!\left(-\frac{t^2}{2(\mathbb E[M]+t/3)}\right).
$$

取 $t=0.149b+72.4$，数值上该指数在 $b\approx400$ 处最小，约为 $16.3$。所以单场失败概率 $<10^{-7}$，$200$ 场测试全部通过的概率至少为 $1-2\times10^{-5}$。
:::

## 代码

这里的 $\beta=0.75$，也可以取 $0.65$ 和 $0.85$ 之间的常数。

时间复杂度为 $O (nm)$，空间复杂度为 $O (n)$。

```cpp
#include<bits/stdc++.h>
#define double long double
using namespace std;
const double b=0.75;
int n,m,w[1001],y;
string s;
char res;
double w0,w1;
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);
    srand(time(0));
    cin>>n>>m;
    while(m--){
        cin>>s,y=INT_MAX;
        for(int i=0;i<n;i++)y=min(y,w[i]);// 选择全局最小错误次数 
        double w0=0.0,w1=0.0;
        for(int i=0;i<n;i++)(s[i]=='0'?w0:w1)+=pow(b,w[i]-y);
        cout<<(((double)rand()/RAND_MAX<w0/(w0+w1))?'0':'1')<<endl,// 基于概率随机选择
        cin>>res;
        for(int i=0;i<n;i++)if(s[i]!=res)w[i]++;
    }
}

```
