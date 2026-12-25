# P17060 题解

前置知识：上下界网络流。

## 思路

如果某个位置出现绿色，那么这个位置的字母已经唯一确认了。

如果某个字母在同一个单词中，只出现黄色和绿色，那么我们可以确定这个字母出现次数的最小值（即黄色和绿色的数量之和）。如果出现黑色，那么我们可以确定这个字母出现次数的精确值（即黄色和绿色的数量之和）。

那么，对于第 $i$ 个字母（$0 \le i \le 25$），我们可以用一个二元组 $(t,c)$ 表示其出现次数，具体地，$(0,c)$ 表示该字母至少出现 $c$ 次，$(1,c)$ 表示该字母恰好出现 $c$ 次。这里的次数都是排除已经确认的绿色的位置。

用 $p_{i,j}$ 表示第 $i$ 个位置的字符能否填第 $j$ 个字符，若 $p_{i,j}=0$ 则表示不可能，$p_{i,j}=1$ 则表示可能，$p_{i,j}=2$ 则表示必定。初始时，$p_{i,j}=1$，然后如果该位置 $i$ 对于字母 $j$ 出现黑色或黄色，则表示位置 $i$ 不可能填字母 $j$，则 $p_{i,j}=0$，当某个位置出现过绿色时，那它必然存在 $2$，那么可以将其它字母全部置为 $0$。

那么，根据一个位置是否出现 $2$，我们可以把唯一确定的位置先填了，然后这些位置就不管了。

接下来考虑图论建模，转化为网络流。

点 $c_{i,j}$ 表示第 $i$ 个位置取第 $j$ 个字母，点 $g_i$ 表示第 $i$ 个位置，点 $t_i$ 表示第 $i$ 个字母，点 $S$ 表示源点，点 $T$ 表示汇点。然后按照如下方式建图：

- $S \rightarrow t_i$，如果第 $i$ 个字母的二元组 $(t,c)$ 有 $t=0$，则表示至少要取 $c$ 个，那么流量下界为 $c$，上界为 $+\infty$；如果 $t=1$，则表示恰好取 $c$ 个，那么流量上下界均为 $c$。可以理解为每种字母的供应源。
- $t_j \rightarrow c_{i,j}$，流量上界为 $1$，下界为 $0$，表示第 $i$ 个位置是否填第 $j$ 个字母。可以理解为字母供应源供给到每个位置。
- $c_{i,j} \rightarrow g_i$，流量上界为 $1$，下界为 $0$，表示第 $i$ 个位置是否填第 $j$ 个字母。
- $g_i \rightarrow T$，流量上下界均为 $1$，表示第 $i$ 个位置必须恰好填入 $1$ 个字母。

求有源汇上下界最大流即可，最后判断上面第二种边每个位置哪一个字母满流，就说明该位置去了这个字母。

## 代码

核心代码，只保留关键的图论建模部分，`add_flow(a,b,c)` 表示 $a \rightarrow b$，容量为 $c$。

```cpp
#define _rep(i,a,b) for (int i=(a);i<=(b);++i)

using namespace IO;
using namespace Graph;
using namespace DINIC;

int n,m,SS,TT;
char s[N];
char t[N];
int poss[505][26]; // 0: impos' 1: pos' 2: conf'
pii dat[26]; // {0,c}: >=c {1,c}: ==c
pii cnt[26]; // {G/Y,B}
int eid[505][26];
char ans[505];
int in[N],out[N];

constexpr inline int get(const int& i,const int& c) {
    return i*26+c+1;
}

constexpr inline int get2(const int& i) {
    return (m+1)*26+i;
}

int main() {
    // FRR("P17060_1.in");
    Graph::init_graph(N,M,true);
    DINIC::init();
    S=N-1,T=N-2;
    read(n,m);
    SS=(m+1)*26+m+1,TT=(m+1)*26+m+2;
    _rep(i,1,m) _rep(j,0,25) poss[i][j]=1;
    _rep(tt,1,n-1) {
        readstr(s+1);
        readstr(t+1);
        memset(cnt,0,sizeof(cnt));
        _rep(i,1,m) {
            if (t[i]=='G') poss[i][s[i]-'a']=2;
            else poss[i][s[i]-'a']=0;
            if (t[i]=='Y' || t[i]=='G') cnt[s[i]-'a'].first++;
            else if (t[i]=='B') cnt[s[i]-'a'].second++;
        }
        _rep(i,0,25) if (cnt[i].first || cnt[i].second) {
            if (cnt[i].second) dat[i]={1,cnt[i].first};
            else if (!dat[i].first) chmax(dat[i].second,cnt[i].first);
        }
    }
    _rep(i,1,m) {
        bool two=false;
        _rep(j,0,25) if (poss[i][j]==2) {
            dat[j].second--;
            two=true;
            break;
        }
        if (!two) continue;
        _rep(j,0,25) if (poss[i][j]!=2) poss[i][j]=0;
    }
    _rep(i,1,m) ans[i]='@';
    _rep(i,0,25) {
        int mn,mx;
        if (!dat[i].first) mn=dat[i].second,mx=500;
        else mn=mx=dat[i].second;
        in[i+1]+=mn,out[SS]+=mn;
        add_flow(SS,i+1,mx-mn);
    }
    _rep(i,1,m) _rep(j,0,25) if (poss[i][j]==1) {
        int mn=0,mx=1;
        eid[i][j]=tot;
        add_flow(j+1,get(i,j),mx-mn);
        in[get(i,j)]+=mn,out[j+1]+=mn;
        add_flow(get(i,j),get2(i),mx-mn);
        out[get(i,j)]+=mn,in[get2(i)]+=mn;
    } else if (poss[i][j]==2) ans[i]='a'+j;
    _rep(i,1,m) if (ans[i]=='@') {
        int mn=1,mx=1;
        add_flow(get2(i),TT,mx-mn);
        in[TT]+=mn,out[get2(i)]+=mn;
    }
    _rep(i,1,(m+1)*26+m+2) {
        if (in[i]>out[i]) add_flow(S,i,in[i]-out[i]);
        else add_flow(i,T,out[i]-in[i]);
    }
    add_flow(TT,SS,inf);
    dinic();
    S=SS,T=TT;
    dinic();
    _rep(i,1,m) if (ans[i]=='@') _rep(j,0,25) if (eid[i][j] && !f[eid[i][j]]) ans[i]='a'+j;
    _rep(i,1,m) putchar(ans[i]);
    return 0;
}
```
