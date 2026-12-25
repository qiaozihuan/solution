如果你通关铂金组了，那么你就没有**贝提拔**的机会了。

我觉得这题和金组 T1 一个难度，为什么那题是黄，这题是紫啊？

考虑建 Trie，每一个节点上，如果有多个串或者有儿子，它就必须向下延伸。

考虑两种延伸方法：

1. 分裂叶子节点，代价是深度减去当前节点深度再加 $2$；
2. 插入空节点，代价是深度减去当前深度，然后新增一个叶子节点。

所以在深搜时先往下走，如果没有儿子就创建自己为空节点，否则将儿子创建的节点并进来，如果另一边有空儿子就新建空节点。

如果自己是 $k$ 个字符串的结束位置，就不断找到代价最小的方法，将其使用再修改权值。

将儿子并进来和取出最小值使用可并堆即可，时间 $O(n\log n)$，空间 $O(n)$：
```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=(1<<20)+100,_g=3,M=1e9+7,M1=1e9+7,M2=1e9+9;
int T,rt,ct,t[N][2],d[N],v[N];
string s;
#include<ext/pb_ds/priority_queue.hpp>
using namespace __gnu_pbds;
using ppr=pair<int,int>;
__gnu_pbds::priority_queue<ppr,greater<ppr>,pairing_heap_tag>q1[N];
long long ans;
void dfs(int x){
    int i,y;
    if(t[x][0]||t[x][1]){
        for(i=0;i<2;++i)
            if(y=t[x][i]){
                d[y]=d[x]+1,dfs(y);
                q1[x].join(q1[y]);
            }else q1[x].push({d[x]+1,0});
    }else q1[x].push({d[x],0});
    for(i=1;i<=v[x];++i){
        auto k=q1[x].top();q1[x].pop();
        ans+=(k.first++)-d[x];
        if(k.second)q1[x].push(k);
        else ++k.first,++k.second;
        q1[x].push(k);
    }
}
int main(){
    ios::sync_with_stdio(false),cin.tie(0);
    int i,j,k,l,r,x,y,z;
    rt=ct=1;
    for(cin>>T;T--;){
        cin>>s,x=1;
        for(char &c:s){
            k=48^c;
            if(!t[x][k])t[x][k]=++ct;
            x=t[x][k];
        }++v[x];
    }dfs(1),printf("%lld\n",ans);
    return 0;
}
```
