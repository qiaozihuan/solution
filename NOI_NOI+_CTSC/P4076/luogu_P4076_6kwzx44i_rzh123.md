现有题解都是“以单词作为被分的对象”，有一篇题解也说“一开始是想着直接将 $n+m$ 个字符串作为被分的对象 , 然而并建不了图”，但是实际上是可以的。  

首先有一些比较简单的转化：  
+ 行列是等价的，相当于 $n+m$ 行；  
+ 回文单词的贡献一定是 $1$，后面不考虑；  
+ 如果一行中有某些单词的字典序大于其逆序的字典序，可以把这一行翻转，读的顺序也翻转，这样不影响答案。  

现在就是有 $n+m$ 行，每一行可以正读或反读，且单词都不回文，字典序都小于其逆序。此时如果全部从左往右读，则不存在两个不同的单词，使得一个是另一个的逆序。  

在最终的方案中，两个字符串互为逆序，当且仅当它们在初始时相同，且它们所在的行的方向不同，这时它们会有 $2$ 的贡献。可以用最小割解决。    

设 $S$ 为源点，$T$ 为汇点。  
考虑给每一行确定方向，给第 $i$ 行建一个点 $P_i$，连边 $S\rightarrow P_i\rightarrow T$，割 $S\rightarrow P_i$ 表示这一行逆序读，割 $P_i\rightarrow T$ 表示这一行正序读，如果这一行的方向已经确定，则对应边权为 $\mathrm{INF}$，否则边权为 $0$。  

“两行的方向不同时有贡献”很像 [P2057](https://www.luogu.com.cn/problem/P2057)、[P1361](https://www.luogu.com.cn/problem/P1361) 中的条件，每一个字符串 $\text{str}$ 是一个条件，对它建虚拟结点 $X,Y$，连边 $S\xrightarrow 2 X, Y\xrightarrow 2 T$，对所有包含 $\text{str}$ 的行 $i$，连边 $X\xrightarrow{\mathrm{INF}}{P_i},P_i\xrightarrow{\mathrm{INF}}{Y}$。这样当 $P_i$ 中至少有一个割 $S\rightarrow P_i$ 边时，$S\xrightarrow 2 X$ 边必须割，对 $T$ 同理。如果出现了互为逆序的串，两个都会被割，否则有一个会被割，所以每次还要减去多算的 $2$ 贡献。  

设最小割为 $c$，本质不同回文单词数量为 $p$，不同的非回文串数量为 $q$，答案是 $p+c-2q$。  

```cpp
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
using namespace std;
constexpr int N=155,INF{0x3F3F3F3F};
int n,m,cho0[N],P[N];
bool rev[N];
char a[N][N];
vector<string> str[N];
inline string reversed(string s){
    reverse(s.begin(),s.end());
    return s;
}
struct Flow{
    static constexpr int N=5e4+5,M=5e5+5;
    int nc,ec{1},eh[N],S,T;
    int dep[N],crt[N];
    struct{int nxt,to,w;}e[M<<1];
    inline void clear(){
        memset(eh+1,0,nc*sizeof(int)),ec=1;
        nc=S=T=0;
    }
    inline int newn(){return ++nc;}
    inline void ebba(int u,int v,int w){
        e[++ec]={eh[u],v,w},eh[u]=ec;
    }
    inline void adde(int u,int v,int w){
        // printf("adde %d %d %d\n",u,v,w);
        ebba(u,v,w),ebba(v,u,0);
    }
    bool bfs(int s){
        memset(dep+1,0,nc*sizeof(int));
        vector<int> q={s};
        dep[s]=1,crt[s]=eh[s];
        for(unsigned i{0};i<q.size();++i){
            int u{q[i]};
            for(int j{eh[u]};j;j=e[j].nxt){
                int v{e[j].to},w{e[j].w};
                if(dep[v]||!w) continue;
                dep[v]=dep[u]+1,crt[v]=eh[v];
                if(v==T) return true;
                q.emplace_back(v);
            }
        }
        return false;
    }
    int dfs(int u,int in=INT_MAX){
        if(u==T) return in;
        int o{0},os{0};
        for(int &i{crt[u]};i;i=e[i].nxt){
            int v{e[i].to},w{e[i].w};
            if(dep[v]!=dep[u]+1||!w) continue;
            o=dfs(v,min(w,in));
            os+=o,in-=o,e[i].w-=o,e[i^1].w+=o;
            if(!in) break;
        }
        if(!os) dep[u]=0;
        return os;
    }
    inline int dinic(){
        int s{0};
        while(bfs(S)) s+=dfs(S);
        return s;
    }
}flow;
int main(){
    int tc; scanf("%d",&tc);
    while(tc--){
        cin>>n>>m;
        for(int i{0};i<n;++i) cin>>cho0[i];
        for(int i{0};i<m;++i) cin>>cho0[i+n];
        for(int i{0};i<n;++i) scanf("%s",a[i]);
        for(int i{0};i<n;++i){
            string buf{""};
            str[i].clear();
            for(int j{0};j<=m;++j){
                if(isalpha(a[i][j])) buf+=a[i][j];
                else{
                    if(!buf.empty()) str[i].emplace_back(buf),buf="";
                }
            }
        }
        for(int i{0};i<m;++i){
            string buf{""};
            str[n+i].clear();
            for(int j{0};j<=n;++j){
                if(isalpha(a[j][i])) buf+=a[j][i];
                else{
                    if(!buf.empty()) str[n+i].emplace_back(buf),buf="";
                }
            }
        }
        n+=m;
        __gnu_pbds::gp_hash_table<string,vector<int> > all; 
        int ans{0};
        for(int i{0};i<n;++i){
            rev[i]=false;
            for(const auto &s:str[i]) if(s>reversed(s)){rev[i]=true;break;}
            if(rev[i]){
                cho0[i]=-cho0[i];
                for(auto &s:str[i]) reverse(s.begin(),s.end());
            }
            for(const auto &s:str[i])
                all[s].emplace_back(i);
        }
        flow.clear();
        flow.S=flow.newn(),
        flow.T=flow.newn();
        for(int i{0};i<n;++i){
            P[i]=flow.newn();
            if(cho0[i]==+1) flow.adde(flow.S,P[i],INF);
            if(cho0[i]==-1) flow.adde(P[i],flow.T,INF);
        }
        for(const auto &pr:all){
            if(pr.first==reversed(pr.first)){
                ++ans;
                continue;
            }
            ans-=2;
            int X=flow.newn(),Y=flow.newn();
            flow.adde(flow.S,X,2);
            flow.adde(Y,flow.T,2);
            for(int j:pr.second){
                flow.adde(X,P[j],INF);
                flow.adde(P[j],Y,INF);
            }
        }
        int fl=flow.dinic();
        ans+=fl;
        cout<<ans<<'\n';
    }
    return 0;
}
```
