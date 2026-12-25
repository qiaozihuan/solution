## 思路

**本题解默认读者已经知晓了如何对分数取模。**

### 1 期望值

可以把随机开阀和选块的过程看成：在所有区间 $[L,R]$ 上，以某个概率 $p([L,R])$ 选中该区间，然后取它的平均值。

按线性期望，把期望值写成对每个位置 $i$ 的加权和：
$
\mathbb{E} = \sum_{i=1}^{n} a_i \cdot c_i
$

其中 $c_i$ 是“位置 $i$ 的高度 $a_i$ 以何种权重进入最终**被抽中块的平均值**”的期望系数。

即：每个包含 $i$ 的区间贡献 $\dfrac{1}{\text{长度}}$，按被选中概率加权。

---

### 2 区间被选中的概率

随机开阀等价于每个阀门独立等概率开或关，一共 $2^{\,n-1}$ 种方案；形成若干连通块（记个数为 $K$）后，再**均匀**从这 $K$ 个块中随机抽 1 个。

记一个区间长度为 $l$。把长度为 $l$ 的区间分两类：

- **贴边区间**（触到左端或右端）；  
- **内部区间**（两端都不在边界）。

下面计算 $p([L,R])$。一个方案的块数 $K$ 等于关着的阀门个数 $+1$。

如果下面的内容看不下去，建议尽量看看下面的每个变量和函数是什么意思，过程可以暂时跳过，然后直接看 Code，会更好理解。

#### 2.1 贴边区间的概率

以左端贴边 $[1,l]$ 为例（右端同理）：

- 必要条件：区间内部的 $l-1$ 个阀门全开；右侧边界阀门（第 $l$ 个）关闭。
- 其余还剩 $t=n-l-1$ 个阀门（都在区间外），随便开关。设这 $t$ 个里恰好有 $x$ 个关闭，则**总关闭数**为 $1 + x$，于是连通块的个数
  $
  K \;=\; (1+x) + 1 \;=\; x+2.
  $
- 这类外侧配置有 $\binom{t}{x}$ 种；每个完整方案的概率都是 $2^{-(n-1)}$；而“从 $K$ 个块均匀抽 1 个”的权重是 $1/K$。

把外侧所有可能性累加：
$
p([1,l]) \;=\; 2^{-(n-1)} \sum_{x=0}^{t} \binom{t}{x}\,
$

记
$
S_2(t)\;=\;\sum_{x=0}^{t} \binom{t}{x}\,\frac{1}{x+2}.
$
则**每个**贴边长度 $l$ 区间的“被选中概率”就是 $2^{-(n-1)} S_2(t)$。

把“均匀取平均值 $\frac{1}{l}$”并进去，定义
$
B[l]\;=\;\frac{S_2(n-l-1)}{l}.
$

#### 2.2 内部区间的概率

取一个内部区间 $[L,R]$（$1<L$ 且 $R<n$，长度 $l$）：

- 必要条件：区间内部 $l-1$ 个阀门全开；两侧边界阀门 $L-1$、$R$ 关闭（共 2 个）。  
  这 $l+1$ 个阀门状态被固定。
- 剩下在区间外的阀门个数 $t=n-l-2$。若其中有 $x$ 个关闭，则
  $
  K \;=\; (2+x)+1 \;=\; x+3.
  $
- 同理累加：
$
p([L,R]) \;=\; 2^{-(n-1)} \sum_{x=0}^{t} \binom{t}{x}\,\frac{1}{x+3},
\qquad t=n-l-2.
$
记
$
S_3(t)\;=\;\sum_{x=0}^{t} \binom{t}{x}\,\frac{1}{x+3}.
$
定义
$
A[l]\;=\;\frac{S_3(n-l-2)}{l}.
$

> 小结：$A[l]$、$B[l]$ 是“长度为 $l$ 的内部/贴边区间被选中后，均匀取平均对**单个位置**的贡献权重”（不含 $2^{-(n-1)}$ 的总归一因子）。

---

### 3 求和

