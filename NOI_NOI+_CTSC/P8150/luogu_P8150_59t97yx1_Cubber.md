发现这题没有 $n + 1$ 次操作的题解，来写一下。

## 1

我是交互新手。我不会。

## 2

我是交互不新手。我知道，可以问一些有规律的询问，对比相近的询问，得出更强的信息。

假如询问了 $x = f(l, r)$，$y = f(l, r + 1)$，我们可以得出什么信息。显然原本算在 $x$ 里的数，还算在 $y$ 里。另外 $y$ 里还多了一个数。这个数 $t$ 有两种情况：

- $t$ 就是 $a_r$；
- $t$ 是 $[l, r]$ 中较小值。

一种经典的构造是，询问所有前缀，然后比较观察两个相邻查询能给出什么信息。

手写一些比较随机的 $10$ 左右长度的排列，然后计算 $L$ 数组：

$L_i = f(0, i) - f(0, i - 1)$.

例如：

```
a = [ 6,  9,  3,  7,  1,  8,  2, 10,  4, 11,  5]
L = [ ?,  9,  6,  7,  3,  8,  2, 10,  4, 11,  5]
```

发现 $L$ 和 $a$ 的关系是：把 $a$ 的前缀最小值提取出来，整体右移一格，塞回原数组，得到数组 $L$。

有两个看起来很有用的事情：

- 全局最小值右侧保留不变；
- 全局最小值被覆盖没了，这可以解释第二种查询的必要性。

一个 $37$ 分做法是，再处理出一个 $R$ 数组：

$R_i = f(i, n) - f(i + 1, n)$.

那我们再写出 $R$ 的例子：

```
a = [ 6,  9,  3,  7,  1,  8,  2, 10,  4, 11,  5]
L = [ ?,  9,  6,  7,  3,  8,  2, 10,  4, 11,  5]
R = [ 6,  9,  3,  7,  2,  8,  4, 10,  5, 11,  ?]
```

显然对于 $R$ 和原数组不同的地方就是后缀最小值，与 $L$ 的结论对称。

先把 $L, R$ 相等的位置排除掉，这些位置肯定没动过。

```
L = [ ?,  6,  3,  2,  4,  5]
R = [ 6,  3,  2,  4,  5,  ?]
```

假如我们可以找出全局最小值，则答案用 $R$ 全局最小值左侧、最小值本身、$L$ 全局最小值右侧拼出来。

这时候问题出现了，全局最小值看起来在 $2$ 在 $L, R$ 中的两个位置都有可能。

::::info[确实能构造出来]
```
a_0 = [ 6,  9,  3,  7,  1,  8,  2, 10,  4, 11,  5]
a_1 = [ 6,  9,  3,  7,  2,  8,  1, 10,  4, 11,  5]
```
::::

那都问一下得了，反正两次机会。

这样就是 $2 \cdot n \pm \epsilon$ 次做法。

::::success[$37$ 分代码]
```
map <pii, ll> mem;
int cnt = 0;
ll ask(int l, int r){
    if (l + 1 == r) return 0;
    if (mem.find((pii){l, r}) == mem.end()){
        cnt++;
        mem[{l, r}] = query(l + 1, r);
    }
    return mem[{l, r}];
}
int ask_p(int x){
    return get(x + 1);
}
int n;
int ask_l(int x){
    if (x == 0) return -1;
    return ask(0, x + 1) - ask(0, x);
}
int ask_r(int x){
    if (x == n - 1) return -1;
    return ask(x, n) - ask(x + 1, n);
}

vector <int> recover(int _n){
    n = _n;
    ll lst = 0;
    vector <int> L(n), R(n);
    int pr = 0, pl = n - 1;
    L[pl] = ask_l(pl);
    R[pr] = ask_r(pr);
    while (1){
        if (R[pr] == L[pl]) break;
        if (R[pr] > L[pl]){
            while (R[pr] > L[pl]){
                pr++;
                R[pr] = ask_r(pr);
            }
        } else {
            while (L[pl] > R[pr]){
                pl--;
                L[pl] = ask_l(pl);
            }
        }
    }
    vector <int> res(n);
    for (int i = 0; i < pr; i++) res[i] = R[i];
    for (int i = pl + 1; i < n; i++) res[i] = L[i];
    res[pl] = ask_p(pl);
    res[pr] = ask_p(pr);
    for (int i = pr + 1; i < pl; i++) res[i] = ask_l(i);
    assert(cnt <= n + 1);
    return res;
}
```
::::

