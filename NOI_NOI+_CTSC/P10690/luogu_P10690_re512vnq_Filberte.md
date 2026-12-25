对原数列求前缀亦或和，记为 $s$ 序列。问题转化为每次给定 $l,r$，选出 $x,y\in[l-1,r]$，最大化 $s_x \oplus s_y$ 的值。读者需要掌握的是，使用可持久化字典树，先进行 $O(n\log V)$ 的预处理，之后若给定常数 $v$，可以在 $O(\log V)$ 的时间复杂度内求出 $\max\limits_{x = l}^r s_x \oplus v$。若不了解此算法详细流程，可以参照 [P4735](https://www.luogu.com.cn/problem/P4735)。

考虑按 $\sqrt n$ 为大小分块。记 $L_i$ 表示第 $i$ 个块的左端点。用 $f_{i,j}$ 表示选择 $x,y\in[L_i,j]$， $s_x \oplus s_y$ 的值最大是多少。先把 $f$ 数组预处理出来。若已知 $f_{i,j}$，想要计算 $f_{i,j+1}$，无非就是选择 $x\in[L_i,j]$，最大化 $s_x \oplus s_{j+1}$ ，则有以下转移：$f_{i,j+1} = \max(f_{i,j},s_x\oplus s_{j+1})$，可以在 $O(n\log V)$ 的复杂度内计算出某一个 $i$ 对应的 $f$ 值。一共有 $\sqrt n$ 个不同的块，所以预处理的总复杂度是 $O(n\sqrt n\log V)$。

对于每组询问 $(l,r)$，找到第一个整块的编号记为 $i$，则 $f_{i,r}$ 可以就可以表示出所有左端点落在 $L_i$ 右边的区间的最大值。而对于落在 $L_i$ 左侧的左端点 $p$ 最后只有 $\sqrt n$ 个，暴力求出 $x\in [l,r]$ 使得 $s_x \oplus s_p$ 的值最大，这可以在 $O(\sqrt n \log V)$ 的复杂度内求出这 $\sqrt n$ 个散点答案的最大值。共有 $m$ 组询问，复杂度是 $O(m \sqrt n\log v)$。

总复杂度 $O((n+m)\sqrt n\log v)$，调一下块长实际上跑的很快。实现的时候可以先往字典树里插入一个 $0$，这样就不用考虑各种边界问题了。

代码：


```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 12500, M = 120;
struct Trie{
    static const int maxn = 1e6;
    int rt[N], vers = 0;
    int ch[maxn][2], val[maxn], cnt = 0;
    void Insert(int v){
        rt[++vers] = ++cnt;
        ins(rt[vers], rt[vers - 1], v);
    }
    void Clear(){
        for(int i = 1;i <= vers;i++) rt[i] = 0;
        vers = 0;
        for(int i = 1;i <= cnt;i++) val[i] = ch[i][0] = ch[i][1] = 0;
        cnt = 0;
        Insert(0);
    }
    void ins(int u, int od, int v){
        for(int i = 31;i >= 0;i--){
            int c = ((v >> i) & 1);
            ch[u][c ^ 1] = ch[od][c ^ 1];
            if(!ch[u][c]) ch[u][c] = ++cnt;
            u = ch[u][c], od = ch[od][c];
            val[u] = val[od] + 1;
        }
    }  
    int Query(int l, int r, int v){ // l ~ r xor v 的最大值
        int x = rt[l], y = rt[r + 1];
        int res = 0;
        for(int i = 31;i >= 0;i--){
            int c = (((v >> i) & 1) ^ 1);
            if(val[ch[y][c]] - val[ch[x][c]] > 0){
                res |= (1 << i);
                x = ch[x][c], y = ch[y][c];
            }
            else x = ch[x][c ^ 1], y = ch[y][c ^ 1];
        }
        return res;
    }
}T;

int n, m, a[N];
struct Block{
    int loc[N], L[M], R[M];
    int len, cnt;
    int Mx[M][N];
    void init(){
        len = sqrt(n) + 1, cnt = (n - 1) / len + 1;
        for(int i = 1;i <= cnt;i++){
            L[i] = (i - 1) * len + 1;
            R[i] = (i == cnt) ? n : i * len;
            for(int j = L[i];j <= R[i];j++) loc[j] = i;
            for(int j = L[i];j <= n;j++){
                Mx[i][j] = max(Mx[i][j - 1], T.Query(L[i], j, a[j]));
            }
        }
    }
    int Query(int l, int r){
        int res = 0;
        if(loc[l] == loc[r]){
            for(int i = l;i <= r;i++) res = max(res, T.Query(l, r, a[i]));
            return res;
        }
        res = Mx[loc[l] + 1][r];
        for(int i = l;i <= R[loc[l]];i++) res = max(res, T.Query(l, r, a[i]));
        return res;
    }
}b;
int main(){
    cin >> n >> m;
    T.Clear();
    for(int i = 1;i <= n;i++){
        cin >> a[i];
        a[i] ^= a[i - 1];
        T.Insert(a[i]);
    }
    b.init();
    for(int _t = 1, lst = 0;_t <= m;_t++){
        long long x, y;
        cin >> x >> y;
        x = (x % n + lst % n) % n + 1;
        y = (y % n + lst % n) % n + 1;
        if(x > y) swap(x, y);
        cout << (lst = b.Query(x - 1, y)) << endl;
    }
    return 0;
}
```
