## 题目分析

我是分治初学者，根据我的理解贡献的可能方案形成一个稠密图的时候可能可以尝试劈开，然后处理两边之间的贡献。比如区间子区间这种问题有的就可以这样子做。

首先考虑分治，当前分治区间时 $[l,r]$，对于所有跨过 $[l,mid],(mid,r]$ 的询问全部这一次处理，剩下的递归处理。由于分治的优秀结构，你每次都可以线性左右的暴力对当前分治区间处理。

这里考虑左右两部分拼起来，拼接处需要记录值，同时普通的 LIS DP 也需要记录添加的那个方向的值。因此需要记录两个方向的值。$f_{i,j,k}$ 表示左边 $[i,mid]$ 中最右边为 $j$，最左边是 $k$；$g_{i,j,k}$ 表示右边 $(mid,i]$ 中最左边为 $j$，最右边是 $k$。这个 DP 可以直接前缀和优化转移做到 $O(len\times k^2)$。考虑继续对相同的合并 $f'_{i,j}=\sum f_{i,j,k}$，因为 $k$ 没有任何作用，类似的也有 $g'_{i,j}$。

考虑询问枚举所有当前区间的询问。如果不属于要此刻处理的那就先存到左右两边，一会递归的时候下放。如果需要立刻处理，那么合并一下 $f_l,g_r$ 即可，注意判断左右为空的情况。

时间复杂度 $O(nk^2\log n+qk^2)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=5e4+1,K=21,Q=2e5+1,p=1e9+7;
int n,k,q,a[N],f[N][K][K],g[N][K][K],queryid[Q],ans[Q];
array<int,2>queries[Q];
void calc(int l,int r,int ql,int qr){
    if(ql>qr)
        return;
    if(l==r){
        for(int i=ql,qid;i<=qr;i++){
            qid=queryid[i];
            ans[qid]=2;
        }
        return;
    }
    int mid=midpoint(l,r);
    memset(f[mid+1],0,sizeof(f[mid+1])),memset(g[mid],0,sizeof(g[mid]));
    for(int i=mid;i>=l;i--){
        memcpy(f[i],f[i+1],sizeof(f[i]));
        (++f[i][a[i]][a[i]])%=p;
        for(int tt=1;tt<=k;tt++){
            for(int j=k;j>=a[i];j--)
                (f[i][tt][a[i]]+=f[i+1][tt][j])%=p;
            f[i][tt][0]=0;
            for(int j=1;j<=k;j++)
                (f[i][tt][0]+=f[i][tt][j])%=p;
        }
    }
    for(int i=mid+1;i<=r;i++){
        memcpy(g[i],g[i-1],sizeof(g[i]));
        (++g[i][a[i]][a[i]])%=p;
        for(int tt=1;tt<=k;tt++){
            for(int j=1;j<=a[i];j++)
                (g[i][tt][a[i]]+=g[i-1][tt][j])%=p;
            g[i][tt][0]=0;
            for(int j=1;j<=k;j++)
                (g[i][tt][0]+=g[i][tt][j])%=p;
        }
    }
    vector<int>a,b;
    for(int i=ql,qid;i<=qr;i++){
        qid=queryid[i];
        if(queries[qid][1]<=mid)
            a.push_back(qid);
        else if(queries[qid][0]>mid)
            b.push_back(qid);
        else{
            auto[l,r]=queries[qid];
            ans[qid]=1;
            for(int i=1;i<=k;i++)
                (ans[qid]+=(f[l][i][0]+g[r][i][0])%p)%=p;
            for(int i=1,s=0;i<=k;i++){
                (s+=f[l][i][0])%=p;
                (ans[qid]+=1ll*s*g[r][i][0]%p)%=p;
            }
        }
    }
    int curl=ql-1,curr=qr+1;
    for(auto qid:a)
        queryid[++curl]=qid;
    for(auto qid:b)
        queryid[--curr]=qid;
    return calc(l,mid,ql,curl),calc(mid+1,r,curr,qr);
}
string program(){
    cin>>n>>k;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    cin>>q;
    for(int i=1,l,r;i<=q;i++){
        cin>>l>>r;
        queryid[i]=i,
        queries[i]={l,r};
    }
    calc(1,n,1,q);
    for(int i=1;i<=q;i++)
        println("{}",ans[i]);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
