凭啥紫啊？请确保你会霍夫曼树（哈夫曼编码）再看这篇题解。

考察你是否理解期望的本质。

一般的题目都是用期望的线性性质来求，但是这个题不需要，你发现 $n$ 只有 $20$，不需要线性的复杂度，于是考虑期望的另一种求法（即离散型随机变量的期望的本质，虽然一般题目都不会要你用这个东西去求期望）：

$$
E(X)=\sum x_i\cdot P(x_i)
$$

其中 $P(x_i)$ 表示事件 $x_i$ 发生的概率，这道题里就是出现每种天气报告的概率。而这个 $x_i$ 是我们给它定的权值，也就是编码长度。

看到这个式子很熟悉了吧，再加上你给它的编码不能有一个是另一个的前缀，自然而然地想到霍夫曼树。

但是直接枚举出所有节点太慢了，$4^{20}$ 跑不动，但是我们确定这个方向是对的，考虑怎么优化。

你发现我们最后其实只关心这个概率，至于序列具体长什么样并不重要。于是可以只枚举一个四元组 $(a,b,c,d)$，表示每种天气分别出现了多少次。至于有多少个满足这个次数的排列是简单的，排列组合可得共 $\frac{n!}{a!b!c!d!}$ 个。

于是一堆概率相同的叶子就可以合并成一个节点一起考虑。单个序列的概率 $P=p_1^a p_2^b p_3^c p_4^d$，有 $cnt$ 个这样的序列，那这个节点的总权重就是 $w = cnt\times P$。我们把 $4^n$ 个叶子压缩成了 $O(n^3)$ 个节点（四元组个数不超过 $\binom{23}3=1771$），现在可以做了。

但是！这个合并后的节点它不是一个叶子，它代表 $cnt$ 个叶子，这 $cnt$ 个叶子自己内部还要先合并一下。

你考虑霍夫曼树合并的规则是什么，显然所有权值为 $x$ 的节点会两两合并，最后可能剩下 $1$ 个，因为我们已经提前知道这些节点的数量了，加速这个过程即可。

然后注意我优先队列里存的并不是一个真实的节点，或者说它把很多权值相同的节点合并了。

这样做叶子数大概是 $O(n^3)$ 的，可以过。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef double db;
typedef long long ll;
const int N = 25;
int n;
db p[4];
ll fac[N];
priority_queue<pair<db, ll>, vector<pair<db, ll>>, greater<pair<db, ll>>> q;
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cout << fixed << setprecision(10);
    cin >> n;
    for(int i = 0; i < 4; i++) cin >> p[i];    
    fac[0] = 1;
    for(int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i;    
    for(int a = 0; a <= n; a++)
    {
        for(int b = 0; b <= n - a; b++)
        {
            for(int c = 0; c <= n - a - b; c++)
            {
                int d = n - a - b - c;
                db cnt = pow(p[0], a) * pow(p[1], b) * pow(p[2], c) * pow(p[3], d);
                if(cnt > 0) q.push({cnt, fac[n] / (fac[a] * fac[b] * fac[c] * fac[d])});
            }
        }
    }
    db ans = 0;
    while(q.size() > 1 || (q.size() == 1 && q.top().second > 1))
    {
        auto [cnt1, w1] = q.top(); 
        q.pop();        
        if(w1 > 1)
        {
            ans += cnt1 * 2 * (w1 / 2);
            q.push({cnt1 * 2, w1 / 2});
            if(w1 & 1) q.push({cnt1, 1});
        }
        else
        {
            if(q.empty()) break;
            auto [cnt2, w2] = q.top(); 
            q.pop();
            ans += cnt1 + cnt2;
            q.push({cnt1 + cnt2, 1});
            if(w2 > 1) q.push({cnt2, w2 - 1});
        }
    }
    cout << ans;
    return 0;
}
```
:::
