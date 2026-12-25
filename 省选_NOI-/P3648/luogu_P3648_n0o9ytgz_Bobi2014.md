**警告：本文为乱搞做法，想学习本题的请不要阅读本题解。**

### 前置知识

- [李超线段树](https://oi-wiki.org/ds/li-chao-tree/)
- [关于一道题展开的卡常技巧](https://www.luogu.com.cn/article/ykisfos2)
- [zkw 线段树](https://www.luogu.com.cn/article/zyplvygx)

### 思路

考虑分段顺序其实不影响答案，比如对于三段和分别为 $a$、$b$、$c$ 的段，有两种顺序：

- 先切 $a$ 和 $b$，再切 $b$ 和 $c$，贡献为 $ab + bc + ca$。
- 先切 $b$ 和 $c$，再切 $a$ 和 $b$，贡献也为 $ab + bc + ca$。

说明顺序不影响答案，令 $sum_{i} = \sum_{1 \le j \le i} a_{j}$，所以得出转移方程 $dp_{i,j} = \min_{j \le k < i} (dp_{k,j - 1} + s_{k} \times (s_{i} - s_{k}))$。

先使用滚动数组优化空间，再使用李超线段树优化时间。

但是会被卡，考虑优化，先将李超线段树改为 zkw 线段树，然后发现每次都要清空李超线段树非常麻烦，可以写一个标记，如果标记记录的时间和当前时间不符合，那么插入时直接覆盖，查询时直接跳过，然后在对应节点更新标记。

然后又发现可以将线段编号和标记压缩成一个 `unsigned int`，代码：

```cpp
inline __attribute__((always_inline)) void insert(int id){
    int p = 1;
    ll cur_k = lines[id].k,cur_b = lines[id].b;
    uint ti = (uint)(T) << 17;
    while(p < M){
        uint node = tri[p];
        if((node >> 17) != T){
            tri[p] = ti | id;
            return;
        }
        int cur_id = node & 0x1FFFF;
        ll node_k = lines[cur_id].k,node_b = lines[cur_id].b;
        ll x = o_mid[p];
        if(node_k * x + node_b < cur_k * x + cur_b){
            tri[p] = ti | id;
            id = cur_id;
            swap(node_k,cur_k);
            swap(node_b,cur_b);
        }
        if(node_k > cur_k){
            p = p << 1;
        }else if(node_k < cur_k){
            p = p << 1 | 1;
        }else{
            return;
        }
    }
    uint node = tri[p];
    if((node >> 17) != T){
        tri[p] = ti | id;
    }else{
        int cur_id = node & 0x1FFFF;
        ll x = o_zkw[p - M];
        if(lines[cur_id].k * x + lines[cur_id].b < cur_k * x + cur_b){
            tri[p] = ti | id;
        }
    }
}
inline __attribute__((always_inline)) int query(int x){
    int p = M + x - 1;
    int ans = 0;
    ll val = -4000000000000000000ll;
    ll X = o_zkw[x - 1];
    while(p > 0){
        uint node = tri[p];
        if((node >> 17) == T){
            int id = node & 0x1FFFF;
            ll cur = lines[id].k * X + lines[id].b;
            if(cur > val){
                val = cur;
                ans = id;
            }
        }
        p >>= 1;
    }
    return ans;
}
```

初始化：

```cpp
M = 1;
while(M < maxn){
	M <<= 1;
}
for(int i = 0;i < maxn;i ++){
	o_zkw[i] = o[i + 1];
}
for(int i = maxn;i < M;i ++){
	o_zkw[i] = o_zkw[maxn - 1];
}
for(int p = 1;p < M;p ++){
	int tmp = p << 1;
	while(tmp < M){
		tmp = tmp << 1 | 1;
	}
	o_mid[p] = o_zkw[tmp - M];
}
```

接下来就是常数优化，我记录了我使用的常数优化技巧：

- 通过 `__builtin_expect` 预测一个判断语句，比如一个判断语句大概率不成功，那么 `if(l == r)` 就可以写成 `if(__builtin_expect(l == r,0))`，大概率成功就把 `0` 改成 `1`。
- 如果可以把 `if` 替换成三元表达式就替换。
- 快读快写。
- 把所有递归都改成非递归形式。
- 函数前加上 `inline __attribute__((always_inline))`。
- 使用 `C++ 98`。
- 多使用位运算优化。
- 循环展开。
- 头文件不用万能头。
- 可以把常量、小函数变为 `#define`。

最后我们会被仅仅一个点卡掉，本地跑了 $4$ 秒左右，我们如何让一个程序时间砍半呢？火车头！

火车头代码：

```cpp
#define orz GCC
#pragma orz optimize(2)
#pragma orz optimize(3)
#pragma orz optimize("Ofast")
#pragma orz optimize("inline")
#pragma orz optimize("-fgcse")
#pragma orz optimize("-fgcse-lm")
#pragma orz optimize("-fipa-sra")
#pragma orz optimize("-ftree-pre")
#pragma orz optimize("-ftree-vrp")
#pragma orz optimize("-fpeephole2")
#pragma orz optimize("-ffast-math")
#pragma orz optimize("-fsched-spec")
#pragma orz optimize("unroll-loops")
#pragma orz optimize("-falign-jumps")
#pragma orz optimize("-falign-loops")
#pragma orz optimize("-falign-labels")
#pragma orz optimize("-fdevirtualize")
#pragma orz optimize("-fcaller-saves")
#pragma orz optimize("-fcrossjumping")
#pragma orz optimize("-fthread-jumps")
#pragma orz optimize("-funroll-loops")
#pragma orz optimize("-fwhole-program")
#pragma orz optimize("-freorder-blocks")
#pragma orz optimize("-fschedule-insns")
#pragma orz optimize("inline-functions")
#pragma orz optimize("-ftree-tail-merge")
#pragma orz optimize("-fschedule-insns2")
#pragma orz optimize("-fstrict-aliasing")
#pragma orz optimize("-fstrict-overflow")
#pragma orz optimize("-falign-functions")
#pragma orz optimize("-fcse-skip-blocks")
#pragma orz optimize("-fcse-follow-jumps")
#pragma orz optimize("-fsched-interblock")
#pragma orz optimize("-fpartial-inlining")
#pragma orz optimize("no-stack-protector")
#pragma orz optimize("-freorder-functions")
#pragma orz optimize("-findirect-inlining")
#pragma orz optimize("-fhoist-adjacent-loads")
#pragma orz optimize("-frerun-cse-after-loop")
#pragma orz optimize("inline-small-functions")
#pragma orz optimize("-finline-small-functions")
#pragma orz optimize("-ftree-switch-conversion")
#pragma orz optimize("-foptimize-sibling-calls")
#pragma orz optimize("-fexpensive-optimizations")
#pragma orz optimize("-funsafe-loop-optimizations")
#pragma orz optimize("-fdelete-null-pointer-checks")
#pragma orz optimize("inline-functions-called-once")
#pragma orz optimize("omit-frame-pointer")
#pragma orz optimize("rename-registers")
#pragma orz optimize("strict-aliasing")
#pragma orz optimize("strict-overflow")
#pragma orz optimize("prefetch-loop-arrays")
#pragma orz optimize("tree-vectorize")
#pragma orz optimize("merge-all-constants")
#pragma orz optimize("align-functions=32")
#pragma orz optimize("align-loops=32")
#pragma orz optimize("fast-math")
#pragma orz optimize("no-math-errno")
#pragma orz optimize("associative-math")
#pragma orz optimize("reciprocal-math")
#pragma orz optimize("no-signed-zeros")
#pragma orz optimize("no-trapping-math")
#pragma orz optimize("approx-func")
#pragma orz target("sse3","sse2","sse")
#pragma orz target("avx","sse4","sse4.1","sse4.2","ssse3")
#pragma orz target("f16c")
```

最慢的点只跑了 $1.5$ 秒。

### Code

```cpp
#define orz GCC
#pragma orz optimize(2)
#pragma orz optimize(3)
#pragma orz optimize("Ofast")
#pragma orz optimize("inline")
#pragma orz optimize("-fgcse")
#pragma orz optimize("-fgcse-lm")
#pragma orz optimize("-fipa-sra")
#pragma orz optimize("-ftree-pre")
#pragma orz optimize("-ftree-vrp")
#pragma orz optimize("-fpeephole2")
#pragma orz optimize("-ffast-math")
#pragma orz optimize("-fsched-spec")
#pragma orz optimize("unroll-loops")
#pragma orz optimize("-falign-jumps")
#pragma orz optimize("-falign-loops")
#pragma orz optimize("-falign-labels")
#pragma orz optimize("-fdevirtualize")
#pragma orz optimize("-fcaller-saves")
#pragma orz optimize("-fcrossjumping")
#pragma orz optimize("-fthread-jumps")
#pragma orz optimize("-funroll-loops")
#pragma orz optimize("-fwhole-program")
#pragma orz optimize("-freorder-blocks")
#pragma orz optimize("-fschedule-insns")
#pragma orz optimize("inline-functions")
#pragma orz optimize("-ftree-tail-merge")
#pragma orz optimize("-fschedule-insns2")
#pragma orz optimize("-fstrict-aliasing")
#pragma orz optimize("-fstrict-overflow")
#pragma orz optimize("-falign-functions")
#pragma orz optimize("-fcse-skip-blocks")
#pragma orz optimize("-fcse-follow-jumps")
#pragma orz optimize("-fsched-interblock")
#pragma orz optimize("-fpartial-inlining")
#pragma orz optimize("no-stack-protector")
#pragma orz optimize("-freorder-functions")
#pragma orz optimize("-findirect-inlining")
#pragma orz optimize("-fhoist-adjacent-loads")
#pragma orz optimize("-frerun-cse-after-loop")
#pragma orz optimize("inline-small-functions")
#pragma orz optimize("-finline-small-functions")
#pragma orz optimize("-ftree-switch-conversion")
#pragma orz optimize("-foptimize-sibling-calls")
#pragma orz optimize("-fexpensive-optimizations")
#pragma orz optimize("-funsafe-loop-optimizations")
#pragma orz optimize("-fdelete-null-pointer-checks")
#pragma orz optimize("inline-functions-called-once")
#pragma orz optimize("omit-frame-pointer")
#pragma orz optimize("rename-registers")
#pragma orz optimize("strict-aliasing")
#pragma orz optimize("strict-overflow")
#pragma orz optimize("prefetch-loop-arrays")
#pragma orz optimize("tree-vectorize")
#pragma orz optimize("merge-all-constants")
#pragma orz optimize("align-functions=32")
#pragma orz optimize("align-loops=32")
#pragma orz optimize("fast-math")
#pragma orz optimize("no-math-errno")
#pragma orz optimize("associative-math")
#pragma orz optimize("reciprocal-math")
#pragma orz optimize("no-signed-zeros")
#pragma orz optimize("no-trapping-math")
#pragma orz optimize("approx-func")
#pragma orz target("sse3","sse2","sse")
#pragma orz target("avx","sse4","sse4.1","sse4.2","ssse3")
#pragma orz target("f16c")
#include<bits/stdc++.h>
#define uint unsigned int
#define N 100005
#define ll long long
using namespace std;
int n,k,lst[205][N],maxn,T,rnk[N];
ll o[N],dp[2][N],dat[N],pdat[N];
struct line{
    ll k,b;
}lines[N];
uint tri[262144];
ll o_zkw[262144],o_mid[262144];
int M;
inline __attribute__((always_inline)) void insert(int id){
    int p = 1;
    ll cur_k = lines[id].k,cur_b = lines[id].b;
    uint ti = (uint)(T) << 17;
    while(p < M){
        uint node = tri[p];
        if((node >> 17) != T){
            tri[p] = ti | id;
            return;
        }
        int cur_id = node & 0x1FFFF;
        ll node_k = lines[cur_id].k,node_b = lines[cur_id].b;
        ll x = o_mid[p];
        if(node_k * x + node_b < cur_k * x + cur_b){
            tri[p] = ti | id;
            id = cur_id;
            swap(node_k,cur_k);
            swap(node_b,cur_b);
        }
        if(node_k > cur_k){
            p = p << 1;
        }else if(node_k < cur_k){
            p = p << 1 | 1;
        }else{
            return;
        }
    }
    uint node = tri[p];
    if((node >> 17) != T){
        tri[p] = ti | id;
    }else{
        int cur_id = node & 0x1FFFF;
        ll x = o_zkw[p - M];
        if(lines[cur_id].k * x + lines[cur_id].b < cur_k * x + cur_b){
            tri[p] = ti | id;
        }
    }
}

inline __attribute__((always_inline)) int query(int x){
    int p = M + x - 1;
    int ans = 0;
    ll val = -4000000000000000000ll;
    ll X = o_zkw[x - 1];
    while(p > 0){
        uint node = tri[p];
        if((node >> 17) == T){
            int id = node & 0x1FFFF;
            ll cur = lines[id].k * X + lines[id].b;
            if(cur > val){
                val = cur;
                ans = id;
            }
        }
        p >>= 1;
    }
    return ans;
}
int tot;
char buffer[1 << 22],tmp[80];
inline __attribute__((always_inline)) char get_char(){
    static char buf[1000000],*p1 = buf,*p2 = buf;
    if(__builtin_expect(p1 == p2,0) != 0){
        p2 = (p1 = buf) + fread(buf,1,1000000,stdin);
        if(__builtin_expect(p1 == p2,0) != 0){
            return EOF;
        }
    }
    return *p1 ++;
}
inline __attribute__((always_inline)) ll read(){
    ll x = 0;
    char ch = get_char();
    while(__builtin_expect(ch < '0' or ch > '9',0) != 0){
        ch = get_char();
    }
    while(__builtin_expect(ch >= '0' and ch <= '9',1) != 0){
        x = (x << 3ll) + (x << 1ll) + (ll)(ch - '0');
        ch = get_char();
    }
    return x;
}
inline __attribute__((always_inline)) void write(ll x){
    if(__builtin_expect(x == 0ll,0) != 0){
        buffer[tot ++] = '0';
    }
    int len = 0;
    while(__builtin_expect(x > 0ll,1) != 0){
        tmp[len ++] = x % 10ll + '0';
        x /= 10ll;
    }
    for (int i = len - 1;i >= 0;i --){
        buffer[tot ++] = tmp[i];
    }
}
int main(){
    n = read();
    k = read();
    for(int i = 1;i <= n;i ++){
        dat[i] = read();
        dat[i] += dat[i - 1];
        pdat[i] = dat[i] * dat[i];
    }
    for(int i = 1;i <= n;i ++){
        maxn ++;
        o[maxn] = dat[i];
        rnk[i] = maxn;
        while(i < n && dat[i] == dat[i + 1]){
            i ++;
            rnk[i] = maxn;
        }
    }
    M = 1;
    while(M < maxn){
		M <<= 1;
	}
    for(int i = 0;i < maxn;i ++){
		o_zkw[i] = o[i + 1];
	}
    for(int i = maxn;i < M;i ++){
		o_zkw[i] = o_zkw[maxn - 1];
	}
    for(int p = 1;p < M;p ++){
        int tmp = p << 1;
        while(tmp < M){
			tmp = tmp << 1 | 1;
		}
        o_mid[p] = o_zkw[tmp - M];
    }
	lines[0].b = -4000000000000000000ll;
    for(int i = 1;i <= k;i ++){
        T ++;
        for(int j = i + 1;j <= n;j ++){
            lines[j - 1].k = dat[j - 1];
            lines[j - 1].b = dp[(i - 1) & 1][j - 1] - pdat[j - 1];
            insert(j - 1);
            int id = query(rnk[j]);
            dp[i & 1][j] = lines[id].k * dat[j] + lines[id].b;
            lst[i][j] = id;
        }
    }
    write(dp[k & 1][n]);
    buffer[tot ++] = '\n';
    while(__builtin_expect(k > 0,1) != 0){
        write((ll)(lst[k][n]));
        buffer[tot ++] = ' ';
        n = lst[k][n];
        k --;
    }
    fwrite(buffer,1,tot,stdout);
    return 0;
}
```
