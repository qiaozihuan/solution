# 题目链接

[P5999 - [CEOI 2016] kangaroo](https://www.luogu.com.cn/problem/P5999)

# 解题思路 & 参考代码

插入 trick 优化 dp。

这个题意说人话就是问你有几个 $1 \sim n$ 的排列 $a$ 满足：

- $a_1 = s$，$a_n = t$。
- 对于任意 $i \in [2,n-1]$，都有 $a_i > \max(a_{i-1},a_{i+1})$ 或 $a_i < \min(a_{i-1},a_{i+1})$。

那么我们考虑从小到大插入每一个数，设 $f_{i,j}$ 表示插入了 $1 \sim i$，分成 $j$ 段的方案数，有转移：

- 插入到某一个连续段的开头或结尾，由于是从小到大插入，因此一定爆炸了，这种情况不需要转移。
- 合并两个连续段，此时有转移：
  $$f_{i,j} \gets (j - [i>s] - [i>t]) \times f_{i-1,j-1}$$
- 添加一个独立的连续段，此时有转移：
  $$f_{i,j} \gets j \times f_{i-1,j+1}$$

那么就做完了，时间复杂度 $O(n^2)$。

:::info[参考代码]
```cpp
ll n,s,t;
ll f[2010][2010];
void solve()
{
    cin>>n>>s>>t;
    f[1][1]=1;
    forl(i,2,n)
        forl(j,1,i)
        {
            if(i!=s && i!=t)
                add(f[i][j],j*f[i-1][j+1]+f[i-1][j-1]*(j-(i>s)-(i>t)));
            else
                add(f[i][j],f[i-1][j-1]+f[i-1][j]);
        }
    cout<<f[n][1]<<endl;
}
```
:::
