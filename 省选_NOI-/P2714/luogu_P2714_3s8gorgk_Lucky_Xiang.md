# 题目

[P2714](https://www.luogu.com.cn/problem/P2714)

# 分析

满足条件 $\gcd(a_i,a_j,a_k,a_l)=1$ 的四元组个数是不好直接求出的，但是满足条件 $d\mid\gcd(a_i,a_j,a_k,a_l)$ 的四元组个数是很好求的，其个数 $f(d)=\operatorname{C}_k^4$，其中 $k$ 表示序列中为 $d$ 的倍数的数的个数。

设满足条件 $\gcd(a_i,a_j,a_k,a_l)=d$ 的四元组个数为 $g(d)$，则 $f(n)=\sum_{n\mid d}g(d)$。由莫比乌斯反演，$g(n)=\sum_{n\mid d}\mu({d\over n})f(d)$，答案就很好求出来了。

# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const int mn=10010;
const int N=10000;
int n,x;
int c[mn];
int p[mn],tot,mu[mn];
LL f[mn],g[mn];
bool st[mn];
void init()
{
    mu[1]=1;
    for(int i=2;i<=N;i++)
    {
        if(!st[i])p[++tot]=i,mu[i]=-1;
        for(int j=1;i*p[j]<=N;j++)
        {
            st[i*p[j]]=1;
            if(i%p[j]==0)
            {
                mu[i*p[j]]=0;
                break;
            }
            mu[i*p[j]]=-mu[i];
        }
    }
}
LL C(LL n)
{
    return n *(n-1)/2 *(n-2)/3 *(n-3)/4;
}
int cnt;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    init();
    while(cin>>n)
    {
        for(int i=1;i<=N;i++)c[i]=f[i]=g[i]=0;
        for(int i=1;i<=n;i++)
        {
            cin>>x;
            c[x]++;
        }
        for(int k=1;k<=N;k++)
        {
            cnt=0;
            for(int i=k;i<=N;i+=k)
            {
                cnt+=c[i];
            }
            f[k]=C(cnt);
        }
        for(int k=1;k<=N;k++)
        {
            for(int i=k;i<=N;i+=k)
            {
                g[k]+=mu[i/k]*f[i];
            }
        }
        cout<<g[1]<<endl;
    }
    return 0;
}
```
