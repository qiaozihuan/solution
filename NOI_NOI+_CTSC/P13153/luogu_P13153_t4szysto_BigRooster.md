离散化显然，但是现在需要使得分配尽量均匀。

先建图，是简单的，分层：源点、警局、区块、汇点。

考虑让所有警局的最大值不要太大的方法，可以在左侧为每个警局设定流量上限，这个上限显然是单调的，可以二分。若右侧全部流满，则代表这个上限还能全分完。

考虑让所有警局的最小值不要太小的方法，设定下限做不到，但是可以依旧设定流量上限，如果左侧的边都流满了，说明至少所有边都能干足够的活，也就是如果允许更大的边不会使最小值更小（考虑增广的性质）。

设第一次二分出的最小值为 $r$，第二次二分的最大值为 $l$，先不加证明地令 $r-l$ 为答案。

然后考虑构造一个流，使得左侧的最小值真的为 $l$，右侧的最大值真的为 $r$。

从 $F_l$ 开始，由增广路算法的正确性可知，可以进行增广得到流 $F_r$，此时最小值不会变小，而存在最大值为 $r$ 的合法流，因此此时的流就是差 $r-l$ 的合法流，又有二分的正确性，因此答案正确。

复杂度方面，区块数是 $O(n^2)$ 的，特殊图上 Dinic 没什么被卡的机会。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define inf 2000000000000000000ll
using namespace std;
struct maxflow
{
    vector<vector<tuple<int,int,int>>>g,h;
    vector<int>dep;
    vector<int>cur;
    int n;
    int s,t;
    void init(int n,int s,int t)
    {
        this->n=n,this->s=s,this->t=t;
        g.resize(n+1);
        dep.resize(n+1);
        cur.resize(n+1);
    }
    void add(int u,int v,int w)
    {
        g[u].push_back({v,w,(int)g[v].size()});
        g[v].push_back({u,0,(int)g[u].size()-1});
    }
    bool bfs()
    {
        fill(dep.begin(),dep.end(),-1);
        fill(cur.begin(),cur.end(),0);
        queue<int>q;
        q.push(s);
        dep[s]=1;
        while(!q.empty())
        {
            auto u=q.front();
            q.pop();
            for(auto [v,w,r]:h[u])
                if(dep[v]==-1&&w>0)
                    dep[v]=dep[u]+1,q.push(v);
        }
        return ~dep[t];
    }
    int dfs(int u,int lim)
    {
        if(u==t) return lim;
        for(int &i=cur[u];i<(int)h[u].size();i++)
        {
            auto &[v,w,r]=h[u][i];
            if(w==0||dep[v]!=dep[u]+1) continue;
            int f=dfs(v,min(lim,w));
            if(f>0)
            {
                w-=f;
                get<1>(h[v][r])+=f;
                return f;
            }
            else dep[v]=-1;
        }
        return 0;
    }
    int dinic()
    {
        int res=0,r;
        while(bfs())
            while(r=dfs(s,inf))
                res+=r;
        return res;
    }
};
main()
{
    // ifstream cin(".in",ios::in);
    // ofstream cout(".out",ios::out);
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int T;
    cin>>T;
    for(int tc=1;tc<=T;tc++)
    {
        int n,m,k;
        cin>>n>>m>>k;
        vector<tuple<int,int,int,int>>a(k+1);
        vector<pair<int,int>>pos(k+1);
        vector<int>ls;
        for(int i=1;i<=k;i++)
        {
            auto &[r,c]=pos[i];
            int d;
            cin>>r>>c>>d;
            int lx=max(0ll,r-d-1),ly=max(0ll,c-d-1);
            int rx=min(n,r+d),ry=min(m,c+d);
            // cout<<lx<<" "<<ly<<" "<<rx<<" "<<ry<<endl;
            ls.push_back(lx),
            ls.push_back(ly),
            ls.push_back(rx),
            ls.push_back(ry);
            a[i]={lx,ly,rx,ry};
        }
        sort(ls.begin(),ls.end());
        ls.erase(unique(ls.begin(),ls.end()),ls.end());
        auto rk=[&](int x)->int
        {
            return (lower_bound(ls.begin(),ls.end(),x)-ls.begin());
        };
        for(int i=1;i<=k;i++)
        {
            auto &[lx,ly,rx,ry]=a[i];
            lx=rk(lx),ly=rk(ly);
            rx=rk(rx),ry=rk(ry);
        }
        int l=ls.size();
        // for(auto x:ls) cout<<x<<" ";
        // cout<<endl;
        maxflow solve;
        int id=1+k+(l-1)*(l-1)+1;
        int s=1,t=id;
        solve.init(id,s,t);
        int cur=1;
        for(int x=1;x<l;x++)
            for(int y=1;y<l;y++,cur++)
            {
                // cout<<"pos: "<<x<<" "<<y<<endl;
                int area=(ls[x]-ls[x-1])*(ls[y]-ls[y-1]);
                bool flag=false;
                for(int i=1;i<=k;i++)
                {
                    if(ls[x-1]<pos[i].first&&pos[i].first<=ls[x])
                        if(ls[y-1]<pos[i].second&&pos[i].second<=ls[y])
                            area--;
                    auto [lx,ly,rx,ry]=a[i];
                    if(lx<x&&x<=rx&&ly<y&&y<=ry)
                        flag=true,solve.add(1+i,1+k+cur,inf);
                }
                // cout<<endl<<area<<endl;
                if(flag) solve.add(1+k+cur,t,area);
            }
        int lo=0,hi=(ls[l-1]-ls[0])*(ls[l-1]-ls[0])-k;
        int res;
        while(lo<=hi)
        {
            int mid=(lo+hi)>>1;
            solve.h=solve.g;
            for(int i=1;i<=k;i++)
                solve.h[s].push_back({i+1,mid,(int)solve.h[i+1].size()}),
                solve.h[i+1].push_back({s,0,(int)solve.h[s].size()-1});
            auto mf=solve.dinic();
            bool flag=true;
            for(auto [v,w,r]:solve.h[t])
                flag&=(get<1>(solve.h[v][r])==0);
            if(flag) res=mid,hi=mid-1;
            else lo=mid+1;
        }
        int R=res;
        lo=0,hi=(ls[l-1]-ls[0])*(ls[l-1]-ls[0]);
        res;
        while(lo<=hi)
        {
            int mid=(lo+hi)>>1;
            solve.h=solve.g;
            for(int i=1;i<=k;i++)
                solve.h[s].push_back({i+1,mid,(int)solve.h[i+1].size()}),
                solve.h[i+1].push_back({s,0,(int)solve.h[s].size()-1});
            auto mf=solve.dinic();
            bool flag=true;
            for(auto [v,w,r]:solve.h[s])
                flag&=(w==0);
            if(flag) res=mid,lo=mid+1;
            else hi=mid-1;
        }
        cout<<"Case #"<<tc<<": "<<R-res<<endl;
    }
}
```
:::
