## 题目分析

提供一个与目前题解区做法都不同的题解。

既然不能全选，那就禁掉一个颜色。对于一个该颜色的点 $(x,y)$，横向跨过 $x$ 的纵坐标需要比 $y$ 小，横向的话左右最多扩展到下一次出现**更低**的该颜色的点。

因此对每个颜色建一个笛卡尔树（小根）。对于一个没有该颜色点的横坐标 $x$ 默认其在 $(x,+\inf)$ 有一个点；对于一个横坐标 $x$ 有多个 $y$ 显然取最小的。然后离散化之后就还是 $O(cnt_i)$ 段（$i$ 是颜色），也就是这个过程整体是 $O(n+k)$。当然如果包含建树前的排序是 $O(n\log n+k)$。

然后你遍历树的时候统计出一些三元组 $(l,r,h)$ 表示高度是 $h$，横向跨 $[l,r]$ 的矩形可以贡献给答案。由于我们取极大的矩形，那么对于树上每个节点矩形只会有 $1$ 个，所以一共有 $O(n)$ 个矩形。

接下来就是不需要考虑任何东西的离线二维数点了，差分、排序、扫描线即可。这部分用树状数组也是 $O(n\log n)$。

最终时间复杂度是 $O(T(n\log n+k))$。

## 代码实现

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using __gnu_pbds::gp_hash_table;
constexpr int N=2e5+3,V=1e9;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
struct Hsh{
    size_t operator()(int a)const{
        static size_t s1=rng(),s2=rng(),s3=rng();
        size_t x=a;
        x+=s1,
        x=(x^(x>>33))*s2,
        x=(x^(x>>30))*s3;
        return x;
    }
};
int T,n,k,rt,bit[N],ans[N*3];
array<int,3>a[N];
vector<int>valx,valy;
vector<array<int,2> >stones[N];
gp_hash_table<int,int,Hsh>mp,mpx,mpy;
vector<array<int,3> >queries;
vector<array<int,4> >query;
struct CartesianTreeNode{
    int l,r,val,ls,rs;
    CartesianTreeNode(){}
    CartesianTreeNode(int l,int r,int v):l(l),r(r),val(v),ls(-1),rs(-1){}
}tr[N];
void clear(){
    memset(bit,0,sizeof(bit)),
    memset(ans,0,sizeof(ans));
    for(int i=1;i<=n;i++)
        stones[i].clear();
    valx.clear(),valy.clear(),mpx.clear(),mpy.clear(),queries.clear(),query.clear();
    return;
}
void add(int x){
    #define lowbit(x) ((x)&(-(x)))
    for(;x<N;x+=lowbit(x))
        bit[x]++;
    return;
    #undef lowbit
}
int qry(int x){
    #define lowbit(x) ((x)&(-(x)))
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=bit[x];
    return ret;
    #undef lowbit
}
void build(int siz){
    stack<int>st;
    for(int i=0;i<siz;i++){
        while(!st.empty()&&tr[st.top()].val>=tr[i].val)
            tr[i].ls=st.top(),st.pop();
        if(st.empty())
            rt=i;
        else
            tr[st.top()].rs=i;
        st.push(i);
    }
    return;
}
void dfs(int u){
    if(tr[u].ls!=-1){
        dfs(tr[u].ls);
        tr[u].l=min(tr[u].l,tr[tr[u].ls].l);
    }
    if(tr[u].rs!=-1){
        dfs(tr[u].rs);
        tr[u].r=max(tr[u].r,tr[tr[u].rs].r);
    }
    queries.push_back({tr[u].l,tr[u].r,tr[u].val});
    return;
}
void task(){
    clear();
    cin>>n>>k;
    for(int i=1,x,y,c;i<=n;i++){
        cin>>x>>y>>c;
        a[i]={x,y,c};
        stones[c].push_back({x,y});
        valx.push_back(x),valy.push_back(y);
        if(x>1)
            valx.push_back(x-1);
        if(x<V)
            valx.push_back(x+1);
    }
    valx.push_back(1),valx.push_back(V),valy.push_back(V+1);
    sort(valx.begin(),valx.end()),sort(valy.begin(),valy.end());
    for(int vtot=0;auto v:valx)
        mpx[v]=(++vtot);
    for(int vtot=0;auto v:valy)
        mpy[v]=(++vtot);
    for(int i=1;i<=k;i++){
        mp.clear();
        for(auto[x,y]:stones[i])
            if(!mp[x])
                mp[x]=y;
            else
                mp[x]=min(mp[x],y);
        stones[i].clear();
        for(auto[x,y]:mp)
            stones[i].push_back({x,y});
        sort(stones[i].begin(),stones[i].end(),[](array<int,2>a,array<int,2>b)->bool{
            return a[0]<b[0];
        });
        int trid=0;
        for(int j=0;j<stones[i].size();j++){
            auto[x,y]=stones[i][j];
            if((j==0?0:stones[i][j-1][0])+1<x)
                tr[trid++]=CartesianTreeNode((j==0?0:stones[i][j-1][0])+1,x-1,V+1);
            tr[trid++]=CartesianTreeNode(x,x,y);
        }
        if(stones[i].back()[0]+1<=V)
            tr[trid++]=CartesianTreeNode(stones[i].back()[0]+1,V,V+1);
        build(trid),dfs(rt);
    }
    for(int i=1;i<=n;i++)
        a[i][0]=mpx[a[i][0]],a[i][1]=mpy[a[i][1]];
    for(int id=0;auto&[l,r,x]:queries){
        l=mpx[l],r=mpx[r],x=mpy[x]-1;
        query.push_back({id,r,x,1}),query.push_back({id,l-1,x,-1});
        id++;
    }
    sort(a+1,a+n+1,[](array<int,3>x,array<int,3>y)->bool{
        return x[0]<y[0];
    }),sort(query.begin(),query.end(),[](array<int,4>x,array<int,4>y)->bool{
        return x[1]<y[1];
    });
    for(int nxtp=1;auto[id,x,y,fl]:query){
        while(nxtp<=n&&a[nxtp][0]<=x)
            add(a[nxtp++][1]);
        ans[id]+=fl*qry(y);
    }
    return println("{}",*max_element(ans,ans+queries.size()));
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
