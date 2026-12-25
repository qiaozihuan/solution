在做这道题前先考虑弱化版：

>有一个字符串集合 $S$，$q$ 次询问，每次询问给出一个字符串 $s$ 并求出 $S$ 中所有字符串在给出的字符串 $s$ 中出现的次数之和 。
>
>solution：首先对字符串集合 $S$ 建立 AC 自动机，设 $f_i$ 表示集合 $S$ 中有多少个字符串是 $i$ 代表的字符串的后缀，然后将字符串 $s$ 放在自动机上跑，每到一个节点 $u$，答案累加 $f_u$ 即可。

回到本题，将操作离线，并沿用弱化版的思路，对操作一出现的字符串建立自动机，然后对 $S_i$ 之间的关系建图，并在图中遍历。

询问和弱化版相同，自动机要动态维护 $f_i$ 的值，支持动态加入或删除一个字符串，考虑 $f_i$ 的本质是在 $fail$ 树中节点 $u$ 有多少个祖先是终止节点，用 dfs 序拍扁，线段树维护即可。

```cpp
// qwq
#include <bits/stdc++.h>
using namespace std;
namespace Work{
    constexpr int N=1e6+7;
    struct SegTree{
        int s[N<<2];
        void ins(int k,int l,int r,int x,int y,int v){
            if(l>=x&&r<=y){s[k]+=v;return;} int mid=l+r>>1;
            if(x<=mid)ins(k<<1,l,mid,x,y,v);
            if(y>mid) ins(k<<1|1,mid+1,r,x,y,v);
        }
        int q(int k,int l,int r,int x){
            if(l==r)return s[k];int mid=l+r>>1;
            if(x<=mid)return q(k<<1,l,mid,x)+s[k];
            return q(k<<1|1,mid+1,r,x)+s[k];
        }
    }Tr;
    int ch[N][26],fail[N],cnt=1;
    int d1[N],d2[N],dft;
    vector<int>e[N];
    int ins(char *s){
        int u=1,len=strlen(s+1);
        for(int i=1,c;i<=len;i++,u=ch[u][c])
            !ch[u][c=s[i]-'a']&&(ch[u][c]=++cnt);
        return u;
    }
    void build(){
        for(int i=0;i<26;i++)ch[0][i]=1;
        queue<int> q; q.push(1);
        while(!q.empty()){
            int u=q.front();q.pop();
            e[fail[u]].push_back(u);
            for(int i=0;i<26;i++)
                if(!ch[u][i])ch[u][i]=ch[fail[u]][i];
                else fail[ch[u][i]]=ch[fail[u]][i],q.push(ch[u][i]);
        }
    }
    void dfs1(int u){d1[u]=++dft;for(int v:e[u])dfs1(v);d2[u]=dft;}
    char s[N],r[N*3],*rp[N];
    int qt[N];
    long long ans[N];
    vector<pair<int,int>>edge[N];
    int n,qc;
    void dp(int u){
        if(qt[u]){
            int x=qt[u],len=strlen(rp[x]),now=1;
            long long num=0;
            for(int i=0;i<len;i++){
                now=ch[now][rp[x][i]-'a'];
                num+=Tr.q(1,1,dft,d1[now]);
            }
            ans[x]=num;
        }
        for(auto i:edge[u]){
            int str=i.second;
            if(str)Tr.ins(1,1,dft,d1[str],d2[str],1);
            dp(i.first);
            if(str)Tr.ins(1,1,dft,d1[str],d2[str],-1);
        }
    }
    int Main(){
        int cur=0;
        scanf("%d",&n);
        for(int i=1;i<=n;i++){
            int op;scanf("%d",&op);
            if(op==1){
                int pid;scanf("%d %s",&pid,s+1);
                edge[pid].push_back({i,ins(s)});
            }
            else{
                rp[++qc]=r+cur+1;int id;
                scanf("%d %s",&id,rp[qc]);
                edge[id].push_back({i,0});
                qt[i]=qc,cur+=strlen(rp[qc])+2;
            }
        }
        build(),dfs1(1),dp(0);
        for(int i=1;i<=qc;i++)
            printf("%lld\n",ans[i]);
        return 0;
    }
}
int main(){
    Work::Main();
    return 0;
}
```
