# 前言

看到机房的同学都在水题解于是跟着混一篇，~~虽然这题是我帮他调的。~~

# 简要题意

初始有一个人在**唯一最高**的点，每次可选择走向一个高度更低的点，也可以选择走向一个高度相同的点。但是只能在同一高度停留最多两次。每次移动有代价，假设从 $i$ 到 $j$，代价为 $|i-j|$，求到**唯一最低**点的期望代价。

# 题解

考虑倒着 dp。考虑每次可以从哪些地方转移。这道题状态其实挺明显的，我们设 $f_{i,0/1}$ 表示在 $i$ 点，并且之前没有/有在此高度停留时的代价。

如果不能从相同高度转移，就有：

$$
f_{i,1}={\sum\limits_{h_j<h_i}f_{j,0}+|i-j|\over cnt_{h_i-1}}
$$

否则，有：

$$
f_{i,0}={\sum\limits_{h_j<h_i}\left(f_{j,0}+|i-j|\right)\sum\limits_{h_j=h_i,i\neq j}\left(f_{j,1}+|i-j|\right)\over cnt_{h_i}-1}
$$

其中 $cnt_{i}$ 表示高度小于等于 $i$ 的点个数。下面解释式子，考虑一个点所在高度之前没有走过，现在第一次到就可以选择向下走或者在此高度停留，于是就有两种情况；否则只能向下走。

于是按高度从低到高 dp 即可。但是暴力转移显然过不去，所以你需要将点分类，对于左边和右边的点分别转移。把式子写开后你会发现需要支持快速维护区间点个数以及区间和，于是树状数组启动！

# 代码实现技巧

作为一发过并且最优解（目前）比第二名快 0.5s 我还是有发言权的。~~现在 rk2是机房同学看的我的代码写的/fn~~

首先就是对于需要处理的偏序关系通常用 ```vector``` 桶排序然后枚举 ```vector``` 里面的东西比较方便，并且能少一只 $\log$。


然后每次考虑先转移 $f_{i,1}$ 因为转移 $f_{i,0}$ 需要用它。对于树状数组我直接开的两棵，一棵维护点数一棵维护区间和。

差不多就这样了，具体可见代码。

# 代码

```cpp
int n, a[N], b[N], tot;
int f[N][2];
vector < int > h[N];
int sum, cnt;
struct tree{
    int t[N];
    inline void upd(int x, int y){for(; x <= n; x += x & - x)t[x] = Add(t[x], y);}
    inline int qry(int x){int s = 0; for(; x; x -= x & - x)s = Add(s, t[x]); return s;}
    inline int ask(int l, int r){return l > r ? 0 : Sub(qry(r), qry(l - 1));}
}ts, tc;

const string FileName = "";
signed main(){
    n = rd(); for(int i = 1; i <= n; ++i)a[i] = b[i] = rd();
    sort(b + 1, b + 1 + n); tot = unique(b + 1, b + 1 + n) - b - 1;
    for(int i = 1; i <= n; ++i)a[i] = lower_bound(b + 1, b + 1 + tot, a[i]) - b, h[a[i]].push_back(i);
    cnt = h[1].size(); for(int i : h[1])ts.upd(i, i), tc.upd(i, 1);
    for(int ht = 2; ht <= tot; ++ht){
        int tmp = 0;
        for(int i : h[ht]){
            int tl = Sub(Mul(i, tc.ask(1, i)), ts.ask(1, i)), tr = Sub(ts.ask(i, n), Mul(i, tc.ask(i, n)));
            f[i][1] = Mul(Add(Add(tl, tr), sum), Inv(cnt)); tmp = Add(tmp, f[i][1]);
        }
        for(int i : h[ht])ts.upd(i, i), tc.upd(i, 1); cnt += h[ht].size();
        for(int i : h[ht]){
            int tl = Sub(Mul(i, tc.ask(1, i - 1)), ts.ask(1, i - 1)), tr = Sub(ts.ask(i + 1, n), Mul(i, tc.ask(i + 1, n)));
            f[i][0] = Mul(Add(Add(tl, tr), Add(sum, Sub(tmp, f[i][1]))), Inv(cnt - 1));
        }
        for(int i : h[ht])sum = Add(sum, f[i][0]);
    }
    cout << f[h[tot][0]][0];
    return 0;
}
```
