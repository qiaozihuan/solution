没看懂 KMP 题解，决定重写一个。

本题解所有算法基于 1-index。

先弱化限制，我们先求出来所有只保证该相等的相等，不该等的不等的字串位置。

这个东西有好几个原了：

- [「KTSC 2020 R1」字符串查找](https://www.luogu.com.cn/problem/P11705)
- [[JSOI2013] 编程作业](https://www.luogu.com.cn/problem/P5256)

具体而言，我们只需要维护每一个字符到上一个相同字符的位置差做匹配即可。注意的是，对于模式串 $t$ 的所有第一次出现的字符，我们应当用通配符替代它，因为在文本串 $s$ 中，其可能前面还有相同字符。

比如对于串 $s=\texttt{ababa},t=\texttt{pqp}$。我们转化后变为 $s=\texttt{00222},t=\texttt{**2}$。用通配符是为了让 $s$ 的第二个 $\texttt{a}$ 匹配上 $t$ 的第一个字符。

但通配符也不是啥都能配，我们需要保证这个通配符匹配的字符应当是在目前尝试匹配的串中第一次出现，否则这个字符已经被确定，不能匹配通配符。

比如串 $s=\texttt{caa},t=\texttt{pqr}$，转化后变为 $s=\texttt{001},t=\texttt{***}$，显然前两位可以正常匹配，但是到了第三位时，$\texttt{a}$ 已经是在目前尝试匹配的串中第二次出现，其不能匹配 $t$ 的通配符（通配符是为了第一次出现的字符准备），否则答案会错误。

具体实现而言我们把 KMP 中的相等定义为：
```cpp
inline bool check(int x,int y,int len) {
    return (x==y)||(y==-1&&x>len);
}//x是s/t[i]，y是t[j+1]，这是 KMP 需要比对的字符
```
$len$ 表示现在模式串已经匹配的长度。如果需要使用通配符，那么原字符的和上一次出现的距离应当大于 $len$，这样说明它是在当前串中第一次出现。

这样做一遍 KMP，我们可以找到所有弱化后的串。

然后考虑如何保证大小关系。注意到 $|\Sigma|\le25$，很小，而我们上面的算法还没用到字符集大小。因为我们现在已经保证两个串同构了，现在只需要确定所有出现过的字符的大小关系即可。

这里的判断方法可能比较多样，笔者是对于所有匹配上的串里字符，其第一次出现的位置对应的模式串的字符应当在各自的串中大小关系相同。

我们先预处理出来 $t$ 第 $k$ 小的字符其第一次出现的位置。在 KMP 每匹配成功一次的时候，我们从小到大枚举所有字符，找到其在目前这个串中第一次出现的位置（用队列很容易维护），由于我们从小到大枚举也可以知道这个字符在当前串的排名，判断位置是否相同即可。

复杂度 $O((n+m)s)$，目前是最优解。

## AC Code
```cpp
#include <bits/stdc++.h>

using namespace std;
template <typename T>inline void read(T &x);
template <typename T>inline void write(T x);
const int maxn = 1e5+5;
const int maxm = 25004;
int n,m,v;
int s[maxn],t[maxm];
int nxt[maxm];
int a[maxn],b[maxm];
int pos[30],ans[maxn],cnt;
inline bool check(int x,int y,int len) {
    return (x==y)||(y==-1&&x>len);
}
inline void getnxt() {
    nxt[1] = 0;
    for (int i = 2,j = 0; i <= m; i++) {
        while (j&&!check(b[i],b[j+1],j)) j = nxt[j];
        if (check(b[i],b[j+1],j)) ++j;
        nxt[i] = j;
    }
}
int idx[30],chk[30],pt;
int p[30][maxn],tt[30],tot[30];//这是那个队列
int main () {
    read(n),read(m),read(v);
    for (int i = 1; i <= n; i++) {
        read(s[i]);
        a[i] = i-pos[s[i]],pos[s[i]] = i;
        p[s[i]][++tot[s[i]]] = i;
    }
    memset(pos,0,sizeof(pos));
    for (int i = 1; i <= m; i++) {
        read(t[i]);
        b[i] = i-pos[t[i]],pos[t[i]] = i;
        if (b[i]==i) {
            idx[t[i]] = i;
            b[i] = -1;
        }
    }
    for (int i = 1; i <= v; i++) {
        if (idx[i]) {
            chk[++pt] = idx[i];
        }
        tt[i] = 1;
    }
    getnxt();
    for (int i = 1,j = 0; i <= n; i++) {
        while (j&&!check(a[i],b[j+1],j)) j = nxt[j];
        if (check(a[i],b[j+1],j)) ++j;
        if (j == m) {
            pt = 0;
            bool flag = true;
            for (int k = 1; k <= v; k++) {
                while (tt[k]<=tot[k]&&p[k][tt[k]]<i-m+1) ++tt[k];
                if (tt[k]>tot[k]||p[k][tt[k]]>i) continue;
                ++pt;
                if (chk[pt]!=p[k][tt[k]]-(i-m+1)+1) {
                    flag = false;
                    break;
                }
            }
            if (flag) ans[++cnt]=i-m+1;
            j = nxt[j];
        }
    }
    printf("%d\n",cnt);
    for (int i = 1; i <= cnt; i++) printf("%d\n",ans[i]);
    return 0;
}
```
