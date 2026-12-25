好厉害啊。

首先我们有 trivial 的 $O(n\log V)$ 做法。

考虑记录每一位的连续 $0$ 段长度 $l_i$，扫描到第 $i$ 个位置时有 $-\sum_{i=0}^{63}2^il_i$ 的贡献。

我们把 $l_i$ 进行二进制拆分，其有 $\log n$ 的 bit，于是我们维护的序列就变成了 $\log n\times \log V$  01 矩阵。

然后我们维护短的边，更具体地，我们维护 $g_i$ 表示有哪些 $j$ 满足 $l_j$ 的第 $i$ 位为 $1$。

然后你发现式子同样是 $-\sum 2^ig_i$，只不过这里 $g_i$ 只有 $O(\log n)$ 个了，在承受范围内。

维护 $g_i$ 是位运算基础内容，对于 $a_i$ 在那一位位 $1$ 的，直接把 $g_i$ 对应位清零，对于别的位，我们只需要加一即可。

考虑加一的过程就是翻转末尾的一串 $\texttt{1...10}$，我们维护当前是否正在翻转即可。

所有过程用位运算维护，总复杂度 $O(n\log n)$。
::::info[code]
```
ull g[27];
int main(){
    init();
    ull ans=1ll*n*(n+1)/2; ans=-ans;
    for(int i=1;i<=n;i++){
        ull a=get()^(-1),k=a;
        for(int j=0;j<27;j++){
            ull t=g[j];
            g[j]^=k,k&=t,g[j]&=a;
            ans-=g[j]<<j;
        }
    }
    printf("%llu\n",ans);
    return 0;
}
//  Think twice,code once
```
::::
