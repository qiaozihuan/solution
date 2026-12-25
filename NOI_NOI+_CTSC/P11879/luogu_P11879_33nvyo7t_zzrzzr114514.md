## 题意

给出 $n$ 个知识点，每一个知识点有两种学习方式：

1. 在学习了所有前置知识后，耗费 $a_i$ 的代价学习
2. 直接耗费 $b_i$ 的代价学习。

求学习知识点 $X$ 的最小代价。

## 解析

我们考虑将知识点 $u$ 拆成两个节点 $u_1$ $u_2$，将所有节点 $u$ 的依赖 $v$ 的 $v_2$ 向 $u_1$ 连一条边权为 $\infty$ 的边。从 $S$ 向 $u_1$ 连一条边权为 $a_i$ 的边，从 $u_1$ 向 $u_2$ 连一条边权为 $b_i$ 的边。

为什么这么建呢？我们考虑知识点 $u$ 被学习，此时代价为 $S$ 到 $u_2$ 的最小割。我们有两种割法：

1. 割去 $S$ 到 $u_1$ 的边，由于前置知识 $v$ 的节点 $v_2$ 有一条 $\infty$ 的边，付出的总代价为 $a_u$ 与学习所有前置知识的代价。
2. 割去 $u_1$ 和 $u_2$ 之间的边，付出的总代价为 $b_u$。

这两种方法恰好对应题目中的两种学习方法，由于知识点 $X$ 必须学，我们建一条 $X_2$ 到 $T$ 的边权为 $\infty$ 的边，这样跑出原图的最小割就是学习知识点 $X$ 的最小代价。

## AC 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll=long long;

template<typename T>
struct HLPP
{
    struct edge
    {
        int v,rev; T w;
        edge()=default;
        edge(int v,int rev,const T& w)
            :v(v),rev(rev),w(w){}
    };

    int n,s,t,maxh;
    vector<vector<edge>> gra;
    vector<int> h;
    vector<int> cnt;
    vector<T> exf;
    vector<bool> inb;
    vector<vector<int>> b;

    HLPP(int n):n(n),maxh(0),gra(n),
                h(n),cnt(n),exf(n),
                inb(n),b(n<<1|1){}

    void adde(int u,int v,const T& w,const T& rw=0)
    {
        gra[u].emplace_back(v,gra[v].size(),w);
        gra[v].emplace_back(u,gra[u].size()-1,rw);
    }

    void addb(int u)
    {
        if(inb[u]) return;
        if(u==s||u==t) return;

        inb[u]=true;
        b[h[u]].emplace_back(u);
        if(h[u]>maxh) maxh=h[u];
    }

    bool bfs()
    {
        fill(h.begin(),h.end(),n<<1);
        h[t]=0;
        queue<int> q;
        q.emplace(t);
        while(!q.empty())
        {
            int u=q.front();
            q.pop();
            for(auto& [v,rev,w]:gra[u])
            {
                if(gra[v][rev].w==0) continue;
                if(h[v]!=n<<1) continue;

                h[v]=h[u]+1;
                q.emplace(v);
            }
        }

        if(h[s]==n<<1) return true;

        h[s]=n;
        for(int i=0;i<n;++i)
        {
            if(h[i]<n)
            {
                ++cnt[h[i]];
            }
        }
        return false;
    }

    void relabel(int u)
    {
        if(h[u]<n&&!--cnt[h[u]])
        {
            for(int i=0;i<n;++i)
            {
                if(h[u]<=h[i]&&h[i]<n)
                {
                    h[i]=n+1;
                }
            }
            return;
        }

        h[u]=n<<1;
        for(auto& [v,rev,w]:gra[u])
        {
            if(w==0) continue;
            if(h[v]<h[u]) h[u]=h[v];
        }
        ++h[u];
        if(h[u]<n)
        {
            ++cnt[h[u]];
        }
    }

    void push(int u)
    {
        while(exf[u]!=0)
        {
            for(auto& [v,rev,w]:gra[u])
            {
                if(w==0) continue;
                if(h[u]!=h[v]+1) continue;

                T flow=min(w,exf[u]);
                w-=flow;
                gra[v][rev].w+=flow;
                exf[u]-=flow;
                exf[v]+=flow;
                addb(v);
                if(exf[u]==0) return;
            }
            relabel(u);
        }
    }

    int getu()
    {
        while(maxh>=0&&b[maxh].empty()) --maxh;
        if(maxh<0) return -1;
        int u=b[maxh].back();
        b[maxh].pop_back();
        inb[u]=false;
        return u;
    }


    T maxf(int s_,int t_)
    {
        s=s_,t=t_;

        if(bfs()) return 0;

        for(auto& [v,rev,w]:gra[s])
        {
            if(w==0) continue;

            T flow=w;
            w-=flow;
            gra[v][rev].w+=flow;
            exf[s]-=flow;
            exf[v]+=flow;
            addb(v);
        }

        int u;
        while(~(u=getu()))
        {
            push(u);
        }

        return exf[t];
    }
};

constexpr int INF=0x3f3f3f3f;

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);


    int n,m;
    cin>>n>>m;
    int s=0;
    int t=1;

    // 这里 u_1 对应 u<<1
    // 这里 u_2 对应 u<<1|1

    HLPP<int> gra((n+1)<<1);
    while(m--)
    {
        int x,y;
        cin>>x>>y;
        gra.adde(x<<1|1,y<<1,INF);
    }
    for(int i=1;i<=n;++i)
    {
        int a;
        cin>>a;
        gra.adde(s,i<<1,a);
    }
    for(int i=1;i<=n;++i)
    {
        int b;
        cin>>b;
        gra.adde(i<<1,i<<1|1,b);
    }
    int x;
    cin>>x;
    gra.adde(x<<1|1,t,INF);
    cout<<gra.maxf(s,t);
}
```
