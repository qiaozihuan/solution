打磨你红温，遂补两个月之前胡过的东西的题解。

发怒了啊，这不是我们 CF932G 一样的转化吗。

对于一个字符串 $s$ 其 Border 可以通过构建新字符串 $s' = s_1s_ns_2s_{n - 1} \cdots$ 变成一个开头开始的偶回文串（从 $1$ 开始编号）。于是对于中心是某个位置的子串的 Border 就可以刻画成一个奇数位置开头的偶回文。

注意到 $nq$ 可过。于是直接拎出来可以用的串跑 Manacher 即可。注意你只需要前面一半的答案，因为后面是重复的。

```cpp
#include <iostream>
#include <string>
#define int long long
using namespace std;
int n, q;
string s, ns;
int p[5000010], sm[5000010];
signed main() {
    cin >> n >> q >> s;
    s = "#" + s;
    for(int i = 2; i <= 5000000; i += 4) sm[i] = 1;
    for(int i = 1; i <= 5000000; i++) sm[i] += sm[i - 1];
    while(q--) {
        int k;
        cin >> k;
        int l = k / 2, r = k / 2 + k % 2;
        while(l > 1 && r < n) l--, r++;
        cerr << l << ' ' << r << '\n';
        ns = "@";
        for(int i = l; i <= r; i++) ns.append("#"), ns += s[i], ns.append("#"), ns += s[r - (i - l)];
        ns += "#";
        //cerr << ns << '\n';
        p[1] = 1;
        int rgtid = 1, rgtmid = 1, nn = ns.size();
        for(int i = 2; i < nn; i++) {
            if(i < rgtid) p[i] = min(rgtid - i + 1, p[2 * rgtmid - i]);
            else if(ns[i] != '#') p[i] = 2;
            else p[i] = 1;
            while(ns[i - p[i]] == ns[i + p[i]]) p[i]++;
            if(i + p[i] - 1 > rgtid) rgtid = i + p[i] - 1, rgtmid = i;
            //cerr << p[i] << ' ';
        }
        //cerr << '\n';
        int cnt = 0;
        for(int i = 1; i <= (nn >> 1); i += 2) { // 偶回文串，只做前一半
            int lp = i - p[i] + 1, rp = i;
            //cerr << lp << ' ' << rp << ' ' << sm[rp] << ' ' << sm[lp - 1] << '\n';
            cnt += sm[rp] - sm[lp - 1]; // 起点必须是正串的
        }
        cout << cnt << '\n';
    }
    return 0;
}
```
