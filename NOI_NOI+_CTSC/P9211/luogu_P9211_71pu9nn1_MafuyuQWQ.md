## Problem

> 有一个长度不超过 $l_{\max}$ 的字符串 $S_0$。设其不断复制形成的串为 $S_{\mathrm{inf}}=S_0+S_0+S_0+\cdots$。现在截取 $S_{\mathrm{inf}}$ 的前 $l$ 个字符 $S_{\mathrm{fin}}$。  
> $S_\mathrm{fin}$ 当中会有**不超过 $n$ 个字符**被修改成别的字符，变为 $S_{\mathrm{real}}$。  
> 现有 $S_{\mathrm{real}}$，我们希望找到一个周期 $S_0$，使得由它生成的 $S_\mathrm{fin}'$ 修改**不超过 $m$ 个字符**后就可以变成 $S_{\mathrm{real}}$。

## Solution

注意到数据范围比较松，$n$ 的范围比较小，$m$ 又比较大，所以容错率是比较高的。于是我们考虑随机化。  
稍稍计算可知，大概可以最多随机取 $800$ 个位置，然后统计这个位置与下一段的对应位置是否相同，相同的位置数越多，选取这个长度就可能越优。因为随机有 $800$ 次，所以选取的正确率会很高。  
最后找出 $l0$ 之后，只要统计对应位置上哪种字符出现次数最多即可，直接选取出现次数最多的字符一定更优。  

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

mt19937 mtrand(time(0));

const int N = 300010;

int l, lm, n, m;
char str[N], res[N];
int cnt[130];

signed main()
{
    scanf("%d%d%d%d", &l, &lm, &n, &m);
    cin >> str + 1;
    
    int mx = 0, l0;
    for (int nl = 1; nl <= lm; nl ++ )
    {
        int T = 800, ct = 0;
        while (T -- )
        {
            int t = mtrand() % (l - nl) + 1;
            if (str[t] == str[t + nl]) ct ++ ;
        }
        if (ct > mx) { mx = ct; l0 = nl; }
    }

    cout << l0 << '\n';

    for (int i = 1; i <= l0; i ++ )
    {
        memset(cnt, 0, sizeof cnt);
        int mx = 0;
        char ch;
        for (int j = i; j <= l; j += l0)
            if (( ++ cnt[str[j]]) > mx)
            {
                mx = cnt[str[j]];
                ch = str[j];
            }
        cout << ch;
    }
    
    return 0;
}
```
