好玩的串串题，似乎好像每一部分做法都挺多的。经过研究后发现了一个**线性的确定性做法**。所以这里写一个题解记录一下。

对于一个 $t_{i,j}=s_i+s_j$，我们将它所有符合条件的 $x$ 分成四类。

然后统计答案的基础思路就是对于当前的串 $s_j$，统计所有的 $t_{i,j}$ 中，每种类别的 $x$ 分别有几个。

首先对所有串 $s_i$ 建 AC 自动机。这样每个 $s_i$ 的任何一个一个前缀都对应 AC 自动机上一个点，每个 $s_i$ 的任何一个后缀，如果在 AC 自动机中存在也可以通过对整个串不断跳 fail 找到。找所有前缀和所有存在后缀的复杂度是 $O(|s_i|)$。

1. $0 < x \le |s_i|$
  
    这部分，需要寻找 $s_i$ 的前缀与 $s_j$ 的后缀相等的个数。

   这里可以哈希，也可以在 AC 自动机的 fail 树上做子树加单点查询。不过最简单的方法可以直接单点加单点查询，即当前 $s_j$ 的所有后缀对应的 AC 自动机的节点，之前已经是多少个 $s_i$ 的前缀。

2. $|s_i| < x \le |s_j|$ 

    这部分，注意到一个合法的 $x$ 一定对应 $s_j$ 的一个非空 Border。那么问题转化成了枚举当前串的一个非空 Border，查询 $s_j$ 删掉后面 Border 长度个字符的这个前缀，它有多少个后缀是某个 $s_i$。

   这里就不能直接扫了，因为复杂度可以到平方。比较简单的思路就是仍旧是对整串对应的 AC 自动机节点做 fail 树上的子树加然后单点查询。不过由于我们扫了非空 Border，因此剩下的这个前缀长度一定比 $s_j$ 短。而所有比 $s_j$ 短的串一定都是在 $j$ 前面出现的，所以可以直接预处理 AC 自动机每个节点有多少个后缀是某个 $s_i$。
    
3. $|s_j| < x < |s_i|+|s_j|$ 

    这部分，注意到 $s_j$ 的前缀要是 $s_i$ 的后缀。同时，从 $s_j$ 中删掉这个 $s_j$ 的前缀，剩下的后缀还需要是 $s_j$ 的 Border；从 $s_i$ 中删掉这个 $s_i$ 的后缀，剩下的前缀还需要是 $s_i$ 的 Border。

   看到限制这么多，是不是哈希就比较有说法了。只需要对 $s_i$ 处理所有合法的后缀存进桶里，以及查询的时候对 $s_j$ 所有合法的前缀查询桶就行了。不过其实哈希也能省，用 AC 自动机节点编号代替哈希键值即可。

4. $x = |s_i|+|s_j|$

    这个只需要初始的时候给答案加上 $\binom{n}{2}$ 即可。

设 AC 自动机的节点数为 $V$，这个值不超过 $\sum |s_i|$，则复杂度为 $O(26V+\sum |s_i|)$。字符集大小算作常数就是线性的。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <queue>

using namespace std;

typedef long long LL;

const int N = 1000010;

int n, m[N];
char pool[N << 1], *s[N];

int tr[N][26], fail[N], dep[N], idx;
int cnt_pre[N], cnt_full[N], cnt_suf[N];

int pre[N], suf[N];

void build(){
    for(int i = 1; i <= n; i++){
        int u = 0;
        for(int j = 0; j < m[i]; j++){
            int c = s[i][j] - 'a';
            if(!tr[u][c]){
                tr[u][c] = ++idx;
                dep[idx] = dep[u] + 1;
            }
            u = tr[u][s[i][j] - 'a'];
        }
        cnt_full[u]++;
    }
    queue<int> q;
    for(int c = 0; c < 26; c++)
        if(tr[0][c])
            q.push(tr[0][c]);
    while(q.size()){
        int u = q.front(); q.pop();
        cnt_full[u] += cnt_full[fail[u]];
        for(int c = 0; c < 26; c++){
            if(tr[u][c]){
                fail[tr[u][c]] = tr[fail[u]][c];
                q.push(tr[u][c]);
            }else tr[u][c] = tr[fail[u]][c];
        }
    }
}

int main(){
    scanf("%d", &n);
    for(int i = 1, tot = 0; i <= n; i++){
        s[i] = pool + tot;
        scanf("%s", s[i]);
        m[i] = strlen(s[i]);
        tot += m[i] + 1;
    }
    build();
    LL ans = (LL)n * (n - 1) / 2;
    for(int i = 1; i <= n; i++){
        // pre[j]: 长度为 j 的前缀的节点编号
        // suf[j]: 长度为 j 的后缀的节点编号（没有则取 0）
        int len = m[i];
        pre[0] = 0;
        for(int j = 1; j <= len; j++)
            pre[j] = tr[pre[j - 1]][s[i][j - 1] - 'a'];
        for(int j = 1; j <= len; j++)
            suf[j] = 0;
        for(int u = fail[pre[len]]; u; u = fail[u])
            suf[dep[u]] = u;

        for(int v = pre[len]; v; v = fail[v])
            ans += cnt_pre[v];
        for(int d = 1; d < len; d++){
            if(pre[len - d] != suf[len - d]) continue;
            int v = pre[d];
            ans += cnt_full[v];
            ans += cnt_suf[v];
        }
        for(int d = 1; d <= len; d++)
            cnt_pre[pre[d]]++;
        for(int d = 1; d < len; d++)
            if(pre[len - d] == suf[len - d] && suf[d])
                cnt_suf[suf[d]]++;
    }
    printf("%lld\n", ans);
    return 0;
}
```
