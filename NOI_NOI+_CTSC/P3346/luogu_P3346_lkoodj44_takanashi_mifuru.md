我选他为 GSAM 模板，他才是众望所归。

我们考虑，如果只建一次 GSAM 的话，一条路径会出现被 LCA 折断不好统计的尴尬情况。

那我们对于每个叶子都建一次啊，一条路径一定会在以某个叶子为根的时候被拉直的。

又因为题目限制条件，叶子节点不多于 $20$ 个，那直接做，暴建字典树，丢进 GSAM 里面就变成了[板子](https://www.luogu.com.cn/problem/P6139)。

代码如下。

```cpp
#include<bits/stdc++.h>
using namespace std;
class Trie{
    public:
    int tot=1;
    int tr[2000005][10];
    void insert(string S){
        int now=1;
        for(int i=0;i<S.size();i++){
            if(!tr[now][S[i]-'a']){
                tr[now][S[i]-'a']=++tot;
            }
            now=tr[now][S[i]-'a'];
        }
        return;
    }
};
class GSAM{
    public:
    Trie T;
    int tr[2000005][10];
    int fail[2000005];
    int len[2000005];
    int val[2000005];
    int rt[2000005];
    int tot=1;
    int add(int lst,int k){
        int now=lst;
        len[++tot]=len[lst]+1;
        int rt=tot;
        val[rt]=1;
        while(now&&!tr[now][k]){
            tr[now][k]=rt;
            now=fail[now];
        }
        if(!now){
            fail[tot]=1;
        }
        else{
            int need=tr[now][k];
            if(len[need]-len[now]==1){
                fail[rt]=need;
            }
            else{
                int N=++tot;
                for(int i=0;i<10;i++){
                    tr[N][i]=tr[need][i];
                }
                int cur=now;
                while(tr[cur][k]==need){
                    tr[cur][k]=tot;
                    cur=fail[cur];
                }
                fail[N]=fail[need];
                fail[need]=N;
                fail[rt]=N;
                len[N]=len[now]+1;
            }
        }
        return rt;
    }
    void build(){
        queue<int> q;
        rt[1]=1;
        q.push(1);
        while(!q.empty()){
            int t=q.front();
            q.pop();
            for(int i=0;i<10;i++){
                if(T.tr[t][i]){
                    rt[T.tr[t][i]]=add(rt[t],i);
                    q.push(T.tr[t][i]);
                }
            }
        }
        return;
    }
}P;
int n;
int col[100005];
vector<int> ljb[100005];
void dfs(int cur,int pos,int fa){
    for(int i=0;i<ljb[cur].size();i++){
        int v=ljb[cur][i];
        if(v==fa)continue;
        if(!P.T.tr[pos][col[v]]){
            P.T.tr[pos][col[v]]=++P.T.tot;
        }
        dfs(v,P.T.tr[pos][col[v]],cur);
    }
    return;
}
int main(){
    scanf("%d%d",&n,&col[0]);
    for(int i=1;i<=n;i++){
        scanf("%d",&col[i]);
    }
    for(int i=1;i<n;i++){
        int u,v;
        scanf("%d%d",&u,&v);
        ljb[u].push_back(v);
        ljb[v].push_back(u);
    }
    for(int i=1;i<=n;i++){
        if(ljb[i].size()>1)continue;
        if(!P.T.tr[1][col[i]]){
            P.T.tr[1][col[i]]=++P.T.tot;
        }
        dfs(i,P.T.tr[1][col[i]],0);
    }
    P.build();
    long long ans=0;
    for(int i=2;i<=P.tot;i++){
        ans+=P.len[i]-P.len[P.fail[i]];
    }
    printf("%lld\n",ans);
    return 0;
}
```
