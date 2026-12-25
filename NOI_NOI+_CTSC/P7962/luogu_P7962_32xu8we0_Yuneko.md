# 题目链接

[P7962 [NOIP2021] 方差](https://www.luogu.com.cn/problem/P7962)

# 解题思路

直接做不好做，设 $S = \displaystyle\sum_{i=1}^{n} a_i$，考虑先化简原来的式子：

$$
(\frac{1}{n}\sum_{i=1}^{n} (a_i - \frac{1}{n}S)^2) \times n^2\\

= n\sum_{i=1}^{n} (a_i - \frac{1}{n}S)^2\\

= n\sum_{i=1}^{n} a_i^2 + S^2 - 2S\sum_{i=1}^{n}a_i\\

= n\sum_{i=1}^{n} a_i^2 + S^2 - 2S^2\\

= n\sum_{i=1}^{n} a_i^2 - S^2\\

= n\sum_{i=1}^{n} a_i^2 - (\sum_{i=1}^{n} a_i)^2\\
$$

我们设初始有四个数 $d,a,b,c$，一次操作操作的三个数为 $a,b,c$，初始这个序列的差分序列为 $a-d,b-a,c-b$，进行一次操作后，这个序列变为 $a-d,a+c-b,c$，此时这个序列的差分序列为 $a-d,c-b,b-a$，那么不难发现，一次操作等价于选取差分序列中**相邻**的两个数字进行交换。

那么容易推广到我们可以任意交换差分序列相邻的两个数字，原因显然。

由于 $a$ 是单调不降的，所以差分序列的所有数一定 $\ge 0$。

考虑如何重排差分序列才能使得方差最小，感性理解一下，重排后的差分序列一定是先减少后增加，即重排后的差分序列是**单谷**的。

注意到按照差分序列的值从小到大做时，数字只会放在最左边或最右边的没放数的位置，于是我们可以考虑 dp，$f_{i,j}$ 表示考虑完了前 $i$ 个数，当前 $\sum a_i = j$ 时，$\sum a_i^2$ 的最小值是多少。

考虑如何转移，我们进行分讨：

- 如果数字放在最右边，那么有转移：
  $$f_{i,j} + (\sum_{k=1}^{i} b_k)^2 \to f_{i+1,j+\sum_{k=1}^{i} b_k}$$
- 如果数字放在最左边，那么有转移：
  $$f_{i,j} + i \times b_i^2 + 2b_i \times j \to f_{i+1,j + b_i \times i}$$

记 $V$ 为值域大小，直接朴素转移即可做到 $O(n^2V)$ 的复杂度。

注意到差分序列非 $0$ 项只会有 $O(V)$ 项，且 $0$ 只会在最前面处理，放左放右都一样，所以直接特判就行了。

时间复杂度 $O(nV^2)$。

:::info[参考代码]
```cpp
ll n,maxn;
ll a[10010],b[10010],pre[10010],f[2][500010];
void solve()
{
    cin>>n;
    forl(i,1,n)
        cin>>a[i];
    forl(i,1,n-1)
        b[i]=a[i+1]-a[i];
    sort(b+1,b+n);
    forl(i,1,n-1)
        pre[i]=pre[i-1]+b[i];
    maxn=a[n];
    ll st=1;
    while(st<=n-1 && !b[st])
        st++;
    forl(i,1,n*maxn)
        f[(st+1)&1][i]=LM;
    forl(i,st,n-1)
    {
        forl(j,0,maxn*n)
            f[i&1][j]=LM;
        forl(j,0,maxn*n)
            Min(f[i&1][j+pre[i]],f[(i+1)&1][j]+pre[i]*pre[i]),
            Min(f[i&1][j+b[i]*i],f[(i+1)&1][j]+j*2*b[i]+b[i]*b[i]*i);
    }
    ll ans=LM;
    forl(i,0,(n-1)*maxn)
        if(f[(n-1)&1][i]!=LM)
            Min(ans,n*f[(n-1)&1][i]-i*i);
    cout<<ans<<endl;
}
```
:::