我们需要 $S_2(t)$ 与 $S_3(t)$ 的闭式。只用二项式恒等式即可。

**常用恒等式**：

1) $\displaystyle \sum_{y=0}^{n}\binom{n}{y}=2^n$，  
2) $\displaystyle \sum_{y=0}^{n} y\binom{n}{y}=n\,2^{\,n-1}$，  
3) $\displaystyle \sum_{y=0}^{n}\frac{\binom{n}{y}}{y+1}=\frac{2^{\,n+1}-1}{n+1}$
（因为 $\displaystyle \frac{\binom{n}{y}}{y+1}=\frac{1}{n+1}\binom{n+1}{y+1}$），  
4) $\displaystyle \sum_{y=1}^{n}\frac{\binom{n}{y}}{y}=\frac{1}{n}\sum_{y=1}^{n}\binom{n-1}{y-1}=\frac{2^{\,n-1}}{n}$（用 $\binom{n}{y}=\frac{n}{y}\binom{n-1}{y-1}$）。

#### 3.1 求 $S_2(t)$

把
$
S_2(t)=\sum_{x=0}^{t}\frac{\binom{t}{x}}{x+2}
$
变形。

利用
$
\binom{t}{x}=\frac{x+1}{t+1}\binom{t+1}{x+1}
\quad\Rightarrow\quad
\frac{\binom{t}{x}}{x+2}=\frac{1}{t+1}\left(1-\frac{1}{x+2}\right)\binom{t+1}{x+1}.
$

于是
$
S_2(t)=\frac{1}{t+1}\!\left(\sum_{x=0}^{t}\binom{t+1}{x+1}-\sum_{x=0}^{t}\frac{\binom{t+1}{x+1}}{x+2}\right)
=\frac{1}{t+1}\!\left((2^{\,t+1}-1)-\Big(\sum_{y=1}^{t+1}\frac{\binom{t+1}{y}}{y+1}\Big)\right).
$

再用恒等式 3 得
$
S_2(t)=\frac{1}{t+1}\!\left(2^{\,t+1}-\frac{2^{\,t+2}-1}{t+2}\right)
=\frac{t\,2^{\,t+1}+1}{(t+1)(t+2)}.
$

#### 3.2 求 $S_3(t)$

用
$
\binom{t}{x}=\frac{(x+2)(x+1)}{(t+2)(t+1)}\binom{t+2}{x+2},
$

则
$
S_3(t)=\frac{1}{(t+1)(t+2)}\sum_{x=0}^{t}\binom{t+2}{x+2}\,\frac{(x+2)(x+1)}{x+3}.
$

令 $y=x+2$（范围 $2\le y\le t+2$），并把
$
\frac{y(y-1)}{y+1}=y-2+\frac{2}{y+1}
$
代入，三段分别用常用恒等式 1、2、3即可得到
$
S_3(t)=\frac{2^{\,t+1}(t^2+t+2)-2}{(t+1)(t+2)(t+3)}.
$

---

### 4 $c_i$

把长度 $l$ 的**所有区间**（无论贴边与否）都先按“内部权重” $A[l]$ 计一遍，再对**贴边**多出来/少出来的部分用
$
D[l]=B[l]-A[l]
$
做一次“修正”（谁贴边，谁就多加一个 $D[l]$）。

