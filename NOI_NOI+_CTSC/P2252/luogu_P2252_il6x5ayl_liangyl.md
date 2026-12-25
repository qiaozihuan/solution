# 算法介绍
**威佐夫博弈**是一种经典博弈论模型，给定两堆石子 $(a, b)$ $(a \leq b)$，玩家可选择从一堆取任意数量石子或从两堆同时取相同数量石子。奇异局势指先手必败的局势，其特征由黄金分割数 $\phi = \frac{1+\sqrt{5}}{2}$ 描述：
## 核心性质：
* 每个自然数恰出现在一个奇异局势中
* 任何操作都会将奇异局势变为非奇异局势
* 任何非奇异局势都能一步变为奇异局势
  
(以下会用到部分)
# 正确性证明
## 胜负判定原理
在这里先提结论，证明在后面。

对于局势 $(a, b)$ $(a \leq b)$：

计算差值 $k = b - a$

计算 $t = \lfloor k \cdot \phi \rfloor$

若 $a = t$ 则为奇异局势，先手必败；否则先手必胜。
:::name[]{attributes}
:::warning[小心WA！]
当 $a, b \leq 10^9$ 时，直接使用浮点数计算 $\phi$ 会丢失精度。
::::info[怎么办哪？]
你猜我们上面和下面推的式子干嘛的。
当然是不用浮点数运算啊，直接判断我们推的不等式啊。
:::
由定义有：
$$a \leq k \times \phi < a+1$$
代入 $\phi = \dfrac{1+\sqrt{5}}{2}$，得
$$ 2a\leq k(1+\sqrt{5})< 2a+2$$ 
移项后两边平方，得
$$ (2a-k)^2\le5k^2<(2a+2-k)^2  \tag{1}$$ 
接下来是胜负判定原理的证明。
## 证明
以下基于 Beatty 定理证明威佐夫博弈的胜负判定原理：

### 前置定理

*Beatty 定理*：设 $\alpha$，$\beta$ 为正无理数且满足 $\dfrac{1}{\alpha} + \dfrac{1}{\beta} = 1$，则数列 ${\lfloor n\alpha \rfloor}$ 和 ${\lfloor n\beta \rfloor}$ $(n \in \mathbb{N}^+)$构成正整数集的划分。

取 $\alpha = \phi = \dfrac{1+\sqrt{5}}{2}$，$\beta = \phi + 1 = \dfrac{3+\sqrt{5}}{2}$。
首先验证 $\dfrac{1}{\alpha} + \dfrac{1}{\beta} = 1$：
代入 $\phi$ 即得 
$$ \frac{1}{\phi}+\frac{1}{\phi+1}=1$$
由 Beatty 定理，奇异局势可表示为二元组 $(a_k,b_k)=(\lfloor k \times \phi\rfloor,\lfloor k(\phi+1)\rfloor)=(\lfloor k \times \phi \rfloor ,\lfloor k \times \phi \rfloor +k)$

设当前局势为 $(a,b)$（$a \leq b$)，令 $k = b - a$。

先证必要性。

若 $(a,b)$ 是奇异局势，则 $\exists  n \in \mathbb{N}^+$ 使得：
$$ a=\lfloor n \times \phi \rfloor$$
$$ b=a+n$$
此时 $k = b - a = n$，故 $a = \lfloor k\phi \rfloor$。

再证充分性。

若 $a = \lfloor k\phi \rfloor$，则：
$$ k\times \phi-1<\lfloor k \times\phi \rfloor =a \leq k\times \phi$$
由 $b=a+k$ 得 
$$b\leq k\times \phi+k=k(\phi+1)$$
推出
$$b>k\times \phi +k-1=k(\phi+1)-1$$
故 $b = \lfloor k(\phi + 1) \rfloor$，即 $(a,b)$ 是第 $k$ 个奇异局势。

继证等价性。

由定义 $\lfloor k\phi \rfloor = a$ 当且仅当：
$$ a\leq k\times \phi <a+1$$
代入 $\phi = \dfrac{1+\sqrt{5}}{2}$ 得：
$$ a\leq k\times \frac{1+\sqrt{5}}{2}<a+1$$
同乘 $2$，移项得 
$$ 2a-k\leq k\times \sqrt{5} < 2a+2-k$$ 
平方处理（注意 $k>0$ 时函数 $x^2$ 在 $[0,+\infty)$ 值域内单调递增）：
$$(2a-k)^2\leq(k\times \sqrt{5})^2<(2a+2-k)^2$$ 
展开化简，即得在胜负判定原理的不等式 $(1)$。
因此，此不等式等价于 $a = \lfloor k \times\phi \rfloor$ 。
### 代码实现
这个代码其实是上面式子的判定。
```cpp
#include <iostream>
#include <algorithm>
using namespace std;
int main() {
    long long a, b;
    cin >> a >> b;
    if (a == 0 && b == 0) {  // 特判 (0,0) 局面。
        cout << 0 << endl;
        return 0;
    }
    if (a > b) swap(a, b);  
    const long long k = b - a;
    // 计算平方比较的边界值。
    const long long left = (2*a - k) * (2*a - k);
    const long long mid = 5 * k * k;
    const long long right = (2*(a + 1) - k) * (2*(a + 1) - k);
    if (left <= mid && mid < right) {
        cout << 0 << endl;  // 奇异局势，先手必败。
    } else {
        cout << 1 << endl;  // 非奇异局势，先手必胜。
    }
    return 0;
}
```
:::success[Hint]
还有暴力的方法，不过这题数据范围原因不可用。

Powered by $\LaTeX$
