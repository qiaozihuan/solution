我们考虑分治解决问题。

找到任意一条对角线 $(u,v)$，则对于跨过对角线的两个点，它们的最短路至少经过 $(u,v)$ 中的一个点，所以我们以 $u,v$ 为起点 bfs 后求出答案即可。

如果两个点在对角线的同一侧，则它们既可以经过 $u$ 或 $v$ 也可以不经过，我们分治下去解决问题。

为了保证复杂度，我们需要找尽量把多边形平分的对角线。一些题解说可以建出三叉树后点分治，不过简单起见，这里选择枚举边后直接判断，复杂度为 $O((n+q)\log n)$。

代码：
```cpp
void solve()
{
    int n,m;
    cin>>n;
    typedef pair<int,int> P;
    vector<P>E(n-3);
    for(auto&[u,v]:E)
    {
        cin>>u>>v;
        if(--u>--v)
            swap(u,v);
    }
    typedef array<int,3> A;
    cin>>m;
    vector<A>qs;
    vector<int>ans(m,infi);
    for(int i=0;i<m;++i)
    {
        int u,v;
        cin>>u>>v;
        if(u==v)
            ans[i]=0;
        else
        {
            if(--u>--v)
                swap(u,v);
            qs.push_back({i,u,v});
        }
    }
    auto dac=[&](auto&&self,int n,vector<P>E,vector<A>qs)->void
    {
        for(auto&[u,v]:E)
            if(u>v)
                swap(u,v);
        for(auto&[i,u,v]:qs)
            if(u>v)
                swap(u,v);
        if(n<=3)
            for(auto[i,u,v]:qs)
                ans[i]=u!=v;
        else
        {
            assert(!E.empty());
            int p=0,q=n-1;
            auto len=[&](int u,int v)
            {
                assert(u<=v);
                return max(v-u,n+u-v);
            };
            vector<vector<int> >G(n);
            for(auto[u,v]:E)
            {
                if(len(u,v)<len(p,q))
                    p=u,q=v;
                G[u].push_back(v);
                G[v].push_back(u);
            }
            for(int i=0;i<n;++i)
                G[i].push_back((i+1)%n),G[(i+1)%n].push_back(i);
            auto bfs=[&](int st)
            {
                vector<int>dis(n,-1);
                dis[st]=0;
                queue<int>que;
                que.push(st);
                while(!que.empty())
                {
                    int u=que.front();
                    que.pop();
                    for(int v:G[u])
                        if(dis[v]<0)
                            dis[v]=dis[u]+1,que.push(v);
                }
                return dis;
            };
            auto mapp=[&](int u)
            {
                assert(u!=p&&u!=q);
                if(u<p)
                    return u;
                if(u<q)
                    return u-p;
                return p+u-q+1;
            };
            assert(p!=q);
            auto disp=bfs(p),disq=bfs(q);
            vector<P>EL,ER;
            vector<A>QL,QR;
            for(auto[i,u,v]:qs)
            {
                dmin(ans[i],min(disq[u]+disq[v],disp[u]+disp[v]));
                if(u!=p&&u!=q&&v!=p&&v!=q&&include(p,u,q)==include(p,v,q))
                    (include(p,u,q)?QL:QR).push_back({i,mapp(u),mapp(v)});
            }
            for(auto[u,v]:E)
                if(!(u==p&&v==q||p<u&&u<q&&(v<p||v>q)||p<v&&v<q&&(u<p||u>q)))
                    if(p<u&&u<q||p<v&&v<q)
                        EL.emplace_back(u-p,v-p);
                    else
                        ER.emplace_back(u<=p?u:u-q+p+1,v<=p?v:v-q+p+1);
            vector<vector<int> >().swap(G);
            vector<P>().swap(E);
            vector<A>().swap(qs);
            self(self,q-p+1,EL,QL);
            self(self,n-(q-p+1)+2,ER,QR);
        }
    };
    dac(dac,n,E,qs);
    for(auto x:ans)
        cout<<x<<endl;
}
```