于是
$
c_i \;=\; 2^{-(n-1)}\!\left(
\underbrace{\sum_{l=1}^{n-1} A[l]\cdot \#\{\text{长度 }l\text{ 且包含 }i\text{ 的区间}\}}_{\text{把所有区间先当成“内部”}}
\;+\;\underbrace{\sum_{l=i}^{n-1} D[l]}_{\text{左侧可能贴边}}
\;+\;\underbrace{\sum_{l=n-i+1}^{n-1} D[l]}_{\text{右侧可能贴边}}
\;+\;\frac{1}{n}
\right).
$
最后的 $\frac{1}{n}$ 来自“长度 $n$ 的整段只有 1 个，平均值对每个位置等分”。

现在只差一个计数：**长度为 $l$ 且包含 $i$ 的区间个数**。这是纯计数问题，答案是一个**三段式**：
设
$
j_1=\min(i,\,n-i+1),\qquad j_2=\max(i,\,n-i+1).
$
则
$
\#\{\text{长度 }l\text{ 且包含 }i\}
=\begin{cases}
l, & 1\le l\le j_1,\\
j_1, & j_1<l\le j_2,\\
n-l+1, & j_2<l\le n-1.
\end{cases}
$
理由：一个长度为 $l$ 的区间由起点 $s$ 决定，需满足 $1\le s\le n-l+1$ 且 $s\le i\le s+l-1$。数一数符合的 $s$ 的个数即可得到上式。

把三段分别记为 $w_1,w_2,w_3$，并预处理前缀和
$
\text{sumA}[l]=\sum_{x\le l} A[x],\qquad
\text{sumAi}[l]=\sum_{x\le l} xA[x],\qquad
\text{sumD}[l]=\sum_{x\le l} D[x],
$
就有
- $w_1=\sum_{l=1}^{j_1} lA[l]=\text{sumAi}[j_1]$；
- $w_2=\sum_{l=j_1+1}^{j_2} j_1 A[l]=j_1\big(\text{sumA}[j_2]-\text{sumA}[j_1]\big)$；
- $w_3=\sum_{l=j_2+1}^{n-1} (n-l+1)A[l]
=(n+1)\!\!\sum_{l>j_2} A[l]-\!\!\sum_{l>j_2} lA[l]
=(n+1)\big(\text{sumA}[n-1]-\text{sumA}[j_2]\big)-\big(\text{sumAi}[n-1]-\text{sumAi}[j_2]\big)$。

边界修正两条“尾和”就是
$
\text{wh}=\big(\text{sumD}[n-1]-\text{sumD}[i-1]\big)+\big(\text{sumD}[n-1]-\text{sumD}[n-i]\big).
$

因此
$
c_i \;=\; 2^{-(n-1)}\!\left(
w_1+w_2+w_3+\text{wh}+\frac{1}{n}
\right),
$
答案为 $\displaystyle \sum_{i=1}^n a_i\,c_i$（全程取模）。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

static const int MOD = 998244353;
#define ll long long

int addm(int a,int b){ a+=b; if(a>=MOD) a-=MOD; return a; }
int subm(int a,int b){ a-=b; if(a<0) a+=MOD; return a; }
int mulm(ll a,ll b){ return int((a*b)%MOD); }

int pow_mod(ll a,ll e){
    ll r=1%MOD; a%=MOD;
    while(e){
        if(e&1) r=(r*a)%MOD;
        a=(a*a)%MOD; e>>=1;
    }
    return int(r);
}

int main(){
    int n; 
    cin>>n;
    vector<int> a(n+1,0);
    for(int i=1;i<=n;i++){
        long long x; cin>>x;
        a[i] = int(x%MOD);
    }

    // 预处理2^k 与所有小整数逆元 inv[x]
    vector<int> pow2(n+5,1);
    for(int i=1;i<n+5;i++) pow2[i] = addm(pow2[i-1], pow2[i-1]); // 2 * prev

    vector<int> inv(n+5,1); // inv[x] = x^{-1} mod MOD (1<=x<=n+4)
    for(int i=2;i<=n+4;i++){
        inv[i] = mulm(MOD - MOD/i, inv[MOD%i]);
    }

    // 2^{-(n-1)} ：要么 pow_mod(2, n-1) 再取逆，要么 (2^{-1})^{n-1}
    int inv2 = inv[2];
    int norm = pow_mod(inv2, n-1);      // 2^{-(n-1)}
    int inv_n = inv[n];                 // 1/n

    // 预计算 A[l], B[l], D[l]
    // A 存储，B存储
    // A/B 仅定义到 l = n-1，l = n 的整段用 +1/n 单独处理
    vector<int> A(n,0), B(n,0), D(n,0);

    for(int l=1; l<=n-1; ++l){
        // 贴边
        int t1 = n - l - 1;              // 外侧可自由开/关的阀门数（贴边）
        // f1(t) = ( 2^{t+1} * t + 1 ) / ( (t+1)(t+2) )
        int num1 = addm( mulm(pow2[t1+1], t1%MOD), 1 );
        int inv_den2 = mulm(inv[t1+1], inv[t1+2]);   // 1/((t+1)(t+2))
        int f1 = mulm(num1, inv_den2);
        B[l] = mulm(f1, inv[l]);         // B[l] = f1 / l

        // 内部
        if(l <= n-2){
            int t2 = n - l - 2;          // 外侧可自由开/关的阀门数（内部）
            // f2(t) = ( 2^{t+1}*(t^2+t+2) - 2 ) / ( (t+1)(t+2)(t+3) )
            int tm = t2 % MOD;
            int quad = int(( (ll)tm*tm + tm + 2 ) % MOD); // t^2 + t + 2
            int num2 = subm( mulm(pow2[t2+1], quad), 2 );
            int inv_den3 = mulm( mulm(inv[t2+1], inv[t2+2]), inv[t2+3] ); //1/((t+1)(t+2)(t+3))
            int f2 = mulm(num2, inv_den3);
            A[l] = mulm(f2, inv[l]);     // A[l] = f2 / l
        }
        D[l] = subm(B[l], A[l]);         // 边界差额
    }

    // ABD 前缀和
    // sumAi 的每一项都会乘上一个 i，后续需要
    vector<int> sumA(n,0), sumAi(n,0), sumD(n,0);
    for(int i=1;i<=n-1;i++){
        sumA[i]  = addm(sumA[i-1],  A[i]);
        sumAi[i] = addm(sumAi[i-1], mulm(A[i], i));
        sumD[i]  = addm(sumD[i-1],  D[i]);
    }

    // 汇总：c_i = ( w(i) + wh(i) + 1/n ) * 2^{-(n-1)} ，答案 = sum a[i]*c_i
    int ans = 0;
    for(int i=1;i<=n;i++){
        // 与两端的“最近距离/最远距离”
        int jl1 = min(i, n - i + 1);
        int jl2 = max(i, n - i + 1);

        // 11 <= l <= jl1   ：x = l   → sumAi[jl1]
        int max1 = min(jl1, n-1);
        int w1 = sumAi[max1];

        // jl1 < l <= jl2 ：x = jl1 → (sumA[jl2]-sumA[jl1]) * jl1
        int max2 = min(jl2, n-1);
        int w2 = 0;
        if(max2 > jl1){
            w2 = mulm(jl1 % MOD, subm(sumA[max2], sumA[jl1]));
        }

        // jl2 < l <= n-1 ：x = n-l+1 → \sum (n+1)A[l] - \sum l*A[l]
        int w3 = 0;
        if(jl2 < n-1){
            int sumA_tail  = subm(sumA[n-1],  sumA[jl2]);
            int sumAi_tail = subm(sumAi[n-1], sumAi[jl2]);
            w3 = subm( mulm((n+1)%MOD, sumA_tail), sumAi_tail );
        }

        int w = addm(addm(w1, w2), w3);

        // 边界修正 wh(i) ：D 的两段尾和
        // 左侧：l >= i → sumD[n-1] - sumD[i-1]
        // 右侧：l >= n - i + 1 → sumD[n-1] - sumD[n - i]
        int left_tail  = subm(sumD[n-1], sumD[i-1]);
        int right_tail = subm(sumD[n-1], sumD[n - i]);
        int wh = addm(left_tail, right_tail);

        // 汇总 c_i 并累加到答案
        // c_i = ( w + wh + 1/n ) * 2^{-(n-1)}
        int ci = addm(addm(w, wh), inv_n);
        ci = mulm(ci, norm);

        ans = addm(ans, mulm(a[i], ci));
    }

    cout << ans << endl;
    return 0;
}
```

~~不过我的方法可能还是太麻烦了QWQ~~
