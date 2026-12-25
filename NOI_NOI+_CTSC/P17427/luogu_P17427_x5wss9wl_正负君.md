拓扑序 DP、线段树。

## 题意

给定一个 DAG，$w_i$ 与 $v_i$ 表示点 $i$ 的重量和价值，可以走一条 $1$ 到 $n$ 的路径，使得 $\sum w_i\bmod k=t$，称其为合法的。请你求出对于每个点 $i\in[1,n]$ 被删除后，得到的合法 $\sum v_i$ 最大值。

## 思路

### $O(n(n+m)k)$

每次显式删除点 $i$，然后求出拓扑序，在上面做 DP。

### $O((n+m)k + m\log n)$

考虑求出前缀答案 $pre_i$ 和后缀答案 $suf_i$，然后枚举边 $u\to v$，将两边拼起来，然后贡献到区间 $[topo_u+1,topo_v-1]$，这里用线段树维护区间赋 $\max$，因为经过 $u\to v$ 必然跳过了区间中的点。但是拓扑序不是唯一的，这条边贡献的区间是比应该贡献的区间要小的，但是枚举所有边之后，最优答案一定会被贡献，所以这样做是对的。

需要注意边界情况：若某个点在拓扑序中位于起点 $1$ 之前（即 $topo_i<topo_1$），或者位于终点 $n$ 之后（即 $topo_i>topo_n$），则删除它不会影响从 $1$ 到 $n$ 的完整路径，此时应直接用完整路径的最优值更新对应区间。

::::success[代码]

