从 [P1286](https://www.luogu.com.cn/problem/P1286) 过来的。

下文中令 $m = \frac{n(n-1)}{2}$，称输入的数组为 $\text{sum}_1 \sim \text{sum}_m$，要求的 $n$ 个数升序排列为 $a_1 \le a_2 \le \cdots \le a_n$。

依旧可以考虑先把 $\text{sum}$ 数组升序排列，则有 $\text{sum}_1 = a_1 + a_2,\ \text{sum}_2 = a_1 + a_3$。

如果像 P1286 一样枚举 $a_1$，单纯枚举的时间复杂度已经达到 $O(V)$，其中 $V$ 为值域 $\le 1 \times 10^8$，不可取。

于是考虑枚举可能性较少的值。

容易想到枚举 $\text{sum}$ 数组里的 $\text{sum}_i = a_2 + a_3$，此时可以计算得到 $a_1, a_2, a_3$ 的具体值；同时可以确定 $\text{sum}$ 数组中剩下的最小值必为 $a_1+a_4$ 从而推出 $a_4$。

有了 $a_4$ 后可以把 $a_2+a_4$ 和 $a_3+a_4$ 从 $\text{sum}$ 中去掉，此时又可以确定 $\text{sum}$ 数组中剩下的最小值必为 $a_1+a_5$ 从而推出 $a_5$，再以此类推即可推出整个 $a$ 数组。

由于 $a_2 + a_3$ 只可能小于等于 $a_1 + a_k(4 \le k \le n)$，故 $\text{sum}_i$ 一定出现在前 $n$ 个数里，$i$ 从 $3$ 枚举到 $n$ 即可。

从 $\text{sum}$ 中删除数据可以使用 set，考虑到可能有重复和，使用可重集 multiset。

判断等值的 $\text{sum}_i = a_2 + a_3$ 是否尝试过可以开一个桶存，由于每个数只有尝试过和未尝试两种情况，使用 bitset 压缩空间。

时间复杂度 $O(n^3 \log n)$。

注意题目要求正整数解，在求解时判断算出的 $a_i$ 是否 $> 0$，否则跳过即可。

:::success[Code]
```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <bitset>
#include <set>
using namespace std;
int n,m,sum[90001];
bitset<100000000> st;
void solve()
{
    st.reset();
    sort(sum+1,sum+m+1);
    vector<vector<int>> ans;//存答案
    for(int i=3;i<=n;i++)//i从3枚举到n即可
    {
        if(st[sum[i]]) continue;
        st[sum[i]]=1;
        //计算a1,a2,a3
        int a1=(sum[1]+sum[2]-sum[i])/2;
        int a2=sum[1]-a1;
        int a3=sum[2]-a1;
        if(a1<=0||a2<=0||a3<=0) continue;
        vector<int> pre(n+1);//存储当前答案
        pre[1]=a1;
        pre[2]=a2;
        pre[3]=a3;
        multiset<int> s(sum+1,sum+m+1);//复制sum数组到multiset里
        s.erase(s.find(a1+a2));
        s.erase(s.find(a1+a3));
        auto iitt=s.find(a2+a3);
        if(iitt==s.end()) continue;//判断一下是否存在
        s.erase(iitt);
        bool flag=true;
        for(int i=4;i<=n;i++)
        {
            int nxt=*s.begin()-a1;//当前最小的sum
            pre[i]=nxt;
            if(pre[i]<=0)
            {
                flag=false;
                break;
            }
            for(int j=1;j<i;j++)//把当前值和以前计算出来的值之和从multiset里删去
            {
                auto it=s.find(pre[j]+nxt);
                if(it==s.end())
                {
                    flag=false;
                    break;
                }
                s.erase(it);
            }
            if(!flag) break;//不可行则退出
        }
        if(flag&&s.empty())
        {
            ans.push_back(pre);
        }
    }
    cout<<ans.size()<<'\n';
    for(auto &res:ans)
    {
        sort(res.begin(),res.end());//升序输出
        for(int i=1;i<=n;i++)
        {
            cout<<res[i]<<" ";
        }
        cout<<'\n';
    }
}
int main()
{
    cin>>n;
    m=n*(n-1)/2;
    for(int i=1;i<=m;i++)
    {
        cin>>sum[i];
    }
    solve();
    return 0;
}
```
:::

写得好丑 qwq。
