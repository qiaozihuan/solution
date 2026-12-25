显然树是一个菊花，不妨先枚举菊花中心 $x$ 计算贡献。

一个任务内部的贡献是好算的，考虑其余的贡献。

不妨考虑图论建模，对每个任务建边 $S_{i,1} \to S_{i,len_i}$，那么任务之间的边贡献形如添加最小代价的边使得原图存在欧拉路径（把孤立点全部删去）。

考虑开头结尾的贡献形式：默认有 $2$ 的代价，并且开头和结尾不是菊花中心 $x$ 又会各有 $1$ 的代价，考虑把这件事也写成欧拉路径的形式，不难发现钦定欧拉路径开头结尾都是 $x$ 即可，也就是只要构造一个欧拉回路最小化代价即可。

平衡入度出度相对简单，关键是如何使得原图联通，不妨先只考虑平衡入度出度，那么此时的答案为 $(\sum_{i=1,i \not = x}^{m} 2\max(0,\text{In}_i-\text{Out}_i))+\max(0,\text{In}_x-\text{Out}_x)-\max(0,\text{Out}_x-\text{In}_x)$。

如果按照这个办法去构造，那么会出现不联通当且仅当一个不包含 $x$ 的联通块中所有点都满足 $\text{In}_i=\text{Out}_i$（否则只要有连出去的边要么是抵达 $x$ 要么可以通过 $x$ 中转，故一定可以联通），对于每个此类联通块让贡献增加 $2$ 即可。

不难发现枚举 $x$ 是不必要的，在上述过程中可以直接对每个 $x$ 计算答案，那么就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e6+114;
int k,m;
vector<int> S[maxn];
int In[maxn],Out[maxn];
int fa[maxn];
int found(int u){
    return fa[u]=(fa[u]==u?u:found(fa[u]));
}
int use[maxn];
int vis[maxn];
int ans[maxn];
int tag=2;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>k>>m;
    for(int i=1;i<=m;i++) fa[i]=i;
    for(int i=1;i<=k;i++){
        int l;
        cin>>l;
        S[i].resize(l);
        for(int j=0;j<l;j++) cin>>S[i][j];
        In[S[i][0]]++;
        Out[S[i][l-1]]++;
        fa[found(S[i][0])]=found(S[i][l-1]);
    }
    for(int i=1;i<=k;i++){
        for(int j=0;j+1<(int)S[i].size();j++){
            if(S[i][j]!=S[i][j+1]){
                tag+=2;
                ans[S[i][j]]--;
                ans[S[i][j+1]]--;
            }
        }
    }
    for(int i=1;i<=m;i++){
        if(In[i]>0||Out[i]>0){
            vis[found(i)]=1;
            if(In[i]!=Out[i]) use[found(i)]=1;
            tag+=max(0,In[i]-Out[i])*2;
            ans[i]-=max(0,In[i]-Out[i]);
        }
    }
    for(int i=1;i<=m;i++){
        if(found(i)==i&&vis[i]==1){
            if(use[i]==0){
                tag+=2;
            }
        }
    }
    for(int i=1;i<=m;i++){
        if(vis[found(i)]==1&&use[found(i)]==0) ans[i]-=2;
    }
    for(int i=1;i<=m;i++) ans[i]-=max(0,Out[i]-In[i]);
    int answer=1e9;
    for(int i=1;i<=m;i++) answer=min(answer,ans[i]+tag);
    cout<<answer<<"\n";
    return 0;
}
```
