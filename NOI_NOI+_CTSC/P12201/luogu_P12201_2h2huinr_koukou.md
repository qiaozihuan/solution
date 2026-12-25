比较有意思的题。

首先你需要知道单哈希的卡法。

根据生日悖论，模 $p$ 的情况下只需要随机 $O(\sqrt p)$ 个字符串就有很大概率出现重复，考虑拿这两个字符串卡掉另一组哈希。

其实只需要随机拼接起来即可，因为这样生成的字符串也是随机的。而且这样的字符串在第一组哈希下都是相通的。

注意因为第一次的字符集大小为 $26$，第二次因为是两个字符串拼接，字符集大小为 $2$，所以长度要更大。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
mt19937 rnd(time(0));
int b, p;
string x, y;
unordered_map<int, string> mp;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    auto gethash = [&](const string& s)
    {
        int val = 0;
        for(int i = 0; i < s.size(); val = (1ll * val * b + s[i] - 'a' + 1) % p, i++);
        return val;
    };
    cin >> b >> p;
    int n = 7;
    while(1)
    {
        string s = "";
        for(int i = 1; i <= n; i++) s += (char)(rnd() % 26 + 'a');
        int h = gethash(s);
        if(mp.count(h))
        {
            if(mp[h] != s)
            {
                x = mp[h], y = s;
                break;
            }
        }
        mp[h] = s;
    }
    n = 35;
    mp.clear();
    cin >> b >> p;
    while(1)
    {
        string s = "";
        for(int i = 1; i <= n; i++) s += ((rnd() & 1) ? x : y);
        int h = gethash(s);
        if(mp.count(h))
        {
            if(mp[h] != s)
            {
                cout << mp[h] << "\n" << s;
                break;
            }
        }
        mp[h] = s;
    }
    return 0;
}
```
:::
