怎么还不关通道，赶紧写篇题解。

---

首先给出本题暴力做法。

:::error[暴力做法：$0.8\times1\times0.4/0.2\times1$]

考虑使用 $n$ 次查询，第 $i$ 次查询查询 $(a_i,a_i)$，显然返回值是 $2a_i$。

直接模拟即可。

:::

发现暴力做法实在是太简洁太暴力了，几乎无法优化。因此我们抛弃这个思路。

考虑先满足 $A=2$ 的限制。这启示我们用两次查询来得到特殊值，进而推出所有值。发现第一次查以 $0$ 为中心的菊花、第二次查环就可以直接得到 $a_0$，这是好的。

:::info[做法]

- 菊花返回值之和为 $\sum_{i=1}^{n-1} a_0+a_i = (n-1)a_0+\sum_{i=1}^{n-1} a_i=(n-2)a_0+\sum_{i=0}^{n-1} a_i$；
- 环的返回值之和为 $\sum_{i=0}^{n-2} a_i+a_{i+1} = 2\sum_{i=0}^{n-1} a_i$。

此时可以用环的返回值之和求得 $\sum_{i=0}^{n-1} a_i$，进而得到 $(n-2)a_0$ 来确定 $a_0$。

:::

确定 $a_0$ 之后，可以得到**无序的** $a$ 数组。接下来需要还原顺序。

考虑暴力枚举 $a_1$。记我们目前正在枚举的 $a_1=x$，若 $a_0+x$ 在环的返回值出现过，我们就可以假定 $a_1=x$。由于数据是随机的，发生冲突的概率极低，因此可以假定这个做法是对的。确定 $a_1$ 后，也可以用类似的方法枚举 $a_2,a_3,\cdots a_{n-1}$。

但是这样会有问题，那就是最后确定的 $a$ 可能是正确的 $[a_0,a_1,a_2,\cdots,a_{n-1}]$，也可以是 $[a_0,a_{n-1},a_{n-2},\cdots,a_1]$。我们需要判断 $a_1$ 在 $a_0$ 的哪边进而确定答案。

此时会有几个思路：

:::warning[部分分思路 1：$1\times 0.7\times 0.8\times 0.9$]{open}

我会暴力！

考虑再花费一次查询来确定 $a_1$ 的值。我们第三次查询 $(a_0,a_1)$ 就可以确定了。

由于数据随机，$a_1=a_{n-1}$ 的概率极小。因此做法正确。

:::

发现这个思路还可以优化，于是得到部分分 2。

:::warning[部分分思路 2：$1\times 0.7\times 1\times 0.8$]{open}

我会加边！

在查询环的时候令 $(a_0,a_1)$ 出现两次也可以确定 $a_1$。只需要查找返回值中出现了两次的元素即可。

:::

可惜加边还是不优。有没有其他确定方向的方式呢？

:::warning[部分分思路 3：$1\times 0.7\times 1\times 1$]{open}

我会删边！

直接破环为链，删除 $(a_0,a_{n-1})$ 的询问。但是这样你不能直接推出 $a_0$ 了。

大胆一点，由于 $(a_0,a_{n-1})$ 的结果在菊花的查询结果内出现过，我们暴力枚举菊花的每一个结果并尝试令这个结果为 $(a_0,a_{n-1})$，然后依次推导出所有 $a$。时间复杂度为 $O(n^3)$。

由于数据随机，这个方法的正确性也有保证。

:::

---

发现此时最大的问题是 $(a_0,a_1)$ 出现了两次导致我们只有 $0.7$。必须要删除一条边了。

由于我们已经在环上删掉了 $(a_0,a_{n-1})$，再删去 $(a_0,a_1)$ 就会无法确定方向。故我们只能删掉菊花上的 $(a_0,a_1)$。这就引出了正解。

:::success[正解：$1\times1\times1\times1$]{open}

沿用部分分 3 的思路，继续优化。

考虑删掉菊花上的 $(a_0,a_1)$，直接在环的查询结果中暴力枚举。

时间复杂度为 $O(n^4)$，但是由于数据随机，我们可以上一大堆优化，例如判断求出来的 $a_0$ 是不是整数，如果不是整数就跳过。

加上该优化后时间复杂度大概是 $O(n^3)$。

:::

```cpp
#include<bits/stdc++.h>
using namespace std;
#define homo_number 114514
#define mod 998244353
//#define mod 1000000007
//#define int long long
vector<long long> ask(vector<int> x,vector<int> y);
vector<long long> game(int n)
{
    vector<long long> ret1,ret2,ans,fret2;
    vector<int> x,y;
    for(int i = 0; i < n; i++) ans.push_back(-1);
    for(int i = 2; i < n; i++)
    {
        x.push_back(0);
        y.push_back(i);
    }
    ret1=ask(x,y);//查询菊花
    ret1.push_back(-1);
    x.clear();
    y.clear();
    for(int i = 0; i < n-1; i++)
    {
        x.push_back(i);
        y.push_back(i+1);
    }
    ret2=ask(x,y);//查询链
    fret2=ret2;
    ret2.push_back(-1);
    unordered_map<long long,int> isvis,isans;
    __int128_t su1=0,su2=0,ssu1=0,ssu2=0;
    for(int i = 0; i < ret2.size()-1; i++)
    {
        ssu2+=ret2[i];
        if(i!=n-1) isvis[ret2[i]]=1;
    }
    for(int na = 0; na < fret2.size(); na++)//暴力枚举菊花缺失的(a_0,a_1)
    {
        su1=0,su2=0,ssu1=0;
        bool flg=1;
        ret1[n-2]=fret2[na];
        for(int i = 0; i < ret1.size(); i++) ssu1+=ret1[i];
        for(int nf = 0; nf < ret1.size()-1; nf++)//暴力枚举环缺失的(a_0,a_n-1)
        {
            su1=ssu1;
            su2=0;
            ret2[n-1]=ret1[nf];
            isans.clear();
            su2=ssu2+ret2[n-1];
            if(su2%2)
            {
                flg=0;
                continue;
            }
            su2/=2;
            su1-=su2;
            if(su1%(n-2))//a0不是整数
            {
                flg=0;
                continue;
            }
            su1/=(n-2);
            ans[0]=su1;
            isans[ans[0]]=1;
            flg=1;
            for(int i = 1; i < n; i++)
            {
                for(int j = 0; j < ret1.size(); j++)//尝试还原答案
                {
                    if(isvis.count(ret1[j]-ans[0]+ans[i-1]))
                    {
                        if(!isans[ret1[j]-ans[0]])
                        {
                            ans[i]=ret1[j]-ans[0];
                            isans[ret1[j]-ans[0]]=1;
                            break;
                        }
                    }
                    if(j==ret1.size()-1) flg=0;
                }
                if(flg==0) break;
            }
            if(flg==1)
            {
                break;
            }
        }
        if(flg==1)
        {
            break;
        }
    }
    return ans;
}
```
