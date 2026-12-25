# P14838 题解

## 思路

由 $a_{n+1} = a_1$ 可知这个序列是环形的。

由于乘积必须是 $2$ 的奇数次方，那么每一个因子（即 $a_i + a_{i+1}$）也都必须是 $2$ 的若干次方。

考虑将 $m$ 放在序列中，然后从这个位置向两侧扩展。

我们在第 $i$ 个位置填了 $a_i$，如果 $a_i$ 可以表示成 $2^k, k \in \Z$ 并且 $i$ 前面的位置都可以满足 $a_i + a_{i+1} = 2^p, p \in \Z$，那么我们可以选择让 $a_{i+1} \leftarrow a_i$，于是 $a_i + a_{i+1} = 2a_i = 2^k, k \in \Z$。总结一下，这个序列在出现 $a_i$ 的二进制位只有一个 $1$ 时，从该位置开始重复。

所以我们让 $m$ 扩展的时候尽可能快地接近 $2$ 的整数次方，于是，对于 $a_i$，我们找到最小的大于它的 $2$ 的整数次方 $k$，令 $a_i \leftarrow k-a_i$，自己模拟一下可以发现选其它更大的 $2$ 的次方数是更劣的。

进而我们发现 $m$ 向两侧扩展的时候，序列关于 $m$ 是对称的，那么每一次我们造出来的 $a_i + a_{i+1}$ 的因子是成对出现的，它们相乘之后必定是 $2$ 的偶数次方。

为了使乘积变为 $2$ 的奇数次方，显然序列长度必须为奇数，这时候要让最后留下来的这一组是 $2$ 的奇数次方，所以要在给定的长度 $n$ 内能够进入重复出现的某个数 $k$，且 $2k$ 必须是 $2$ 的奇数次方。

## 代码

```cpp
#define int long long
#define i32 signed
#define _popc(x) __builtin_popcountll(x)
#define _rep(i,a,b) for (int i=(a);i<=(b);++i)

const int N=2000005;

int T,n,m;

i32 main() {
    read(T);
    while (T--) {
        read(n),read(m);
        if (n==1) {
            if (_popc(m)!=1) {
                puts("NO");
                continue;
            }
            int k;
            _rep(i,0,63) if ((m>>i)&1) {
                k=i;
                break;
            }
            if (k&1) puts("NO");
            else puts("YES");
        } else if (!(n&1)) puts("NO");
        else {
            int g=(1LL<<62);
            int cnt=0;
            while (_popc(m)!=1) {
                cnt++;
                while ((g>>1)>=m) g>>=1;
                m=g-m;
                // cout<<"test: "<<m<<endl;
            }
            int k;
            _rep(i,0,63) if ((m>>i)&1) {
                k=i;
                break;
            }
            if (cnt*2+1<=n && !(k&1)) puts("YES");
            else puts("NO");
        }
    }
    return 0;
}
```
