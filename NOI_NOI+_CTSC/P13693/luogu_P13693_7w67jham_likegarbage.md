### 题目大意

给定一个长度为 $n$ 的正整数序列 $a$，定义为序列 $b$ 的 mex 为这个序列中最小不存在的**正整数**，记为 $\operatorname{mex}(b)$。有 $q$ 组询问，每组询问包括 $l,r$，问 $[l,r]$ 这个区间分成 mex 相同的最多段数。

### 思路总结

#### 结论：极小 mex 区间的数量级为 $O(n)$。

极小 mex 区间定义为：对于一个极小 mex 区间 $[l,r]$，不存在 $l\le l'\lt r'\le r,l\neq l'$ 或 $r\neq r'$ 使得 $\operatorname{mex}([l',r'])=\operatorname{mex}([l,r])$。

证明：对于一个序列 $a$ 的极小 mex 区间 $[l,r]$，若 $a_l>a_r$，易得 $\operatorname{mex}([l,r])\gt a_l$，若 $\operatorname{mex}([l,r])\lt a_l$，那么 $[l,r]$ 一定不是极小 $\operatorname{mex}$ 区间；又可以得出不存在一个 $r'$ 满足 $a_l>a_{r'}$ 且 $[l,r']$ 是一个极小 mex 区间。$a_r>a_l$ 同理，若非 $l=r$，$[l,r]$ 一定不是极小 mex 区间。因此证得极小 mex 区间数量级为 $O(n)$。

#### 静态序列在线求区间 mex

先考虑离线怎么做，对于一个长度为 $n$ 的序列，一种做法就是将所有右端点为 $n$ 的所有区间的 mex 求出来，并求出每个位置 $x$ 前面第一个数值相同的位置 $pos_x$，右端点 $r$ 从右往左扫，将左端点在 $pos_r$ 之后的区间的 mex 与 $a_r$ 取 min，线段树维护区间修改，单点查询即可。考虑在线，为方便实现可以转化为可持久化线段树维护单点修改，区间查询即可。

#### $O(n\log n)$ 求出所有极小 mex 区间

以 mex 定义为最小没有出现的**非负整数**为例，先可以简单地求出 mex 分别等于 $0$ 或 $1$ 的极小 mex 区间，mex 为其它数值的极小 mex 区间显然可以从 mex 更小的极小 mex 区间转移过来，考虑 mex 等于 $x$ 的极小 mex 区间，可以枚举序列 $a$ 中所有 $a_i=x$ 的 $i$，然后对于这个 $i$ 分别向前和向后不经过任何一个 $a_j=x$ 的 $j$，找到第一个 mex 为 $i$ 的极小 mex 区间（可能找不到），然后将这至多 $2$ 个区间拓展成最小包含 $i$ 的区间，并求出这些区间的 mex 并存起来即可。

总的来说就是从小到大枚举 mex ，用目前的极小 mex 区间转移到 mex 更大的极小 mex 区间。由于极小 mex 区间的数量级为 $O(n)$ 的，时间复杂度为 $O(n\log n)$，瓶颈在实现中的排序。

#### 结论：将一个序列分成若干段使 mex 相同，这个 mex 与原序列 mex 相同

证明：设分段后各段相同的 mex 为 $x$，由于 mex 的单调性，可以得出 $x$ 不可能大于原序列的 mex，小于的情况采用反证法，由于原序列一定存在 $[0,\operatorname{mex}-1]$，一定存在一个子段的 mex 不为 $x$ —— 因为存在 $x$ 这个数了呀！

#### 终于可以做这道题了！

结合前面所讲，首先 $O(n\log n)$ 求出所有极小 mex 区间，对于每次询问 $[l,r]$，先求出 $[l,r]$ 这段区间的 mex ，记为 $x$，然后先二分找到一个左端点 $\ge l$，右端点最靠前的 mex 等于 $x$ 的极小 mex 区间，然后保证极小 mex 区间的右端点 $\le r$ 倍增往后跳，跳一步指的是找到一个右端点最靠前并且与当前区间不重合的 mex 为 $x$ 的极小 mex 区间，用类似于 ST 表的东西维护倍增即可。

### C++ code

```c++
#include<bits/stdc++.h>
using namespace std;
constexpr int N=1e6+7,logN=21,V=4e5+7;
int smex[N],root[N],id[N],lg2[N];
int tmin[N*logN],son[N*logN][2],tot;
vector<int> pos[V];
vector<pair<int,int> > mex[V];
vector<vector<int> > jump[V];
bool vis[V];
#define ls(x) son[x][0]
#define rs(x) son[x][1]
void pushup(int x){tmin[x]=min(tmin[ls(x)],tmin[rs(x)]);}
void change(int l,int r,int m,int val,int u,int &v){
    if(!v) v=++tot;
    if(l==r){
        tmin[v]=min(tmin[u],val);
        return ;
    }
    int mid=(l+r)>>1;
    (m<=mid)?(rs(v)=rs(u),change(l,mid,m,val,ls(u),ls(v))):(ls(v)=ls(u),change(mid+1,r,m,val,rs(u),rs(v)));
    pushup(v);
}
int query(int l,int r,int L,int R,int x){
    if(!x) return tmin[0];
    if(L<=l&&r<=R)
        return tmin[x];
    int mid=(l+r)>>1,pmin=1e9;
    if(L<=mid)
        pmin=query(l,mid,L,R,ls(x));
    if(mid<R)
        pmin=min(pmin,query(mid+1,r,L,R,rs(x)));
    return pmin;
}
#undef ls
#undef rs
vector<int> solve(int n,vector<int> &v,int Q,vector<pair<int,int> > &queries){
    lg2[0]=lg2[1]=0;
    for(int i=2;i<=n+1;++i)
        lg2[i]=lg2[i>>1]+1;
    v.insert(v.begin(),0);
    for(int i=1;i<V;++i){
        pos[i].clear();
        pos[i].emplace_back(0);
    }
    for(int i=1;i<=n;++i){
        pos[v[i]].emplace_back(i);
        id[i]=pos[v[i]].size()-1;
    }
    tmin[0]=1e9,tot=0;
    for(int l=n,pmex=1;l>0;--l){
        vis[v[l]]=true;
        for(;vis[pmex];++pmex);
        smex[l]=pmex;
    }
    for(int r=n;r>1;--r)
        change(1,n,pos[v[r]][id[r]-1]+1,v[r],root[r],root[r-1]);
    auto getmex=[&n](int l,int r){
        return min(smex[l],query(1,n,1,l,root[r]));
    };
    for(int i=1;i<=n;++i)
        (v[i]==1)?mex[2].emplace_back(i,i):mex[1].emplace_back(i,i);
    for(int i=1;i<V;++i){
        if(mex[i].empty())
            continue;
        int len=mex[i].size();
        sort(mex[i].begin(),mex[i].end(),[](pair<int,int> a,pair<int,int> b){
            return a.second<b.second;
        });
        vector<pair<int,int> > temp=mex[i];
        if(i>1){
            int p1=0;
            for(size_t j=1;j<pos[i].size();++j){
                pair<int,int> ls={-1,-1};
                while(p1<len&&mex[i][p1].second<pos[i][j])
                    ls=mex[i][p1++];
                if(ls.first!=-1)
                    mex[getmex(ls.first,pos[i][j])].emplace_back(ls.first,pos[i][j]);
            }
        }
        sort(mex[i].begin(),mex[i].end());
        if(i>1){
            int p2=len-1;
            for(int j=pos[i].size()-1;j>0;--j){
                pair<int,int> nx={-1,-1};
                while(p2>=0&&mex[i][p2].first>pos[i][j])
                    nx=mex[i][p2--];
                if(nx.second!=-1)
                    mex[getmex(pos[i][j],nx.second)].emplace_back(pos[i][j],nx.second);
            }
        }
        unordered_map<int,int> mpos;
        mex[i].emplace_back(n+1,n+1),++len;
        for(int j=0;j<len;++j)
            mpos[mex[i][j].first]=j;
        jump[i].assign(len,vector<int>(lg2[len]+1,0)),jump[i][len-1][0]=len-1;
        int pnx=len-1;
        for(int j=temp.size()-1;j>=0;--j){
            while(pnx>0&&mex[i][pnx-1].first>temp[j].second)
                --pnx;
            jump[i][mpos[temp[j].first]][0]=pnx;
        }
        for(int j=len-1;j>=0;--j)for(int k=1;k<=lg2[len];++k)
            jump[i][j][k]=jump[i][jump[i][j][k-1]][k-1];
    }
    vector<int> res;
    for(auto [l,r]:queries){
        int pmex=getmex(l,r);
        int u=lower_bound(mex[pmex].begin(),mex[pmex].end(),make_pair(l,-1))-mex[pmex].begin();
        if(mex[pmex][u].second>r){
            res.emplace_back(0);
            continue;
        }
        int ans=1;
        for(int i=lg2[mex[pmex].size()];i>=0;--i)
            if(mex[pmex][jump[pmex][u][i]].second<=r){
                ans+=(1<<i);
                u=jump[pmex][u][i];
            }
        res.emplace_back(ans);
    }
    return res;
}
int main(){
    ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
    int n,Q;
    vector<int> v;
    vector<pair<int,int> > queries;
    cin>>n>>Q;
    for(int i=1,x;i<=n;++i){
        cin>>x;
        v.emplace_back(x);
    }
    for(int i=1,l,r;i<=Q;++i){
        cin>>l>>r;
        queries.emplace_back(l,r);
    }
    vector<int> ans=solve(n,v,Q,queries);
    for(auto v:ans)
        cout<<v<<endl;
    return 0;
}
```

注：由于 mex 数值相同的极小 mex 区间没有包含关系，所以以上代码跳的过程是找到左端点最前并不重叠的一个 mex 相等的极小 mex 区间。实际不用写 main 函数。
