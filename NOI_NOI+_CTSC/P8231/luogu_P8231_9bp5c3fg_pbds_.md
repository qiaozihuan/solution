整体二分板子题。

首先显然一个子矩形的小麦数量是随着时间单调不增的，因此答案有可二分性，但是显然不能对着每个询问各跑一遍二分，那样时间复杂度就爆炸了。但是我们发现本题可以离线，于是我们想到，可不可以把所有询问放在一起同时二分呢？答案是肯定的，可以用一个叫**整体二分**的算法。

整体二分的思想就是，把所有询问离线下来同时进行二分，对于某个二分节点处理的询问，通过数据结构维护每个询问的答案，并把询问分成向左递归和向右递归两组，到了叶子节点（$l=r$）就更新询问的答案。

对于这一题，我们可以对着所有询问同时二分第一个使得子矩形小麦数量低于 $b$ 的时间，用一个支持单点加矩形查询的数据结构（显然可以用二维树状数组）维护每组询问的子矩形小麦数量，二分出来后把答案减 $1$（因为二分的是第一个使得子矩形小麦数量低于 $b$ 的时间，而要求的是子矩形小麦数量不低于 $b$ 的天数），就做完了。因为每个询问只会被处理 $O(\log T)$ 次，所以时间复杂度是 $O((Q+\sum p) \log T \log n \log m)$ 的。

代码非常好写。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=512;
struct bit{
    ll b[515][515];
    void add(int x,int y,ll v){
        for(int i=x;i<=N;i+=i&-i)for(int j=y;j<=N;j+=j&-j)b[i][j]+=v;
    }
    ll queryp(int x,int y){
        ll ans=0;
        for(int i=x;i;i-=i&-i)for(int j=y;j;j-=j&-j)ans+=b[i][j];
        return ans;
    }
    ll query(int x1,int y1,int x2,int y2){
        return queryp(x2,y2)-queryp(x1-1,y2)-queryp(x2,y1-1)+queryp(x1-1,y1-1);
    }
}b;
struct modify{
    int x,y;
    ll v;
};
struct query{
    int x1,y1,x2,y2,id;
    ll v;
};
vector<modify>md[100005];
query qry[100005],tmp[100005];
int ans[100005];
int n,m,q,t,rp;
void solve(int l,int r,int ql,int qr){
    if(ql>qr)return;
    if(l==r){
        for(int i=ql;i<=qr;i++)ans[qry[i].id]=(l==t+1?-1:l-1);
        return;
    }
    int mid=l+r>>1;
    while(rp<mid){
        rp++;
        for(auto[x,y,v]:md[rp])b.add(x,y,-v);
    }
    while(rp>mid){
        for(auto[x,y,v]:md[rp])b.add(x,y,v);
        rp--;
    }
    int lpp=ql,rpp=qr;
    for(int i=ql;i<=qr;i++){
        if(b.query(qry[i].x1,qry[i].y1,qry[i].x2,qry[i].y2)<qry[i].v)tmp[lpp++]=qry[i];
        else tmp[rpp--]=qry[i];
    }
    for(int i=ql;i<=qr;i++)qry[i]=tmp[i];
    solve(l,mid,ql,lpp-1);
    solve(mid+1,r,lpp,qr);
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            ll x;
            cin>>x;
            b.add(i,j,x);
        }
    }
    cin>>q;
    for(int i=1;i<=q;i++){
        cin>>qry[i].x1>>qry[i].y1>>qry[i].x2>>qry[i].y2>>qry[i].v;
        qry[i].id=i;
    }
    cin>>t;
    for(int i=1;i<=t;i++){
        int k;
        cin>>k;
        for(int j=1;j<=k;j++){
            int x,y;
            ll v;
            cin>>x>>y>>v;
            md[i].push_back({x,y,v});
        }
    }
    solve(1,t+1,1,q);
    for(int i=1;i<=q;i++)cout<<ans[i]<<' ';
}
```

最后再放两道类似的整体二分的题：
- [P3527 [POI 2011] MET-Meteors](https://www.luogu.com.cn/problem/P3527)
- [P1527 [国家集训队] 矩阵乘法](https://www.luogu.com.cn/problem/P1527)
