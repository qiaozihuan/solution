挺有意思的一道题，感觉像小学找规律。

这里给出一个不是很一样的做法，比较好想。

考虑始终让两个空格待在串尾 $n+1,n+2$，这样方便做，而且操作次数不会超。

统计 $0$ 的个数 $cnt$，最终前 $cnt$ 位应该全是 $0$。

从左往右扫 $p=1\dots cnt$，如果 $s_p=0$ 就跳过；如果 $s_p=1$，就从 $cnt$ 后面找一个最靠右的 $0$，记位置为 $q$，然后把 $p,q$ 这两个位置上的字符换过来。

交换不能直接做，但可以用一串合法移动 $move(x)$ 模拟出来，并且保证 $p$ 之前的字符完全不动，空格最后还会回到末尾。$move(x)$ 表示把位置 $x,x+1$ 的两个非空格字符搬到当前空格处。

根据 $q-p$ 有五种固定序列，每条序列都只由若干次 $move$ 组成：

- $q=p+1$：$p+1,\ p+3,\ p,\ n+1,\ p+1,\ p+3,\ n+1$
- $q=p+2$：$p,\ p+2,\ n+1$
- $q\le n-2$：$q+1,\ p,\ q,\ p+1,\ q+1,\ n+1$
- $q=n-1$：$p,\ n-2,\ p+1,\ n+1,\ p,\ n-2,\ n+1$
- $q=n$：$p,\ n,\ p+1,\ n+1$

作用只会发生在 $p$ 后面，不影响已经填好的前缀。模拟一遍可以证明这些序列都是对的。

每次换位最多 $7$ 步，至多换 $\min(cnt_0,cnt_1)\le 1000$ 次，总步数远小于 $10000$。当剩余后缀长度 $\le 5$ 时，直接把这最多 $5$ 个字符和两个空格一起跑一遍 BFS 搜到美观状态。状态数不超过 $C(7,2)\times 2^5=672$，搜不到就输出 $-1$。

代码没什么细节，但是有点长。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e3 + 5;
string s;
int n, cnt0, bpos;
vector<pair<int, int>> ans;
void move(int x)
{
    ans.push_back({x, bpos});
    string t = s.substr(x, 2);
    s[x] = s[x + 1] = '.';
    s[bpos] = t[0], s[bpos + 1] = t[1];
    bpos = x;
    return;
}
bool check(string cur)
{
    bool flag = 0;
    for(char c : cur)
    {
        if(c == '.') continue;
        if(c == '0')
        {
            if(flag == 1) return 0;
        }
        else if(c == '1') flag = 1;
    }
    return 1;
}
void bfs()
{
    int len = s.size();
    map<string, pair<string, pair<int, int>>> pre;
    queue<string> q;
    q.push(s);
    pre[s] = {"", {0, 0}};
    while(!q.empty())
    {
        string cur = q.front();
        q.pop();
        if(check(cur))
        {
            vector<pair<int, int>> path;
            while(pre[cur].second.first != 0)
            {
                path.push_back(pre[cur].second);
                cur = pre[cur].first;
            }
            reverse(path.begin(), path.end());
            for(auto &p : path) ans.push_back(p);
            return;
        }
        int bp = -1;
        for(int i = 0; i < len; i++)
        {
            if(cur[i] == '.' && cur[i + 1] == '.')
            {
                bp = i;
                break;
            }
        }
        for(int i = 1; i < len - 1; i++)
        {
            if(cur[i] != '.' && cur[i + 1] != '.' && i != bp && i + 1 != bp)
            {
                string nxt = cur;
                nxt[bp] = cur[i], nxt[bp + 1] = cur[i + 1];
                nxt[i] = nxt[i + 1] = '.';
                if(!pre.count(nxt))
                {
                    pre[nxt] = {cur, {i, bp}};
                    q.push(nxt);
                }
            }
        }
    }
    cout << "-1\n";
    exit(0);
}
void swap1(int p)
{
    move(p + 1);
    move(p + 3);
    move(p);
    move(n + 1);
    move(p + 1);
    move(p + 3);
    move(n + 1);
    return;
}
void swap2(int p)
{
    move(p);
    move(p + 2);
    move(n + 1);
    return;
}
void swap3(int p, int q)
{
    move(q + 1);
    move(p);
    move(q);
    move(p + 1);
    move(q + 1);
    move(n + 1);
    return;
}
void swap4(int p)
{
    move(p);
    move(n - 2);
    move(p + 1);
    move(n + 1);
    move(p);
    move(n - 2);
    move(n + 1);
    return;
}
void swap5(int p)
{
    move(p);
    move(n);
    move(p + 1);
    move(n + 1);
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
//  freopen(".in", "r", stdin);
//  freopen(".out", "w", stdout);
    cin >> s;
    n = s.size() - 2;
    s = " " + s;
    bpos = n + 1;
    for(int i = 1; i <= n; i++)
    {
        if(s[i] == '0') cnt0++;
    }
    for(int p = 1; p <= cnt0; p++)
    {
        if(s[p] == '0') continue;
        if(n - p + 1 <= 5)
        {
            bfs();
            break;
        }
        int q = -1;
        for(int i = n; i > p; i--)
        {
            if(s[i] == '0')
            {
                q = i;
                break;
            }
        }
        if(q == -1)
        {
            cout << "-1\n";
            return 0;
        }
        if(q == p + 1) swap1(p);
        else if(q == p + 2) swap2(p);
        else if(q <= n - 2) swap3(p, q);
        else if(q == n - 1) swap4(p);
        else swap5(p);
    }
    cout << ans.size() << "\n";
    for(auto &p : ans) cout << p.first << " " << p.second << "\n";
    return 0;
}
```
:::
