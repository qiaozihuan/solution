## 题面分析

跟[板子](https://www.luogu.com.cn/problem/P3806)差不多，本题要求 $\sum\limits_{i=1}^n{\sum\limits_{j=i+1}^{n}{dis(i,j)\cdot[L \le dis(i,j) \le R]}}$。

到每个点之后计算的时候先把子树中的点按深度排个序，双指针跑两遍分别找出 $dis_u + dis_v \leq R$ 和 $dis_u + dis_v \leq L - 1$ 的点对 $(u,v)$，减一下就出答案了。

### 关于具体实现

排序后的深度序列，对其先求一次前缀和方便计算双指针中间一段的贡献和。

分别对 $R$ 和 $L - 1$ 求一次，用 $R$ 算出来的减去 $L - 1$ 算出来的就是要求的贡献。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

int rd()//快读

const int N = 1e6 + 5;
int n,L,R,rt;
vector<int> adj[N];

int siz[N],mx[N],dis[N];
bool vis[N];

void getrt(int u,int fa,int sum)
{
    siz[u] = 1,mx[u] = 0;
    for(auto v : adj[u])
    {
        if(v == fa || vis[v]) continue;
        getrt(v,u,sum);
        siz[u] += siz[v];
        mx[u] = max(mx[u],siz[v]);
    }
    mx[u] = max(mx[u],sum - mx[u]);
    if(mx[u] <= mx[rt]) rt = u;
}

vector<int> vec;

void getdis(int u,int fa)
{
    vec.push_back(dis[u]);
    for(auto v : adj[u])
    {
        if(v == fa || vis[v]) continue;
        dis[v] = dis[u] + 1;
        getdis(v,u);
    }
}

int s[N];

int clac(int u,int w)
{
    vec.clear();
    vec.push_back(0);
    dis[u] = w;
    getdis(u,0);
    sort(vec.begin(),vec.end());
    for(int i = 1;i < vec.size();i++) s[i] = s[i - 1] + vec[i];
    int l = 1,r = vec.size() - 1;
    int ans = 0;
    while(l <= r)
    {
        while(l <= r && vec[l] + vec[r] > R) r--;
        if(l > r) break;
        ans += s[r] - s[l] + vec[l] * (r - l);
        l++;
    }
    l = 1,r = vec.size() - 1;
    while(l <= r)
    {
        while(l <= r && vec[l] + vec[r] > L - 1) r--;
        if(l > r) break;
        ans -= s[r] - s[l] + vec[l] * (r - l);
        l++;
    }
    return ans;
}

int ans,maxs;

void solve(int u)
{
    vis[u] = 1;
    ans += clac(u,0);
    for(auto v : adj[u])
    {
        if(vis[v]) continue;
        ans -= clac(v,1);
        mx[rt = 0] = n;
        getrt(v,u,siz[v]);
        solve(rt);
    }
}

signed main()
{
    n = rd(),L = rd(),R = rd();
    for(int i = 2;i <= n;i++)
    {
        int x = rd();
        adj[x].push_back(i);
        adj[i].push_back(x);
    }
    mx[0] = n;
    getrt(1,0,n);
    solve(rt);
    cout << ans;
    return 0;
}
```
