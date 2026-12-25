# P14530 [RMI 2018] 密码 / Password 题解

## statement

这是一道交互题。

交互库有一个隐藏的长度为 $N$，字符集为前 $S$ 个小写字母的字符串。你每次可以询问一个长度不超过 $N$，字符集为前 $S$ 个小写字母的字符串，交互库会返回你询问的串的最长合法前缀长度。一个串合法当且仅当这个串是原串的子序列。你需要在不超过 $50000$ 次询问内得到目标串。

$N\le5000,S\le 26$。

## solution

假设我们已经得到两个**字符集的不交子集**所对应的子序列 $S_1, S_2$（如果看不懂这句话，可以看下文对特殊子序列的解释），如果我们能在 $O(|S_1|+|S_2|)$ 次询问内归并这两个子序列，那么我们就能用下面这个过程求解原问题：

- 首先我们可以用 $S-1$ 次询问得到每种字符的出现次数，从而我们将原串划分成了 $S$ 个子序列。

- 设我们当前有 $k$ 个子序列要处理。我们归并 $S_{2i-1}, S_{2i}$，将得到的字符串放到下一层。如果 $k$ 是奇数，则将最后一个子序列直接放到到下一层。

- 每一层 $k$ 将减半，从而只有 $O(\log k)$ 层。而第 $i$ 个串在每一层至多只会参与合并一次，从而它贡献的操作次数为 $O(|S_i|\log S)$ 级别，总操作次数就是 $O(N \log S)$。

那么现在我们只需要归并两个**特殊**的子序列 $S_1,S_2$。这里的特殊是指：一种字符要么不出现，要么它的所有出现位置都包含在这个子序列中。例如：原串为 `aabaca`，我们最初有 `aaaa`，`b`，`c` 这样的三个子序列，然后归并前两个，得到 `aabaa`，最后得到 `aabaca`。我们并不会遇到像 `aab` 这种不完整的子序列。

考虑去逐位确定答案：

我们维护这两个子序列归并后的前缀，初始为空串。

首先询问 $S_1$ 的第一个字符和整个 $S_2$ 拼起来的串。如果答案为 $1+|S_2|$，这就说明 $S_1$ 的第一个字符比 $S_2$ 要先出现，从而归并后的结果的第一个字符就是 $S_1$ 的第一个字符，否则是 $S_2$ 的第一个字符。

接下来的操作是类似的，不妨设第一个字符来自 $S_1$。我们去归并 $S_1$ 的剩余部分与 $S_2$，但与之前不同的是，我们每次询问最前面要加上目前已经确定的结果前缀。

考虑这个例子：最终答案为 `acacbd`，我们要归并 `aab, ccd` 这两个序列。

- 首先询问 `a+ccd`，答案为 $4$，目前确定的前缀为 `a`。
- 然后询问 `a+a+ccd`，答案不为 $5$，说明下一个字符为 `c`，目前确定的前缀为 `ac`。
- 再询问 `a+c+a+cd`，答案为 $5$，则目前确定的前缀为 `aca`。
- 后面我们将会询问 `a+c+a+b+cd`，`a+c+a+c+b+d`，不展开讲解了。

这样我们就实现了归并操作。

另外，这个题也有一个类似霍夫曼树的做法，即每次取出长度最小和次小的两个子序列归并，复杂度同样是 $O(N\log S)$，理论操作次数比上面那个做法要优一些。

下面分别给出两种做法的实现。

```c++
string merge(string res, string x, string y) {
    if (x == "" || y == "")
        return x + y;
    string t = res;
    t += x[0];
    t += y;
    if (query(t) == sz(t)) {
        return x[0] + merge(res + x[0], x.substr(1, sz(x) - 1), y);
    } else {
        return y[0] + merge(res + y[0], x, y.substr(1, sz(y) - 1));
    }
}

string guess(int n, int s) {
    vector<string> h;
    for (int i = 0; i < s; i++) {
        string t;
        for (int j = 0; j < n; j++)
            t += char('a' + i);
        int o = query(t);
        if (o) {
            string res;
            for (int j = 0; j < o; j++)
                res += char('a' + i);
            h.emplace_back(res);
        }
    }
    while (sz(h) > 1) {
        vector<string> nxt;
        for (int i = 0; i < sz(h) - 1; i += 2) {
            string x = h[i], y = h[i + 1];
            string res = merge("", x, y);
            nxt.pb(res);
        }
        if (sz(h) % 2 == 1) {
            nxt.pb(h.back());
        }
        h = nxt;
    }
    return h.front();
}
```

```c++
// 类似霍夫曼树做法
string merge(string res, string x, string y) {
    if (x == "" || y == "") return x + y;
    string t = res;
    t += x[0];
    t += y;
    if (query(t) == sz(t)) {
        return x[0] + merge(res + x[0], x.substr(1, sz(x) - 1), y);
    } else {
        return y[0] + merge(res + y[0], x, y.substr(1, sz(y) - 1));
    }
}

string guess(int n, int s) {
    auto cmp = [](const string& x, const string& y) {
        return sz(x) > sz(y);
    };
    priority_queue<string, vector<string>, decltype(cmp)> pq(cmp);
    for (int i = 0; i < s; i++) {
        string t; 
        for (int j = 0; j < n; j++) t += char('a' + i);
        int o = query(t);
        if (o) {
            string res;
            for (int j = 0; j < o; j++) res += char('a' + i);
            pq.emplace(res);
        }
    }
    while (sz(pq) > 1) {        
        string x = pq.top(); pq.pop();
        string y = pq.top(); pq.pop();
        string res = merge("", x, y);
        pq.emplace(res);
    }
    return pq.top();
}
```
