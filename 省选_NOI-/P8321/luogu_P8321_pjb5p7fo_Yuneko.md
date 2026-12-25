# 题目链接

[P8321 『JROI-4』沈阳大街 2](https://www.luogu.com.cn/problem/P8321)

# 解题思路 & 参考代码

延后处理 trick。

我们考虑这东西怎么样处理才能将贡献延后。

将长度为 $n$ 的 $a,b$ 序列合并成一个长度为 $2n$ 的序列 $d$，并按照权值从大到小排序，$c_i$ 表示序列 $d$ 的第 $i$ 个数初始位于 $a$ 序列还是 $b$ 序列。

考虑对序列 $d$ 进行 dp，$f_{i,j}$ 表示考虑到 $d$ 序列前 $i$ 个数，匹配完 $j$ 对后的价值总和。

考虑如何转移：

- 第一种转移是第 $i$ 个数进行了匹配，那么显然一个匹配的两个数必须是异色的，我们设 $s = \displaystyle\sum_{l=1}^{i-1} [c_l \neq c_i]$，同时由于原式中是 min 且 $d$ 序列是从大到小排序的，则我们可以直接取第 $i$ 个数的权值，故有转移：
  $$f_{i-1,j-1} \times c_i \times \max(s-(j-1),0) \to f_{i,j}$$
- 第二种转移是第 $i$ 个数不进行匹配，这是平凡的，有转移：
  $$f_{i-1,j} \to f_{i,j}$$

时间复杂度 $O(n^2)$。

:::info[参考代码]
```cpp
ll n,x,F=1;
pii a[10010];
ll f[2][5010];
bool cmp(pii x,pii y){
    return x.x>y.x;
}
void solve()
{
    cin>>n;
    forl(i,1,n)
        cin>>x,
        a[i]={x,0};
    forl(i,1,n)
        cin>>x,
        a[i+n]={x,1};
    n*=2;
    sort(a+1,a+1+n,cmp);
    f[0][0]=1;
    forl(i,1,n)
    {
        forl(j,0,i/2)
            f[i&1][j]=0;
        ll S=0;
        forl(j,1,i-1)
            S+=a[i].y!=a[j].y;
        forl(j,0,i/2)
        {
            if(j && S>(j-1))
                add(f[i&1][j],f[(i+1)&1][j-1]*(S-(j-1))%mod*a[i].x%mod);
            add(f[i&1][j],f[(i+1)&1][j]);
        }
    }
    forl(i,1,n/2)
        F=F*i%mod;
    cout<<f[n&1][n/2]*pw(F,mod-2,mod)%mod<<endl;
}
```
:::
