需要的前置知识：[KMP 自动机上 DP](https://www.luogu.com.cn/article/9yn9p78z)。

运用瞪眼法发现原得分规则等价于统计子弹字符串 $S$ 中为目标字符串 $T$ 前缀子串的数目，发现这点再想到用 KMP 自动机上 DP 就很好做了。

平凡地，DP 状态设计为 $F_{i,j}$ 表示已构造 $S[0,i-1]$，目前 $S$ 在 KMP 自动机上的状态为 $j$。

往后增加一个字符 $c$ 时只需考虑统计的增量，即新串 $S'=S+c$ 的所有后缀中为 $T$ 前缀的数量，利用 $next$ 数组构建失配树，状态节点在失配树上的深度即为答案。

:::info[转移方程]

$$

F_{i+1,\delta(j,c)}\gets \max(F_{i+1,\delta(j,c)},F_{i,j} + depth_{\delta(j,c)})

$$

其中 $\delta(j,c)$ 为自动机状态转移函数。

:::

:::success[[Accepted](https://www.luogu.com.cn/record/271739820)]

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2000;
string S;
size_t nxt[maxn + 1][26], fails[maxn + 1], depin_fail[maxn + 1], n;
void get_fail()
{
    depin_fail[0] = 0;
    // 0 状态为为匹配字符 S[0,0] 匹配成功后为状态 1
	// fails[0] 未定义
    for(int i = 0; i < n; i++)
	{
    	for(int k = 0; k < 26; k++)
    	{
    		if(S[i] - 'a' == k)
            {
                nxt[i][k] = i + 1; // 进到下一个状态
                fails[i + 1] = (i ? nxt[fails[i]][k] : 0);
                depin_fail[i + 1] = depin_fail[fails[i + 1]] + 1;
            }
            else nxt[i][k] = (i ? nxt[fails[i]][k] : 0);
    	}
	}
    for(int k = 0; k < 26; k++)
    {
        nxt[n][k] = (n ? nxt[fails[n]][k] : 0);
    }
}
size_t m; // 子弹字符串的长度
size_t f[maxn + 1][maxn + 1], ans;
int main()
{
    cin.tie(nullptr)->sync_with_stdio(false);
    cin >> S >> m;
    n = S.size();
    get_fail();
    memset(f, 0x3f, sizeof f);
    f[0][0] = 0;
    for(size_t i = 0; i < m; i++)
    {
        for(size_t j = 0; j <= n; j++)
        {
            if(f[i][j] == 0x3f3f3f3f3f3f3f3f)
            {
                continue;
            }
            for(size_t c = 0; c < 26; c++)
            {
                auto new_state = f[i][j] + depin_fail[nxt[j][c]];
                if(f[i + 1][nxt[j][c]] == 0x3f3f3f3f3f3f3f3f || f[i + 1][nxt[j][c]] < new_state)
                {
                    f[i + 1][nxt[j][c]] = new_state;
                    // cout << i + 1 << ' ' << nxt[j][c] << ' ' << f[i + 1][nxt[j][c]] << endl;
                    if(i + 1 == m && ans < f[i + 1][nxt[j][c]])
                    {
                        ans = f[i + 1][nxt[j][c]];
                        // cout << "get_new_ans" << endl;
                    }
                }
            }
        }
    }
    cout << ans << endl;
    return 0;
}
```

:::

## 创作声明

本文遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议。

保证本文未使用任何 AI 工具辅助创作。

转载例如下：

> [原文](https://www.luogu.com.cn/article/iqbenelq)作者为 [clx201022](https://www.luogu.com.cn/user/552688)，转载人保证会遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 协议：以适当的方式署名，不以盈利为目的进行转载，并以相同方式共享此文。