## 3

我是联合省选 2026 选手，我会 [排列游戏](https://www.luogu.com.cn/problem/P15652)。

这道题启示我们，假如能找到全局最小值可能的两个位置，只询问 $L$ 右边、$R$ 左边就可以得出答案。这样有希望变成 $1\cdot n$ 的询问次数。

反正迟早都得问 $L$ 右边、$R$ 左边，那我们干脆从 $L$ 右边、$R$ 左边开始问，问到中间就停止。由于中间位置是全局最小值，和值有关系，那我们让 $L, R$ 从大往小问。

具体流程大致是，最初另 $p_L = n - 1, p_R = 0$，谁的前/后缀最小值大，就扩展谁，直到前/后缀最小值大小关系反过来。一直挪到 $L_{p_L} = R_{p_R}$，说明到两个全局最小值可能的位置了。

$p_L$ 和 $p_R$ 本身用第二种询问问一下，$p_L$ 到 $p_R$ 之间随便用 $L$ 或者 $R$ 问一下就行了。

下面给出上面数据在这个算法中的流程：

```
a = [ 6,  9,  3,  7,  1,  8,  2, 10,  4, 11,  5]
L = [ ?,  9,  6,  7,  3,  8,  2, 10,  4, 11,  5]
R = [ 6,  9,  3,  7,  2,  8,  |, 1|,  |, 1|,  |]
      ↑   |   |   |   |       |   |   |   |   ↑
          ↑   |   |   |       |   |   |   |   ↑
              ↑   |   |       |   |   |   |   ↑
              ↑   |   |       |   |   |   ↑
              ↑   |   |       |   |   ↑
              ↑   |   |       |   ↑
              ↑   |   |       ↑
                  ↑   |       ↑
                      ↑       ↑
                      pL      pR
```

~~算了我承认这个数据不是随的，是我构造的。但是不影响发现上面结论。~~

这样只需要 $1 \cdot n \pm \epsilon$ 次。实测 $\epsilon = 1$。

::::success[$100$ 分做法]
```
map <pii, ll> mem;
int cnt = 0;
ll ask(int l, int r){
    if (l + 1 == r) return 0;
    if (mem.find((pii){l, r}) == mem.end()){
        cnt++;
        mem[{l, r}] = query(l + 1, r);
    }
    return mem[{l, r}];
}
int ask_p(int x){
    return get(x + 1);
}
int n;
int ask_l(int x){
    if (x == n - 1) return -1;
    return ask(x, n) - ask(x + 1, n);
}
int ask_r(int x){
    if (x == 0) return -1;
    return ask(0, x + 1) - ask(0, x);
}

vector <int> recover(int _n){
    n = _n;
    ll lst = 0;
    vector <int> L(n), R(n);
    int pr = 0, pl = n - 1;
    L[pl] = ask_l(pl);
    R[pr] = ask_r(pr);
    while (1){
        if (R[pr] == L[pl]) break;
        if (R[pr] > L[pl]){
            while (R[pr] > L[pl]){
                pr++;
                R[pr] = ask_l(pr);
            }
        } else {
            while (L[pl] > R[pr]){
                pl--;
                L[pl] = ask_r(pl);
            }
        }
    }
    vector <int> res(n);
    for (int i = 0; i < pr; i++) res[i] = R[i];
    for (int i = pl + 1; i < n; i++) res[i] = L[i];
    res[pl] = ask_p(pl);
    res[pr] = ask_p(pr);
    for (int i = pr + 1; i < pl; i++) res[i] = ask_l(i);
    assert(cnt <= n + 1);
    return res;
}
```
::::

## 4

我是出题人，喜欢我的卡空间卡值域吗。

题面没说，但是看起来 $a$ 的值域超过了 `int`，需要 `unsigned int` 或者 `uint32_t`。

下发下发 `lib.cpp` 第六行的 `std::vector<int> recover(int n);` 应该是有误，应该是 `std::vector<uint32_t> recover(int n);`。

为了写代码方便，可以写记忆化查询。但是用 `map <pair <int, int>, uint64_t>` 空间会爆，然后你还会被出题人警告 `Don't cheat.`。
