# P13662 题解

比较简单的 T1，貌似不用判无解就能过。

讲得很详细，应该很容易理解的。

## 思路

$a$ 数组是 $q$ 的前缀 $\min$，因此 $a$ 是不升的，如果出现某个 $i (1 \le i < n)$ 使得 $a_i \neq a_{i+1}$，那么 $q_{i+1}=a_{i+1}$，对于 $b$ 数组同理。

所以我们初步可以确定出某些位置的数字，令 $flag_i$ 表示数字 $i$ 存在于 $q$ 的哪个位置，如果为 $0$ 则表示尚不确定。

由于这是一个 $0$ 到 $n-1$ 的排列，所以整个序列的最小值就是 $0$，也就是 $a_n=b_1=0$，如果整个 $a$ 或 $b$ 为 $0$ 那我们就肯定可以确定了 $0$ 的位置在最左或最右，否则 $a$ 和 $b$ 中肯定会出现一个 $>0$ 的位置，那么根据最前面我们提到的方法，也可以确定 $0$ 的位置。

考虑拆贡献，计算 $\text{mex} = 0,1,2,\cdots$ 的贡献。

令 $l=r=flag_0$，然后去找 $flag_1$ 即 $1$ 应该在的位置，如果 $flag_1 < l$，则左端点可以在 $[flag_1+1,l]$ 之间选，右端点在 $[r,n]$ 之间选，得到的区间的 $\text{mex}$ 都是 $1$，那么这个贡献直接就可以计算了，即 $(l-flag_1) \times (n-r+1)$ 然后 $l \leftarrow flag_1$。$flag_1>r$ 的情况也是同样的道理，这里不细说了。

对于 $cur = 1,2,3,\cdots$ 都是同样的方法，找 $flag_{cur}$ 即 $cur$ 所在的位置，按照上面的方法看看 $cur$ 是在左边还是右边即可，然后计算贡献。

那么如果不存在 $flag_{cur}$ 呢？那就说明 $cur$ 这个数字应该出现在 $[l,r]$ 里面，这个我们来证明一下，区间 $[l,r]$ 中已经存在 $0,1,2,\cdots,cur-1$ 这些数字，那么，$a_r,a_{r+1},a_{r+2},\cdots$ 与 $b_l,b_{l-1},b_{l-2},\cdots$ 这些位置都是 $0$，而 $a_{l-1},a_{l-2},\cdots$ 与 $b_{r+1},b_{r+2},\cdots$ 这些位置都是不确定的，如果 $cur$ 真的存在于左边或右边，那么它肯定会被 $a,b$ 其中一个数组所记录到，假设它被 $a$ 记录到，也就是 $a$ 中存在一段 $\cdots,cur+\Delta,cur,cur-\Delta',\cdots$，那我们就可以确定出 $cur$ 的位置了，那要是 $cur$ 一直往左延伸到最左边，那也是可以确定 $cur$ 就是在最左边的，那有人要问了，如果 $cur$ 左边出现更小的数字，那会不会造成 $a$ 数组里面不出现 $cur$ 这个数字呢？嗯可以说这个假设不成立，因为比 $cur$ 小的数字都在 $[l,r]$ 里面了，不会出现在前面的，即如果 $cur$ 不在 $[l,r]$ 里面，它肯定会被 $a,b$ 其中一个记录一次。

所以我们可以开一个变量记录 $[l,r]$ 里面还有几个位置可选，每一次让 $cur$ 在里面选一个填进去即可，也就是贡献要乘上这个数量。

如果无解，那么就是 $cur$ 往 $[l,r]$ 里面放但是没位置放了，这里不用特判，如果没位置的话 $cnt$ 会乘上一个 $0$，与 $ans$ 相乘得 $0$，就不用管太多了，这个具体体现请看代码。

## 代码

如果理解整个过程了，那么就很容易写了。

```cpp
const int N=200005;
const int mod=998244353;

int T,n;
int a[N],b[N];
int f[N];
int flag[N];

i32 main() {
    read(T);
    while (T--) {
        read(n);
        _rep(i,1,n) read(a[i]);
        _rep(i,1,n) read(b[i]);
        _rep(i,0,n) f[i]=-1,flag[i]=false;
        f[1]=a[1];
        _rep(i,2,n) if (a[i]!=a[i-1]) f[i]=a[i];
        f[n]=b[n];
        _rrep(i,n-1,1) if (b[i]!=b[i+1]) f[i]=b[i];
        _rep(i,1,n) if (~f[i]) flag[f[i]]=i;
        int l=flag[0],r=flag[0],cur=1,cnt=1;
        int ans=0;
        while (cur<=n-1) {
            if (flag[cur]) {
                int p=flag[cur];
                if (p<l) {
                    ans=(ans+((l-p)*(n-r+1)%mod)*cur)%mod;
                    l=p;
                } else {
                    // assert(p>r); // 如你所见在题面修改前确信它有解所以加了个 assert 导致爆掉一个点
                    ans=(ans+(l*(p-r)%mod)*cur)%mod;
                    r=p;
                }
            } else cnt=cnt*(r-l+1-cur)%mod;
            cur++;
        }
        ans=(ans+n)%mod;
        ans=ans*cnt%mod;
        writeln(ans);
    }
    return 0;
}
```
