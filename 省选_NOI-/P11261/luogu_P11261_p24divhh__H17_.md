## 题目分析

由于限制是最低的，不妨据此建一个笛卡尔树。

我们使用常见策略：启发式合并。

我们假设左边比较少，我们枚举左边取了几个，对右边进行计算。

我们发现式子是类似 $\sum_{i=l}^r \max(h-\lceil\frac{p}{i}\rceil+1,0)$ 的东西，可以通过计算发现临界值时 $\lceil\frac{p}{h}\rceil$，前缀和一下就行了。

时间复杂度 $O(n\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=1e5+1;
int n,p,a[N],rt,ans,val[N],sum[N];
struct CartesianTreeNode{
    int id,ls,rs,val,l,r;
    CartesianTreeNode(int idd=0,int vall=0):id(idd),ls(0),rs(0),val(vall),l(idd),r(idd){};
}f[N];
void build(){
    static stack<pair<int,int> >st;
    while(!st.empty())
        st.pop();
    for(int i=1;i<=n;i++){
        f[i]=CartesianTreeNode(i,a[i]);
        while(!st.empty()&&a[i]<st.top().second)
            st.pop();
        if(!st.empty())
            f[i].ls=f[st.top().first].rs,f[st.top().first].rs=i;
        else
            f[i].ls=rt,rt=i;
        st.push({i,a[i]});
    }
    return;
}
int calc(int l,int r,int h){
    l=max(l,(p+h-1)/h);
    if(l>r)
        return 0;
    else
        return (h+1)*(r-l+1)-(sum[r]-sum[l-1]);
}
void dfs1(int u){
    if(f[u].ls){
        dfs1(f[u].ls);
        f[u].l=f[f[u].ls].l;
    }
    if(f[u].rs){
        dfs1(f[u].rs);
        f[u].r=f[f[u].rs].r;
    }
    return;
}
void dfs2(int u){
    if(f[u].ls)
        dfs2(f[u].ls);
    if(f[u].rs)
        dfs2(f[u].rs);
    int sizls=(f[u].ls?(f[f[u].ls].r-f[f[u].ls].l+1):0),
        sizrs=(f[u].rs?(f[f[u].rs].r-f[f[u].rs].l+1):0);
    if(sizls<sizrs){
        for(int i=0;i<=sizls;i++)
            ans+=calc(i+1,i+sizrs+1,f[u].val);
    }
    else{
        for(int i=0;i<=sizrs;i++)
            ans+=calc(i+1,i+sizls+1,f[u].val);
    }
    return;
}
signed main(){
    cin>>n>>p;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=n;i++)
        sum[i]=sum[i-1]+(p+i-1)/i;
    build();
    dfs1(rt),dfs2(rt);
    cout<<ans;
    return 0;
}
```
