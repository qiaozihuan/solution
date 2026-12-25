首先感谢@[Reunite](https://www.luogu.com.cn/user/377760)的分享和@[qczrz6v4nhp6u](https://www.luogu.com.cn/user/654546)题解中的压位树状数组。

## 题意

去掉题目背景即为题意简述。

## 思路

以下记 $ \sum m_i $ 为 $ M $。

首先有一种很显然的暴力。对于每个询问，暴力计算答案。时间复杂度 $ O ( n m \log_2 n ) $。

稍加思考即可想到另一个暴力。预处理每个数对 $ a_{1...n} $ 的贡献，前缀和得出答案。时间复杂度 $ O ( n^2 + m M ) $。

~~因为这是 Ynoi~~，考虑序列分块。这部分上面提到的大佬已经讲的很清楚了。

对于整块贡献，即整块-整块、整块-散块、散块-整块的贡献。

预处理出该块对前 $ i $ 个元素的贡献。此处应对每个值预处理块中比它大的元素个数，**不能树状数组**，否则整块复杂度会多一个 $ \log_2 n $。

对于每个整块 $ [ L , R ] $，钦定其贡献为块前方（与块无交）的区间总贡献，加上块后方（与块无交）的区间散块部分的贡献。

稍加思考即可发现这样不会算重，时间复杂度 $ O( \frac{ n^2 + n M }{ B } ) $。

对于散块，树状数组暴力算即可，时间复杂度 $ O( B M \log_2 n ) $。

取块长为 $ O( \sqrt{ \frac{ n^2 + n M }{ M \log_2 n } } ) $ 即可取到最优复杂度 $ O( \sqrt{ ( n^2 M + n M^2 ) \log_2 n } ) $，假设 $ n $ 与 $ M $ 同阶，即为 $ O( n \sqrt{ n \log_2 n } ) $，实际块长应根据常数调整。

## 卡常

如果你写好上面这些，过了样例，提交。就会发现你 $ \textcolor{#052242}{TLE} $ 了。因为这是 Ynoi，所以请注意你的常数。

首先存询问把 `vector` 改为 `new` 动态分配空间，**最后不要忘记 `delete`**。

### 压位树状数组

上面是小卡常，这个能把单次树状数组查询次数减少 $ 6 $。

把下标 $ x $ 的最后 $ 6 $ 位（设为 $ y $）压入一个 `unsigned long long` 中保存。`unsigned long long` 的第 $ i $ 位表示 $ y = i $ 时的值。查询时直接 `__builtin_popcountll(s&(1ull<<(y+1))-1）)`（`s` 为 `unsigned long long` 变量）查询后 $ y $ 位的和。

### 清空优化

树状数组清空如果当前值为 $ 0 $ 时直接退出。

树状数组代码如下：

```cpp
namespace BIT{
    int s[500005];
    ull b[500005];
    inline void modify(int i){
        b[i>>6]|=1ull<<(i&63),i>>=6,i++;
        while(i<=n_6) ++s[i],i+=lb(i);
    }
    inline void erase(int i){
        b[i>>=6]=0,i++;
        while(i<=n_6&&s[i]) s[i]=0,i+=lb(i);
    }
    inline uint query(int i){
        int res=__builtin_popcountll(b[i>>6]&(((i&63)==63?0:(1ull<<((i&63)+1)))-1));
        i>>=6;
        while(i) res+=s[i],i-=lb(i);
        return res;
    }
}
```

然后改改块长应该就能过了。

## 代码

完整代码：根据 Ynoi 传统隐藏。

对拍：[数据生成器](https://www.luogu.com.cn/paste/4tfuhoa7)，[暴力代码](https://www.luogu.com.cn/paste/v3j266qw)。
