这么好的题居然没什么人做。
## 思路
一种显示方式会引起争议，无非是两种可能：一行内的和一列里的。明显可以分开考虑。

对于一行内的，首先在原文里面必须要有这个屏蔽词，其次在屏幕上这句话不能被拆成两行（即，不能出现前一半在一行末尾，后一半在下一行开头的情况），例如，在下面这种情况中，`ef` 不会在宽度为 $5$ 的屏幕中被识别为屏蔽词：
```
abcde
fghij
```
下面做的事就简单了。首先用 KMP 算出找到哪些点可以作为匹配起点，然后对于每种宽度，对于每一行，找到最靠左的匹配起点（因为长度一样，右边的显然更容易跨过行末，左边的不容易跨过行末），看它是否满足要求。对于宽度 $d$，行数是 $\left\lceil \frac{n}{d} \right\rceil$ 的，对于所有的宽度的和构成的数列，大致可以看成乘上了 $n$ 的调和级数（如果你不知道什么是调和级数的话可以看[这个](https://baike.baidu.com/item/%E8%B0%83%E5%92%8C%E7%BA%A7%E6%95%B0/8019971)），所以时间复杂度是 $O(n \log n)$ 的。

下面看一列中会产生的屏蔽词。我们知道，如果在一列中能找到屏蔽词，那么它们的下标必然构成一个公差为 $d$ 的等差数列。我们显然想知道在某个宽度下，每个起点是否会构成屏蔽词。而刚刚的观察启示我们：我们可以批量对起点的状态修改，而不是一个一个改。比如说，我现在处理了一位，想处理第二位带来的起点状态变化，那其实就是对第 $i$ 位作为起点时，第 $i+d$ 位是否能完成匹配。

那怎么批量修改？假设我记录对于每个字符，对于每个位置，它上面是不是这个字符。那么我处理第 $j$ 个字符时，我只要将对应字符的 bitset 做右移操作，再做个按位与当前答案就行了。

算一下时间复杂度。首先我们显然只需要处理 $(m-1)\times d<n$ 的 $d$，有 $\left\lfloor \frac{n-1}{m-1} \right\rfloor$ 个数，量级是 $O(\frac{n}{m})$ 的，再加上 $m\times \left\lceil \frac{n}{w} \right\rceil$ 个移位操作，复杂度是 $O(\frac{n^2}{w})$ 的，总体复杂度是 $O(n \log n) + O(\frac{n^2}{w})$ 的，可以通过。

注意 $m=1$ 的平凡情况。
## 代码
代码可能比较难的是移位操作，是需要注意的。
```cpp line-numbers lines=13-22
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int N(2e5 + 5), M((N >> 6) + 5);
int T, n, m, kmp[N], nxt[N];
ull _[M];
char s[N], t[N], ans[N];
struct btst{
    ull b[M];
    void cl(){
        for(int i = 0; i <= (n >> 6); i++) b[i] = 0;
    }
    void mov(int x){
        for(int i = 0; i <= (n >> 6); i++) _[i] = b[i];
        cl();
        int len = x & 63, to = x >> 6;
        ull rst(0);
        for(int i = (n >> 6); i >= to; i--){
            b[i - to] = rst | _[i] >> len;
            if(len) rst = (_[i] & (1ull << len) - 1) << 64 - len;
        }
    }
}hav[26], now, can;
int main(){
    scanf("%d", &T);
    while(T--){
        scanf("%d%d %s %s", &n, &m, s + 1, t + 1);
        if(m == 1){
            bool flag = 0;
            for(int i = 1; i <= n; i++){
                if(s[i] == t[1]){
                    flag = 1;
                    break;
                }
            }
            for(int i = 1; i <= n; i++){
                if(flag) putchar('1');
                else putchar('0');
            }
            putchar('\n');
            continue;
        }
        kmp[1] = 0;
        for(int i = 2, j = 0; i <= m; i++){
            while(j && t[i] != t[j + 1]) j = kmp[j];
            if(t[i] == t[j + 1]) j++;
            kmp[i] = j;
        }
        for(int i = 1, j = 0; i <= n; i++){
            ans[i] = '0', nxt[i] = 0;
            while(j && s[i] != t[j + 1]) j = kmp[j];
            if(s[i] == t[j + 1]) j++;
            if(j == m){
                nxt[i - m + 1] = i - m + 1;
                j = kmp[j];
            }
        }
        nxt[n] = n + 1;
        for(int i = n - 1; i; i--) if(!nxt[i]) nxt[i] = nxt[i + 1];
        for(int i = 2; i <= n; i++){
            if(i < m) continue;
            for(int j = 1; j <= n; j += i){
                if(nxt[j] + m <= min(j + i, n + 1)){
                    ans[i] = '1';
                    break;
                }
            }
        }
        for(int i = 1; i <= n; i++) hav[s[i] - 'a'].b[i >> 6] |= 1ull << (i & 63);
        for(int i = 1; i * (m - 1) < n; i++){
            if(ans[i] == '1') continue;
            can.cl();
            for(int j = 0; j <= (n >> 6); j++) can.b[j] = hav[t[1] - 'a'].b[j];
            for(int j = 2; j <= m; j++){
                now.cl();
                for(int k = 0; k <= (n >> 6); k++) now.b[k] = hav[t[j] - 'a'].b[k];
                now.mov((j - 1) * i);
                for(int k = 0; k <= (n >> 6); k++) can.b[k] &= now.b[k];
            }
            bool flag(0);
            for(int j = 0; j <= (n >> 6); j++){
                if(can.b[j]){
                    flag = 1;
                    break;
                }
            }
            if(flag) ans[i] = '1';
        }
        for(int i = 1; i <= n; i++) putchar(ans[i]);
        putchar('\n');
        for(int i = 0; i < 26; i++) hav[i].cl();
    }
    return 0;
}
```