```cpp line-numbers
#include<iostream>
#include<vector>
#include<queue>
using namespace std;
const int mod=1e9+7;
struct segtree
{
  int n;
  vector<long long>lazyval;
  vector<int>lazycnt;
  segtree(int n):n(n)
  {
    lazyval.assign(4*n,-1);
    lazycnt.assign(4*n,0);
  }
  void update(int node,int l,int r,int ql,int qr,long long val,int cnt)
  {
    if(ql<=l&&r<=qr)
    {
      if(val>lazyval[node])
      {
        lazyval[node]=val;
        lazycnt[node]=cnt;
      }
      else if(val==lazyval[node])
      {
        lazycnt[node]+=cnt;
        if(lazycnt[node]>=mod)lazycnt[node]-=mod;
      }
      return;
    }
    int mid=(l+r)/2;
    if(ql<=mid)update(node*2,l,mid,ql,qr,val,cnt);
    if(qr>mid)update(node*2+1,mid+1,r,ql,qr,val,cnt);
    return;
  }
  void query(int node,int l,int r,long long curval,int curcnt,vector<long long>&ansval,vector<int>&anscnt)
  {
    if(lazyval[node]!=-1)
    {
      if(lazyval[node]>curval)
      {
        curval=lazyval[node];
        curcnt=lazycnt[node];
      }
      else if(lazyval[node]==curval)
      {
        curcnt+=lazycnt[node];
        if(curcnt>=mod)curcnt-=mod;
      }
    }
    if(l==r)
    {
      ansval[l]=curval;
      anscnt[l]=curcnt;
      return;
    }
    int mid=(l+r)/2;
    query(node*2,l,mid,curval,curcnt,ansval,anscnt);
    query(node*2+1,mid+1,r,curval,curcnt,ansval,anscnt);
    return;
  }
};
void solve()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  int T;
  cin>>T;
  while(T--)
  {
    int n,m;
    cin>>n>>m;
    vector<int>w(n),c(n);
    for(int i=0; i<n; ++i)cin>>w[i]>>c[i];
    vector<vector<int>>graph(n);
    vector<pair<int,int>>edges;
    edges.reserve(m);
    vector<int>indeg(n,0);
    for(int i=0; i<m; ++i)
    {
      int u,v;
      cin>>u>>v;
      --u;
      --v;
      graph[u].push_back(v);
      edges.emplace_back(u,v);
      indeg[v]++;
    }
    int k,t;
    cin>>k>>t;
    int kk=k;
    queue<int>q;
    for(int i=0; i<n; ++i)if(indeg[i]==0)q.push(i);
    vector<int>topo;
    topo.reserve(n);
    while(!q.empty())
    {
      int u=q.front();
      q.pop();
      topo.push_back(u);
      for(int v:graph[u])if(--indeg[v]==0)q.push(v);
    }
    vector<int>topopos(n);
    for(int i=0; i<n; ++i)topopos[topo[i]]=i;
    vector<long long>preval(1LL*n*kk,-1);
    vector<int>precnt(1LL*n*kk,0);
    int start=0;
    int r0=w[start]%kk;
    preval[start*kk+r0]=c[start];
    precnt[start*kk+r0]=1;
    for(int idx=0; idx<n; ++idx)
    {
      int u=topo[idx];
      long long*preu=&preval[u*kk];
      int*cntu=&precnt[u*kk];
      for(int v:graph[u])
      {
        long long*prev=&preval[v*kk];
        int*cntv=&precnt[v*kk];
        int wv=w[v]%kk;
        int cv=c[v];
        for(int r=0; r<kk; ++r)
        {
          long long val=preu[r];
          if(val==-1)continue;
          int nr=r+wv;
          if(nr>=kk)nr-=kk;
          long long nv=val+cv;
          int cnt=cntu[r];
          if(nv>prev[nr])
          {
            prev[nr]=nv;
            cntv[nr]=cnt;
          }
          else if(nv==prev[nr])
          {
            cntv[nr]+=cnt;
            if(cntv[nr]>=mod)cntv[nr]-=mod;
          }
        }
      }
    }
    vector<long long>sufval(1LL*n*kk,-1);
    vector<int>sufcnt(1LL*n*kk,0);
    int end=n-1;
    int rn=w[end]%kk;
    sufval[end*kk+rn]=c[end];
    sufcnt[end*kk+rn]=1;
    for(int idx=n-1; idx>=0; --idx)
    {
      int u=topo[idx];
      if(u==end)continue;
      long long*sufu=&sufval[u*kk];
      int*cntu=&sufcnt[u*kk];
      int wu=w[u]%kk;
      int cu=c[u];
      for(int v:graph[u])
      {
        long long*sufv=&sufval[v*kk];
        int*cntv=&sufcnt[v*kk];
        for(int r=0; r<kk; ++r)
        {
          long long val=sufv[r];
          if(val==-1)continue;
          int nr=r+wu;
          if(nr>=kk)nr-=kk;
          long long nv=val+cu;
          int cnt=cntv[r];
          if(nv>sufu[nr])
          {
            sufu[nr]=nv;
            cntu[nr]=cnt;
          }
          else if(nv==sufu[nr])
          {
            cntu[nr]+=cnt;
            if(cntu[nr]>=mod)cntu[nr]-=mod;
          }
        }
      }
    }
    segtree seg(n);
    for(auto&e:edges)
    {
      int u=e.first,v=e.second;
      long long*preu=&preval[u*kk];
      int*cntu=&precnt[u*kk];
      long long*sufv=&sufval[v*kk];
      int*cntv=&sufcnt[v*kk];
      long long bestval=-1;
      int bestcnt=0;
      for(int r1=0; r1<kk; ++r1)
      {
        long long val1=preu[r1];
        if(val1==-1)continue;
        int r2=t-r1;
        if(r2<0)r2+=kk;
        long long val2=sufv[r2];
        if(val2==-1)continue;
        long long totalval=val1+val2;
        int totalcnt=1LL*cntu[r1]*cntv[r2]%mod;
        if(totalval>bestval)
        {
          bestval=totalval;
          bestcnt=totalcnt;
        }
        else if(totalval==bestval)
        {
          bestcnt+=totalcnt;
          if(bestcnt>=mod)bestcnt-=mod;
        }
      }
      if(bestval!=-1)
      {
        int l=topopos[u]+1;
        int r=topopos[v]-1;
        if(l<=r)seg.update(1,0,n-1,l,r,bestval,bestcnt);
      }
    }
    long long fullval=preval[(n-1)*kk+t];
    int fullcnt=precnt[(n-1)*kk+t];
    if(fullval!=-1)
    {
      if(topopos[0]>0)seg.update(1,0,n-1,0,topopos[0]-1,fullval,fullcnt);
      if(topopos[n-1]<n-1)seg.update(1,0,n-1,topopos[n-1]+1,n-1,fullval,fullcnt);
    }
    vector<long long>ansval(n,-1);
    vector<int>anscnt(n,0);
    seg.query(1,0,n-1,-1,0,ansval,anscnt);
    for(int i=0; i<n; ++i)
    {
      int pos=topopos[i];
      if(ansval[pos]==-1)cout<<-1<<'\n';
      else cout<<ansval[pos]<<' '<<anscnt[pos]<<'\n';
    }
  }
  return;
}
signed main()
{
  solve();
  return 0;
}
```

::::
