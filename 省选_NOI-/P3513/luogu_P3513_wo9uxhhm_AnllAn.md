个人认为是很有思维含量的一道~~毕竟[交了16发左右](https://www.luogu.com.cn/record/list?pid=P3513&user=Aaa_liang&page=1)~~
## 题目大意
给你 $n$ 个人和 $m$ 个熟人关系，你要把这 $n$ 个人分为两组，$A$ 组内任意二人都不能相互熟悉，$B$ 组内任意两人都必须相互熟悉，求合理分组的方案数。

## 大体思路
前置芝士：[P4782 【模板】2-SAT](https://www.luogu.com.cn/problem/P4782)，也可以查看这篇蒟蒻写的[学习笔记](https://www.luogu.com.cn/blog/is-saliang-awa/post-2-sat)。

我们约定，对于一个点加入同谋会的编号为 $i$，加入后勤则为 $i+n$。

看到 `两人` 和 `必须` 这种话术就可以联想到 2-sat，而恰恰这个题建图也是很裸的 2-sat。如果 $i$ 和 $j$ 为熟人，则 $i$ 向 $j+n$ 连边；否则 $j$ 向 $i+n$ 连边。

建边很容易，难的是如何统计方案数。没有思路的话不妨先把第一个方案求出来，再慢慢探索。我们发现，如果要把一个人从同谋调到后勤，要么后勤中全是熟人可以直接转过去，要么后勤中只有一个人不熟，存在冲突，这样就可以对调。同理，如果你要从后勤调到同谋，同谋中也最多只能有一个人不认识。我们可以拿一个数组 $pl$ 存冲突的人，即如果 $i$ 与 $j$ 存在冲突，那我们就把 $pl_i=j$。而我们可不可以同时把两个人从同谋调到后勤呢？我们知道，在同谋中的任何两个人都不认识，如果一起调的话就会让后勤里存在至少两个不认识的人。反之也是一样。**这就意味着每次最多对调/单调一个人。**

大体思路想好了，我们再来扣扣细节。不妨分类讨论对调与单调的情况：

如果我们要把 $i$ 和 $j$ 对调，那只能存在一个人有冲突，即 $pl_i=j$，而 $pl_j=0$。这里个人认为有点难理解，我的理解大概是这样的：因为关系是双向的，如果你 $i$ 在同谋，$j$ 在后勤，那对于 $i$ 来说他和 $j$ 不熟，存在冲突；而 $j$ 和 $i$ 不熟，正好，没有冲突。

而如果我们只是把 $i$ 单调，那就要求 $i$ 属于的组别至少存在两个人，不然 $i$ 一走那个组别就没人了。

思路大概就是这样，下面来一些注意事项：

1. 如果在建立第一个方案时发现根本建立不出来，直接输出 $0$ 就好了。

1. 如果在建立第一个方案时发现有组别没人，那 $ans$ 初始化就为 $0$，否则为 $1$。

1. 如果习惯写 `define int long long` 邪教，起码在这道题，请改掉。

## 代码演示
大体思路就是这样，如果有不清楚/不清晰的地方，还请结合代码和注释理解。
```cpp
#include<iostream>
#include<cstring>
using namespace std;
struct Edge{
    int l,nxt;
}edges[25000005];
int n,tt=1,head[10005];
int tot,dfn[10005],low[10005];
int top,instk[10005],stk[10005];
int cnt,scc[10005],pl[10005],ml[2];
bool vu[5005][5005],mp[10005];
void add_edge(int f,int l){
    tt+=1;
    edges[tt]={l,head[f]};
    head[f]=tt;
}
void tarjian(int x){
    tot+=1,top+=1;
    dfn[x]=low[x]=tot;
    instk[x]=1,stk[top]=x;
    for(int i=head[x];i;i=edges[i].nxt){
        int l=edges[i].l;
        if(!low[l]){
            tarjian(l);
            low[x]=min(low[x],low[l]);
        }
        else if(instk[l]) low[x]=min(low[x],dfn[l]);
    }
    if(dfn[x]==low[x]){
        int y;cnt+=1;
        do{
            y=stk[top],top-=1,instk[y]=0;
            scc[y]=cnt;
        }while(y!=x);
    }
}
signed main(){
    int op,l;
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>op;
        for(int j=1;j<=op;j++){
            cin>>l;
            vu[i][l]=1;//为熟人
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(i==j) continue;
            if(vu[i][j]){add_edge(i,j+n);}
            else{add_edge(i+n,j);}
        }
    }
    for(int i=1;i<=2*n;i++) if(!low[i]) tarjian(i);
    for(int i=1;i<=n;i++){
        if(scc[i]==scc[i+n]){
            cout<<0;
            return 0;
        }
        //打组别标记+存每个组别的人数
        if(scc[i]<scc[i+n]) mp[i]=1,ml[1]+=1;
        else ml[0]+=1;
    }
    int ans=(ml[0]&&ml[1]);//初始化ans
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(mp[i]==mp[j]) continue;
            if(mp[i]!=vu[i][j]){//存在冲突
                if(pl[i]){
                    pl[i]=-1;//冲突>=2
                    break;
                }
                pl[i]=j;//冲突=1就存下让i产生冲突的人
            }
        }
    }
    for(int i=1;i<=n;i++){
        if(pl[i]==-1) continue;
        if(!pl[i]){if(ml[mp[i]]>=2) ans+=1;}//不存在冲突 一定一定要注意if对应关系！（血的教训）
        else if(!pl[pl[i]]) ans+=1;//存在冲突
    }
    cout<<ans;
    return 0;
}
```
