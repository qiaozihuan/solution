[题目传送门](https://www.luogu.com.cn/problem/P8632)

## 思路
不难看出是 DP。

设 $dp_{i\ j}$ 表示前 $i$ 户人家，从中选择 $j$ 个集合点最小路径花费总和。

易得 

$$
dp_{i\ 1}=\sum_{j=1}^{i-1}t_j(d_i-d_j)
$$

$$
dp_{i\ 2}=\min_{j=1}^{i-1} \left\{dp_{j\ 1}+\sum_{k=j+1}^{i-1}t_k(d_i-d_k)\right\}
$$

化简上式得

$$
dp_{i\ 1}=d_i\sum_{j=1}^{i-1}t_j-\sum_{j=1}^{i-1}t_jd_j
$$

$$
dp_{i\ 2}=\min_{j=1}^{i-1} \left\{dp_{j\ 1}+d_i\sum_{k=j+1}^{i-1}t_k-\sum_{k=j+1}^{i-1}t_kd_k\right\}
$$

设

$$
\left\{\begin{matrix} 
sum_i=\sum_{j=1}^it_j\\  
ssum_i=\sum_{j=1}^it_jd_j
\end{matrix}\right.
$$

带入得

$$
dp_{i\ 1}=d_isum_{i-1}-ssum_{i-1}
$$

$$
dp_{i\ 2}=\min_{j=1}^{i-1}\left\{dp_{j\ 1}+d_i(sum_{i-1}-sum_j)-(ssum_{i-1}-ssum_j)\right\}
$$

化简得

$$
dp_{i\ 2}=\min_{j=1}^{i-1}\left\{dp_{j\ 1}+d_isum_{i-1}-d_isum_j-ssum_{i-1}+ssum_j\right\}
$$

去掉 $\min$ 得

$$
dp_{i\ 2}=dp_{j\ 1}+d_isum_{i-1}-d_isum_j-ssum_{i-1}+ssum_j
$$

移项得

$$
-dp_{j\ 1}-ssum_j=-d_isum_j-dp_{i\ 2}+d_isum_{i-1}-ssum_{i-1}
$$

等式两边同时取反得

$$
dp_{j\ 1}+ssum_j=d_isum_j+dp_{i\ 2}-d_isum_{i-1}+ssum_{i-1}
$$

不难发现是斜率优化，设

$$
\left\{\begin{matrix}
y=dp_{j\ 1}+ssum_j\\
x=sum_j\\
k=d_i\\
b=dp_{i\ 2}-d_isum_{i-1}+ssum_{i-1}
\end{matrix}\right.
$$

带入得 $y=kx+b$，标准的斜率优化。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,INF=(int)1e18+5;
int n,m,d[N],t[N],sum[N],ssum[N],dp[N][2];
deque<int>que;
double X(int id)
{
    return sum[id];
}
double Y(int id)
{
    return dp[id][0]+ssum[id];
}
double calc(int a,int b)
{
    if(X(a)==X(b))
        return INF;
    return (Y(a)-Y(b))/(X(a)-X(b));
}
bool check_front(int k)
{
    int a=que.front();
    que.pop_front();
    int b=que.front();
    que.push_front(a);
    return calc(a,b)<=k;
}
bool check_back(int node)
{
    int a=que.back();
    que.pop_back();
    int b=que.back();
    que.push_back(a);
    return calc(b,a)>=calc(a,node);
}
signed main()
{
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    {
        cin>>d[i]>>t[i];
        sum[i]=sum[i-1]+t[i];
        ssum[i]=ssum[i-1]+t[i]*d[i];
    }
    d[++n]=m;
    sum[n]=sum[n-1],ssum[n]=ssum[n-1];
    for(int i=1;i<=n;i++)
        dp[i][0]=d[i]*sum[i-1]-ssum[i-1];
    que.push_back(0);
    for(int i=1;i<=n;i++)
    {
        while(que.size()>=2&&check_front(d[i]))
            que.pop_front();
        int j=que.front();
        dp[i][1]=dp[j][0]+d[i]*sum[i-1]-d[i]*sum[j]-ssum[i-1]+ssum[j];
        while(que.size()>=2&&check_back(i))
            que.pop_back();
        que.push_back(i);
    }
    for(int i=1;i<=n;i++)
        dp[i][0]=dp[i][1];
    que.clear();
    que.push_back(0);
    for(int i=1;i<=n;i++)
    {
        while(que.size()>=2&&check_front(d[i]))
            que.pop_front();
        int j=que.front();
        dp[i][1]=dp[j][0]+d[i]*sum[i-1]-d[i]*sum[j]-ssum[i-1]+ssum[j];
        while(que.size()>=2&&check_back(i))
            que.pop_back();
        que.push_back(i);
    }
    for(int i=1;i<=n;i++)
        dp[i][0]=dp[i][1];
    que.clear();
    que.push_back(0);
    for(int i=1;i<=n;i++)
    {
        while(que.size()>=2&&check_front(d[i]))
            que.pop_front();
        int j=que.front();
        dp[i][1]=dp[j][0]+d[i]*sum[i-1]-d[i]*sum[j]-ssum[i-1]+ssum[j];
        while(que.size()>=2&&check_back(i))
            que.pop_back();
        que.push_back(i);
    }
    cout<<dp[n][1];
    return 0;
}
```
