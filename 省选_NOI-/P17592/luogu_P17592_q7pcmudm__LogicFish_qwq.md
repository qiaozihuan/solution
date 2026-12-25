:::info[引用自 Phigros]
> 你也许也意识到了这件事。  
> 旅船是掩盖未来的虚像，战车正指引着我们的命运。  
> 硬币掷出以后，正逆的转换从未停止。  
> 前方是毁灭亦是重生。

（但其实这个放在 Retribution 里更好吧？）  
本以为 Ver. 2 只会比 Ver. 1 难一点点的，没想到是**亿**点点啊……
:::
## 题意简述
给出二进制数 $x$，给出操作 $y\gets y \pm \operatorname{lowbit}(y)$，求出有多少个 $y$，在**至多** $k$ 次操作之后能得到 $x$。
## 思路
顺着 [Ver. 1](https://www.luogu.com.cn/problem/P17591) 的思路，我们还是先想想怎么构造 $y$，再考虑怎么数出来多少个。以下定义 $\operatorname{lowbit}(x)=2^{p}$，即 $x$ 的最低位 $1$ 在第 $p$ 位。  
### 构造数字
依旧是，$\operatorname{lowbit}$ 的重要性质：在经过 $\pm \operatorname{lowbit}$ 之后**最低位的 $\bm{1}$ 一定会变成 $\bm{0}$**。因此，每一次执行 $\pm \operatorname{lowbit}$ 之后，最低位的 $1$ 只可能往后移（$\operatorname{lowbit}$ 变大）。  
如果从 $y$ 推到 $x$ 不太好处理（我们也不知道 $y$ 具体是啥），不妨**正难则反**，从 $x$ 反推到 $y$。  
所以结论是：所有的操作，只会影响 $x$ 最低位的 $1$，以及后面的一串 $0$。为什么？  
:::info[证明]{open}
其实不难说明。  
假设 $\operatorname{lowbit}(x)=2^{p}$。  
$y$ 在推到 $x$ 的过程中，$\operatorname{lowbit}(y)$ 是严格递增的，最终应该停在 $2^{p}$。我们把每一步的“最低位 $1$”的位置记下来，应该是这样的：
$$
b_{0}\lt b_{1}\lt b_{2}\lt\cdots\lt b_{t}=p
$$
此时，一旦到达 $p$ 之后再次进行操作，最低位 $1$ 就一定会越过 $p$，而且再也不会回到 $p$。  
但是我们要求推出来的结果等于 $x$，故 $\operatorname{lowbit}(y)=\operatorname{lowbit}(x)=2^{p}$。也就是说，最终的最低位**不能**超过 $p$。  
所以，不存在这样的情况，为了得到 $x$，去修改高于 $p$ 位的 $1$。
:::
那还说什么呢，我们直接把 $x$ 高于 $p$ 位的所有东西忽略掉，因为 $y$ 的这些位不能被更改，它们和 $x$ 的对应位一定完全相同。**但是我们需要考虑第 $\bm{p}$ 位**，因为有可能这个 $p$ 上的 $1$ 是由 $y$ 低于 $p$ 的 $1$ 进位过来的，也就是说 $y$ 原本的第 $p$ 位可能是 $0$。  
总之，我们可以把 $x$ 记作 $\overline{A10^{p}}$，表示 $x$ 最低位的 $1$ 在第 $p$ 位，后面有 $p$ 个 $0$，高于第 $p$ 位的我们都不考虑，全部放在前缀 $A$ 里。接下来的所有操作就只和 $\overline{10^{p}}$ 有关了。  
**这个记号会在后文大量出现。**
### 统计数字
看了一眼数据范围后得知，求至多 $k$ 次操作的方案数可以枚举**恰好** $0,1,2,\dots,k$ 次的方案数，然后加起来。  
这里给出一个十分神奇的正难则反：想一想从 $x$ 返回到 $y$，是用的 $\pm \operatorname{lowbit}(y)$。那我们对 $x$ 做 $\pm \operatorname{lowbit}(\bm{y})$ 是什么情况？我们记 $\operatorname{lowbit}(y)=2^{b}$，那么 $b\in [0, p-1]$。记 $x=\overline{A10^{p}}$。  
接下来分类讨论。
- 减法。  
也就是 $x=y-2^{b}$，即 $y=x+2^{b}$。由于 $x$ 低于 $p$ 位的数全是 $0$，因此加上 $2^{b}$ 没有进位。此时 $y=\overline{A10^{p-b-1}10^{b}}$。
- 加法。  
那么 $x=y+2^{b}$，那么 $y=x-2^{b}$。$x$ 低于 $p$ 位的数全是 $0$，所以必然会是一个借位减法，于是 $y=\overline{A01^{p-b}0^{b}}$。

所以我们可以把一次**反向操作**记为 $(b,op)$，表示我们在第 $b$ 位进行了加法（或减法，方向是 $y=x\operatorname{op} 2^{b}$，其中 $op=+/-$）操作（不太清楚这样写是不是合法的，总之用 $op$ 表示这里是加法还是减法）。  
$i$ 次操作就是一个序列：
$$(b_{1},op_{1}),(b_{2},op_{2}),(b_{3},op_{3}),\dots,(b_{i},op_{i})$$
且一定有 $p\gt b_{1}\gt b_{2}\gt b_{3}\gt\cdots\gt b_{i}$（正向操作 $b$ 递增，所以反向操作 $b$ 递减）。  
这里写的都是**反向操作**，我们把它对应到**正向操作**里：
- 反向加等于正向减，这一步操作抹掉了最低位的 $1$。
- 反向减等于正向加，这一步把最低位的 $1$ 往高位挪，如果碰到了 $1$ 还会进位，连续的 $1$ 能进位更多次——从结果来看，就像是最低位的 $1$ 借着连续 $1$“跳”了很远。

还记得吗？我们求的是**恰好** $i$ 次的答案。可是，如果出现了连续的 $1$，一次加法就会把它们全部清空，导致原本这些需要加减的位**没有被操作**。  
所以我们只能选出 $i$ 个**不相邻**的位，再对每个位决定是加还是减。  
不相邻计数的答案（在 $n$ 个中，选出不相邻的 $k$ 个的方案数）是：
$$
\binom{n-k+1}{k}
$$
但是，我们**还需要做一次分类讨论**。  
如果最后一次操作是**正向减**。这时第 $p-1$ 位是多少完全取决于我们之前的选择，因为**正向**减是不会借位的，只会“**抹除**”。所以我们可以在**第 $\bm{0}$ 到第 $\bm{p-1}$ 位，一共 $p$ 位中**，挑选 $i$ 个，方案数是：
$$
\binom{p-i+1}{i}
$$
否则，最后一次操作是**正向加**，这时**反向**在做减法，且一定是借位减法，于是 $p-1$ 这一位只能是 $1$。因此，我们只能是在**第 $\bm{0}$ 到第 $\bm{p-2}$ 位，一共 $p-1$ 位中**，选出不相邻的 $i$ 位。这一部分的方案数是：
$$
\binom{(p-1)-i+1}{i}=\binom{p-i}{i}
$$
但是我们要注意，加法里我们保证了每次都不会有连续进位，因此最低位 $b_{i}$ 需要花费至少 $p-b_{i}$ 次操作才能到 $p$ 位。于是 $p-b_{i}\le k\rArr b_{i}\ge p-k$，所以如果某一个序列包含了 $\left[0,p-k-1\right]$ 中的位，就不能在 $i$ 步解决了。把加减两种情况减去这部分，一共是：
$$
\binom{p-i}{i}+\binom{p-i+1}{i}-\binom{p-k}{i}
$$
同时，这 $i$ 个数每一个都有“加还是减”两种选择，总共是 $2^{i}$ 种，我们乘上去。最后，加上 $y=x$ 的特殊情况——也就是没有任何操作——我们得到了最终的结果：
$$
ans=\boxed{1+\sum_{i=1}^{k'}2^{i}\left(\binom{p-i+1}{i}+\binom{p-i}{i}-\binom{p-k}{i}\right)}
$$
其中 $k'=\min\{k,p\}$（要么最多走 $k$ 步，要么 $p$ 太小不够走 $k$ 步）。  
公式里 $2$ 的次幂、组合数等等都是可以 $\operatorname{O}(1)$ 求解的，所以我们可以以优秀的复杂度通过此题。
## 代码
### 复杂度分析
::cute-table{tuack}
|代码任务|复杂度|备注|
|:-:|:-:|:-|
|预处理|$\operatorname{O}(\max n)$|阶乘、阶乘逆元、$2$ 的次方。|
|输入|$\operatorname{O}(1)$|只考虑单组输入。|
|求答案|$\operatorname{O}(k)$|按公式计算即可。|
|输出|$\operatorname{O}(1)$|同“输入”。|
|单组复杂度|$\operatorname{O}(k)$|未考虑预处理需要的时间复杂度。|
|总复杂度|$\operatorname{O}(\max n+\sum k)$|<|

### Talk is cheap, show me the code.
:::success[AC Code]
```cpp
//Someone tell Vedal there is a problem with my AI.
#include<iostream>
#include<cstdio>
#include<string>
#define int long long
#define rep(v, s, e) for(int v = (s); v <= (e); v++)
#define dec(v, e, s) for(int v = (e); v >= (s); v--)
const int MAXN = 3e3, MOD = 1e9 + 7;
int n, k, ans;
std::string str;
int pw2[MAXN + 5], fac[MAXN + 5], inv_fac[MAXN + 5];
inline int Qpow(int base, int exp), Inv(int x), Chs(int n, int k);
void Init(), PreSolve(), Input(), Solve(), Answer(), AC();
signed main(){
    AC();
    return 0;
}
void Init(){
    std::ios::sync_with_stdio(false),
    std::cin.tie(0),std::cout.tie(0);
    #ifndef ONLINE_JUDGE
    std::freopen("FILE.in" , "r", stdin );
    std::freopen("FILE.out", "w", stdout);
    #endif
    pw2[0] = fac[0] = 1;
    rep(i, 1, MAXN + 2) pw2[i] = (pw2[i - 1] << 1) % MOD;
    rep(i, 1, MAXN + 2) fac[i] = 1ll * fac[i - 1] * i % MOD;
    inv_fac[MAXN + 2] = Inv(fac[MAXN + 2]);
    dec(i, MAXN + 2, 1) inv_fac[i - 1] = 1ll * inv_fac[i] * i % MOD;
}
void AC(){
    Init();
    int T=1;
    std::cin >> T;
    while(T--){
        PreSolve();
        Input();
        Solve();
        Answer();
    }
}
void PreSolve(){
    ans = 0;
}
void Input(){
    std::cin >> n >> k >> str;
}
void Solve(){
    int len = str.size(), p = 0;
    dec(i, len - 1, 0){
        if(str[i] == '1') break;
        p++;
    }
    if(k > p) k = p;
    int res = 0;
    rep(i, 1, k){
        int t = ((Chs(p - i, i) + Chs(p - i + 1, i)) % MOD + MOD - Chs(p - k, i)) % MOD;
        res = (res + pw2[i - 1] * t % MOD) % MOD;
    }
    ans = (1 + res * 2 % MOD) % MOD;
}
void Answer(){
    std::cout << ans << "\n";
}
inline int Qpow(int base, int exp){
    int res = 1;
    while(exp){
        if(exp & 1) res = res * base % MOD;
        base = base * base % MOD, exp >>= 1;
    }
    return res;
}
inline int Inv(int x){
    return Qpow(x, MOD - 2);
}
inline int Chs(int n, int k){
    if(n < 0 || k < 0 || n < k) return 0;
    return fac[n] * inv_fac[k] % MOD * inv_fac[n - k] % MOD;
}
```
:::

目前（截至 $2026$ 年 $10$ 月 $5$ 日），我还是这道题的[最优解](https://www.luogu.com.cn/record/301119094)喵！（虽然为了 $1\operatorname{ms}$ 的速度优化、卡常了一中午喵……）欢迎大家前来挑战！

:::info[闲话]
为了追上 Phigros 的剧情，我特地去复习了第八章，结果发现自己早已忘记冷光是怎么解锁的了……
:::
