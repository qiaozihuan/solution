## 题目分析

感觉不太好想，但是好像也是人类可以想到的。

考虑 $S_{x,i}$ 会被统计多少次，不难发现如果 $S_{y,m-i+1}>S_{x,i}$，那就会被统计一次；当然也有如果 $S_{y,m-i+1}<S_{x,i}$，那么 $S_{y,m-i+1}$ 会被统计一次。

假设已经知道当前的答案考虑怎么修改，这可以分两步进行：回滚之前这个集合此时的贡献、加入新集合的贡献。这两个是类似的，这里只考虑加入的贡献。考虑当前插入的集合是 $x$ 号，考虑 $y$ 集合与其组合起来的贡献：统计 $S_{y,m-i+1}$ 与 $S_{x,i}$ 的大小关系，决定第二段两种贡献的多少。为了快速完成这个过程，我们用两个权值 BIT 统计对于排名为 $m-i+1$ 的数中每种数有多少个、和是多少，区间查询即可（记得排除掉自己）。

考虑这个离散化之后空间也不太行，因为数一共有 $O((n+q)m)$ 个。但是你发现可以对每个排名分别离散化，这样每个排名对应的 BIT 只需要维护自己对应的 $O(n+q)$ 个值。

考虑怎么把一开始的贡献加进来：先把 BIT 初始化成一开始的情况，然后类似修改一样算贡献，只是不做回滚的那个过程。

注意一下极限数据可能会爆 `long long`，需要开 `__int128`，但是数据没卡。

时间复杂度 $O((n+q)m\log(n+q))$。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long
#define lowbit(x) ((x)&(-(x)))
using namespace std;
using __gnu_pbds::gp_hash_table;
constexpr int N=1e4+1,M=101;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
struct Hsh{
    size_t operator()(int a)const{
        static size_t s1=rng(),s2=rng(),s3=rng();
        size_t x=a+s1;
        x=(x^(x>>29))*s2,x=(x^(x<<33))*s3;
        return x;
    }
};
int n,m,q,a[N<<1][M],opt[N],vtot[M],bit1[M][N<<1],bit2[M][N<<1],tmp;
__int128 ans;
vector<int>vals[M];
gp_hash_table<int,int,Hsh>mp[M];
void add1(int ver,int x,int k){
    for(;x<=vtot[ver];x+=lowbit(x))
        bit1[ver][x]+=k;
    return;
}
int qry1(int ver,int x){
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=bit1[ver][x];
    return ret;
}
int qry1(int ver,int l,int r){
    return qry1(ver,r)-qry1(ver,l-1);
}
void add2(int ver,int x,int k){
    for(;x<=vtot[ver];x+=lowbit(x))
        bit2[ver][x]+=k;
    return;
}
int qry2(int ver,int x){
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=bit2[ver][x];
    return ret;
}
int qry2(int ver,int l,int r){
    return qry2(ver,r)-qry2(ver,l-1);
}
void insert(int id,int v){
    for(int i=1;i<=m;i++)
        add1(i,a[id][i],v),add2(i,a[id][i],v*vals[i][a[id][i]-1]);
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
            cin>>a[i][j];
    for(int i=1;i<=q;i++){
        cin>>opt[i];
        for(int j=1;j<=m;j++)
            cin>>a[n+i][j];
    }
    for(int i=1;i<=n+q;i++)
        sort(a[i]+1,a[i]+m+1);
    for(int i=1;i<=m;i++){
        for(int j=1;j<=n+q;j++)
            vals[i].push_back(a[j][i]);
        sort(vals[i].begin(),vals[i].end()),
        vals[i].erase(unique(vals[i].begin(),vals[i].end()),vals[i].end());
        for(auto v:vals[i])
            mp[i][v]=(++vtot[i]);
        for(int j=1;j<=n+q;j++)
            a[j][i]=mp[i][a[j][i]];
    }
    for(int i=1;i<=n;i++)
        insert(i,1);
    for(int i=1;i<=n;i++){
        tmp=0;
        insert(i,-1);
        for(int j=1;j<=m;j++){
            int oval=vals[j][a[i][j]-1],vid=upper_bound(vals[m-j+1].begin(),vals[m-j+1].end(),oval)-vals[m-j+1].begin();
            tmp+=(vid+1<=vtot[m-j+1]?qry1(m-j+1,vid+1,vtot[m-j+1]):0)*oval+(1<=vid?qry2(m-j+1,1,vid):0);
        }
        insert(i,1);
        ans+=tmp;
    }
    println("{}",ans/=2);
    for(int i=1;i<=q;i++){
        tmp=0;
        insert(opt[i],-1);
        for(int j=1;j<=m;j++){
            int oval=vals[j][a[opt[i]][j]-1],vid=upper_bound(vals[m-j+1].begin(),vals[m-j+1].end(),oval)-vals[m-j+1].begin();
            tmp-=(vid+1<=vtot[m-j+1]?qry1(m-j+1,vid+1,vtot[m-j+1]):0)*oval+(1<=vid?qry2(m-j+1,1,vid):0);
        }
        for(int j=1;j<=m;j++)
            swap(a[opt[i]][j],a[n+i][j]);
        for(int j=1;j<=m;j++){
            int oval=vals[j][a[opt[i]][j]-1],vid=upper_bound(vals[m-j+1].begin(),vals[m-j+1].end(),oval)-vals[m-j+1].begin();
            tmp+=(vid+1<=vtot[m-j+1]?qry1(m-j+1,vid+1,vtot[m-j+1]):0)*oval+(1<=vid?qry2(m-j+1,1,vid):0);
        }
        insert(opt[i],1);
        println("{}",ans+=tmp);
    }
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
