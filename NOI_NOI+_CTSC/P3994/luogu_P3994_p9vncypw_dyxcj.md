令 $fa_i$ 为 $i$ 的所有祖先的集合，$d_i$ 为节点 $i$ 的深度，$dp_i$ 为节点 $i$ 到节点 $1$ 的最小代价。  
写出 DP 式：$dp_i=\min_{j\in fa_i}{dp_j+(d_i-d_j)*P_i+Q_i}$，时间复杂度 $O(N^2)$。  
将 DP 写为 $dp_i=d_i*P_i+Q_i+min_{j\in fa_i}{dp_j-P_i*d_j}$，是斜率优化 DP。  
如果这道题退化为链，就和正常的斜率优化 DP 一样用单调队列优化即可，当图为树的时候既可以看作很多条链，当访问到节点 $i$ 的时候，将 $i$ 弹出的节点记录下来，在 $i$ 离开队列时恢复这些点即可消除 $i$ 的影响。  
查找的时候用二分找到第一个斜率大于 $P_i$ 的位置 $id$ 则为更新点。  
代码：   
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
struct RP{
    int u,s;
};
int n,fa[N],s[N],tot;
long long a[N],b[N],c[N],d[N],dp[N];
vector<int>son[N],z[N];
vector<RP>S;
bool Sum(int a,int b,int c){
    return (dp[b]-dp[a])*(d[c]-d[b])>=(dp[c]-dp[b])*(d[b]-d[a]);
}
int query(int i){
    long long K=b[i];
    int l=0,r=tot-1,id=s[tot];
    while(l<=r){
        int mid=(l+r)>>1,a=s[mid],b=s[mid+1];
        if((dp[b]-dp[a])<=K*(d[b]-d[a]))id=b,l=mid+1;
        else id=a,r=mid-1;
    }
    return id;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    for(int i=2;i<=n;++i)cin>>fa[i]>>a[i]>>b[i]>>c[i],son[fa[i]].push_back(i);
    for(int i=2;i<=n;++i)d[i]=d[fa[i]]+a[i];
    S.push_back({1,0});
    while(!S.empty()){
        auto x=S.back();
        S.pop_back();
        if(x.s==0){
            if(x.u!=1){
                int j=query(x.u);
                dp[x.u]=dp[j]+b[x.u]*(d[x.u]-d[j])+c[x.u];
            }
            z[x.u].clear();
            while(tot>=1&&Sum(s[tot-1],s[tot],x.u))z[x.u].push_back(s[tot]),--tot;
            s[++tot]=x.u,S.push_back(RP{x.u,1});
            for(int i=son[x.u].size()-1;i>=0;--i)S.push_back(RP{son[x.u][i],0});
        }else{
            tot--;
            while(!z[x.u].empty())s[++tot]=z[x.u].back(),z[x.u].pop_back();
        }
    }
    for(int i=2;i<=n;++i)cout<<dp[i]<<'\n';
    return 0;
}
```
