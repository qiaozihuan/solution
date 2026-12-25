考虑在我们已知位置的情况下求出最小距离：我们令 $u$ 的深度大于等于 $v$ 的深度，则最小距离必然是将 $u$ 向上跳到 $dep_v$，再 $u$ 和 $v$ 一起向上跳到某一深度后横向交汇。

答案必然不可能使 $v$ 向下跳若干层再与 $u$ 横向交汇，因为显然越往下点数就越多，横向交汇的代价也会增大，让 $u$ 向上跳的答案不会比这个更劣。

那么在我们知道 $u$ 和 $v$ 的位置之后，我们可以通过枚举 $u$ 和 $v$ 横向交汇的层数以算出答案，显然这个答案不会超过 $dep_u + dep_v$，所以横向交汇的代价不会超过 $2 \times 10 ^ 5$。

那么现在我们发现题目所给的位置表示方式太复杂了，考虑可以将表示位置的形式简化为一个只由 $1$ 和 $2$ 组成的序列。我们考虑朴素维护简化的过程：

- 遇到一个 $\text{1}$：在新序列中加入一个 $\text{1}$；

- 遇到一个 $\text{2}$：在新序列中加入一个 $\text{2}$；

- 遇到一个 $\text{U}$：去掉新序列中最后一个数；

- 遇到一个 $\text{L}$：找到最后一次出现 $\text{2}$ 的位置，我们将其记为 $pos$，则反转 $[pos, len]$。（$len$ 表示目前新序列的长度。）

- 遇到一个 $\text{R}$：找到最后一次出现 $\text{1}$ 的位置，我们将其记为 $pos$，则反转 $[pos, len]$。（$len$ 表示目前新序列的长度。）

我们发现对于 $\text{L}$ 和 $\text{R}$ 的操作不是平凡的，这里我介绍 $\text{L}$ 操作的做法，另一个同理。

观察性质得到：必然是修改最后两个连续颜色段 $22 \dots 2211 \dots 1 \Rightarrow 22 \dots 2122 \dots 2$。我们只维护连续颜色段就可以做到 $\mathcal{O}(1)$ 修改了。

具体地说：我们用 `vector<pair<int, int> v` 存储每个连续颜色段的颜色和长度。`add(x, num)` 表示在序列背后加入 num 个 x，`del()` 表示删除颜色段中最后一个字母。

维护颜色段代码如下：

```cpp
auto add = [&](int x, int num) -> void
{
    if(v.empty()) return void(v.emplace_back(x, num));// 特判颜色段为空，v.back()会RE
    if(v.back().first == x) v.back().second += num;// 和最后一段颜色相同，直接合并
    else v.emplace_back(x, num);// 和最后一段颜色不同，新建一段
};
auto del = [&]() -> void{if(--v.back().second == 0) v.pop_back();};// 最后一段删空了，去掉最后一段。

for(int i(1); i <= n; i++)
{
    if(ch[i] <= '2') add(ch[i] - '0', 1);// 加入到最后
    if(ch[i] == 'U') del();// 去掉最后一个
    if(ch[i] == 'L') 
    {
        if(v.back().first == 2) {del(); add(1, 1); continue;}// 特判
        int num(v.back().second); v.pop_back();// 翻转最后一段
        del(), add(1, 1), add(2, num);// 翻转最后一个1
    }
    if(ch[i] == 'R')
    {
        if(v.back().first == 1) {del(); add(2, 1); continue;}// 特判
        int num(v.back().second); v.pop_back();// 翻转最后一段
        del(), add(2, 1), add(1, num);// 翻转最后一个2
    }
}

n = 0;
for(auto [x, y] : v) for(int i(1); i <= y; i++) a[++n] = x - 1;// 根据颜色段算出新序列。
```

计算最小距离代码如下：

```cpp
int num(n[0] + n[1]), ans(n[0] + n[1]), posa(1), posb(1);
// num表示向上跳到第i层的代价，ans表示最小距离
for(int i(1); i <= min(n[0], n[1]); i++)
{
    posa = (posa << 1) + a[0][i];
    posb = (posb << 1) + a[1][i];
    int mn(min(posa, posb)); posa -= mn, posb -= mn;
    if(abs(posb - posa) > ans) break;// 横向移动的距离不会超过 dep_u + dep_v
    num -= 2;
    ans = min(ans, num + abs(posb - posa));
}
cout << ans << "\n";
```

顺带提一嘴，这题数据太水了，容易发现这份[代码](https://www.luogu.com.cn/paste/k76yqf2n)的时间复杂度是 $O(N ^ 2)$ 级别的，但是它[跑过了](https://www.luogu.com.cn/record/135031148)。。。
