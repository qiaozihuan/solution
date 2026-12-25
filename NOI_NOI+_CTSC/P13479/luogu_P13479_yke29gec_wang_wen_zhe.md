## 题意

对于每一个非负整数，令它的权值为二进制下数位为 $1$ 的位对应的值之和，每个位对应的值固定但未知。现在给定一个序列，是一段连续非负整数的权值组成的，预测序列下个数是什么，或报告未知。

## 做法

下面的操作都是在模意义下的。

对于一个非负整数 $n$，将其变成 $n+1$ 后增量取决于 $n+1$ 质因子 $2$ 的数量（也可理解为二进制下末尾 $0$ 的数量），记为 $k$，则

$$
S_{n+1}-S_{n}=C_k-\sum_{i=0}^{k-1}C_i=D_k
$$

其中 $D$ 随 $C$ 的变化而变化（即不固定）。

由于 $N\le1000$，所以序列中只有至多一个数末尾 $0$ 的数量大于 $10$。我们考虑枚举序列中第一个数所属的整数 $r$ 的二进制后 $10$ 位，验证相同的 $k$ 对应的 $D_k$ 是否相同。如果相同，则根据 $r+N$ 的 $k$ 对应的 $D_k$ 求出下一项，如果 $D_k$ 未被确定，则未知。若有多个合法的下一项，同样未知。

时间复杂度是 $O(2^kn)$ 的，这里 $k=10$。

## 参考实现

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=10007;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int v2[1024];
    for(int i=1;i<1024;i++)
        v2[i]=__builtin_ctz(i);
    int T;cin>>T;
    for(int tc=1;tc<=T;tc++)
    {
        int n;cin>>n;
        vector<int>a(n);
        for(auto &i:a) cin>>i;
        cout<<"Case #"<<tc<<": ";
        if(n==1) {cout<<"UNKNOWN\n";continue;}
        n--;
        vector<int>diff(n);
        for(int i=0;i<n;i++)
            diff[i]=(a[i+1]-a[i]+mod)%mod;
        int ans=-1;
        bool unknown=false;
        for(int r0=0;r0<1024&&!unknown;r0++)
        {
            int mp[10];
            fill(mp,mp+10,-1);
            bool ok=true;
            for(int i=0;i<n;i++)
            {
                int low=(r0+i)&1023;
                if(low==0) continue;
                int t=v2[low];
                int val=diff[i];
                if(mp[t]==-1) mp[t]=val;
                else if(mp[t]!=val) {ok=false;break;}
            }
            if(!ok) continue;
            int lowTar=(r0+n)&1023;
            if(!lowTar) unknown=true;
            else
            {
                int t2=v2[lowTar];
                if(mp[t2]==-1) unknown=true;
                else
                {
                    int cand=(a.back()+mp[t2])%mod;
                    if(ans==-1) ans=cand;
                    else if(ans!=cand) unknown=true;
                }
            }
        }
        if(unknown||ans==-1) cout<<"UNKNOWN\n";
        else cout<<ans<<"\n";
    }
    return 0;
}
```
:::
