# Solution

唐唐题目。

首先观察题面后想到第一个结论：答案不就是 $2n-l-1$，其中 $l$ 是树上两条不相交路径的最大长度总和吗？

所以你需要求出树上两条不相交路径的最大长度总和。

所以你开始编写了一坨 shi 山，并通过树形 dp 拿下了高达滚木分的好成绩。

为什么呢？

```
1
16
1 2
2 4
4 5
5 6
2 7
7 8
8 9
1 3
3 10
10 11
11 12
1 13
1 14
1 15
1 16
```

来看这组样例，答案是 $18$，你输出了 $17$，没救了！

以我的代码：

::::info[Code]

```cpp
#define cin FastIO::cin
#define cout FastIO::cout
#define endl '\n'
#define int long long
using namespace std;
int n;
vector<int> g[500005];
int f1[500005];
int f2[500005];
int maxp[500005];
int best2[500005];
int ans=0;
void dfs(int u,int fa){
    f1[u]=0;
    f2[u]=0;
    maxp[u]=0;
    best2[u]=0;
    vector<int> subp;
    for(auto v : g[u]){
        if(v==fa){
            continue;
        }
        dfs(v,u);
        subp.push_back(maxp[v]);
        if(f1[v]+1>f1[u]){
            f2[u]=f1[u];
            f1[u]=f1[v]+1;
        }else if(f1[v]+1>f2[u]){
            f2[u]=f1[v]+1;
        }
    }
    maxp[u]=f1[u]+f2[u];
    for(auto v : g[u]){
        if(v==fa){
            continue;
        }
        maxp[u]=max(maxp[u],maxp[v]);
    }
    sort(subp.begin(),subp.end(),greater<int>());
    if(subp.size()>=2){
        best2[u]=subp[0]+subp[1];
    }
    for(auto v : g[u]){
        if(v==fa){
            continue;
        }
        best2[u]=max(best2[u],best2[v]);
    }
    ans=max(ans,best2[u]);
}
void dfs2(int u,int fa,int top){
    ans=max(ans,maxp[u]+top);
    int m1=-1,m2=-1;
    for(auto v : g[u]){
        if(v==fa){
            continue;
        }
        if(maxp[v]>m1){
            m2=m1;
            m1=maxp[v];
        }else if(maxp[v]>m2){
            m2=maxp[v];
        }
    }
    for(auto v : g[u]){
        if(v==fa){
            continue;
        }
        int res=top;
        if(maxp[u]==m1){
            if(m2!=-1){
                res=max(res,m2);
            }
        }else{
            if(m1!=-1){
                res=max(res,m1);
            }
        }
        dfs2(v,u,res);
    }
}
signed main(){
    int t;
    cin>>t;
    while(t--){
        cin>>n;
        for(int i=1;i<=n;i++){
            g[i].clear();
        }
        for(int i=1;i<n;i++){
            int u,v;
            cin>>u>>v;
            g[u].push_back(v);
            g[v].push_back(u);
        }
        dfs(1,0);
        dfs2(1,0,0);
        cout<<max(n-1,2*n-2-ans-1)<<endl;
        ans=0;
    }
    return 0;
}
```

::::

发现在 dfs2 中节点 $2$ 自身的子树直径被重复计算了两次，使得代码误以为原树中存在两条长度各为 $6$ 且互不相交的路径！

然后就死了。重构吧孩子。

第一次深搜求出每个节点子树内的最大深度 $f1[u]$、次大深度 $f2[u]$ 以及子树直径 $d[u]$。

换根 dp 进行转移，维护子树外的最长向上链 $uph[u]$ 和子树外直径 $dout[u]$。

利用前后缀求出排除某个子节点 $v$ 后剩余兄弟的直径最大值与链长前两大值，算出 $dout[v]$，利用 $d[v]+dout[v]$ 更新答案。

做完了，hack 过了，然后就过了！

::::info[Code]

```cpp
#define cin FastIO::cin
#define cout FastIO::cout
#define endl '\n'
#define int long long
using namespace std;
int n;
vector<int> g[500005];
struct node{
    int m1,m2;
};
node cb(node a,int x){
    if(x>a.m1){
        return {x,a.m1};
    }else if(x>a.m2){
        return {a.m1,x};
    }
    return a;
}
node merge(node a,node b){
    node res=cb(a,b.m1);
    res=cb(res,b.m2);
    return res;
}
int f1[500005];
int f2[500005];
int d[500005];
int uph[500005];
int dout[500005];
int ans;
void dfs(int u,int fa){
    f1[u]=0;
    f2[u]=0;
    d[u]=0;
    for(auto v : g[u]){
        if(v==fa){
            continue;
        }
        dfs(v,u);
        if(f1[v]+1>f1[u]){
            f2[u]=f1[u];
            f1[u]=f1[v]+1;
        }else if(f1[v]+1>f2[u]){
            f2[u]=f1[v]+1;
        }
        d[u]=max(d[u],d[v]);
    }
    d[u]=max(d[u],f1[u]+f2[u]);
}
void dfs2(int u,int fa){
    vector<int> cl;
    cl.push_back(uph[u]);
    vector<int> cs;
    for(auto v : g[u]){
        if(v!=fa){
            cs.push_back(v);
            cl.push_back(f1[v]+1);
        }
    }
    sort(cl.begin(),cl.end(),greater<int>());
    int tmp=0;
    for(int i=0;i<min((int)cl.size(),4ll);i++){
        tmp+=cl[i];
    }
    ans=min(ans,2*n-1-tmp);
    int k=cs.size();
    if(!k){
        return;
    }
    vector<int> pd(k),sd(k);
    vector<node> pf(k),sf(k);
    for(int i=0;i<k;i++){
        pd[i]=d[cs[i]];
        if(i>0){
            pd[i]=max(pd[i],pd[i-1]);
        }
        pf[i]={f1[cs[i]]+1,0};
        if(i>0){
            pf[i]=cb(pf[i-1],f1[cs[i]]+1);
        }
    }
    for(int i=k-1;i>=0;i--){
        sd[i]=d[cs[i]];
        if(i<k-1){
            sd[i]=max(sd[i],sd[i+1]);
        }
        sf[i]={f1[cs[i]]+1,0};
        if(i<k-1){
            sf[i]=cb(sf[i+1],f1[cs[i]]+1);
        }
    }
    for(int i=0;i<k;i++){
        int maxd=0;
        node cur={0,0};
        if(i>0){
            maxd=max(maxd,pd[i-1]);
            cur=merge(cur,pf[i-1]);
        }
        if(i<k-1){
            maxd=max(maxd,sd[i+1]);
            cur=merge(cur,sf[i+1]);
        }
        cur=cb(cur,uph[u]);
        uph[cs[i]]=1+cur.m1;
        dout[cs[i]]=max({dout[u],maxd,cur.m1+cur.m2});
        ans=min(ans,2*n-3-(d[cs[i]]+dout[cs[i]]));
        dfs2(cs[i],u);
    }
}
signed main(){
    int t;
    cin>>t;
    while(t--){
        cin>>n;
        for(int i=1;i<=n;i++){
            g[i].clear();
        }
        for(int i=1;i<n;i++){
            int u,v;
            cin>>u>>v;
            g[u].push_back(v);
            g[v].push_back(u);
        }
        if(n<=2){
            cout<<n-1<<endl;
            continue;
        }
        dfs(1,0);
        ans=2*n;
        uph[1]=0;
        dout[1]=0;
        dfs2(1,0);
        cout<<max(n-1,ans)<<endl;
    }
    return 0;
}
```

::::
