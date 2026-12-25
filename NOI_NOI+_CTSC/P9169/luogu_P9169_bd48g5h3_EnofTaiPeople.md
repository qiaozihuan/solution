### 前言

2023 年 4 月 2 日，我在考场上写了两个小时暴力转移因为没判红棋重合，获得了 20 分的好成绩！

后来因为洛谷评测机效率不如官方评测机，所以改完之后依旧会被卡常，看着那么多七维数组，想尝试卡常却无能为力。

2023 年 8 月 26 日，我只用了半个小时，依旧是暴力转移，曾经的七维数组只剩下三维，终于以极其精简的暴力通过了此题。

E_space，你还好吗？

### 解法

众所周知，这类有向图博弈问题有一种能避免大多数分类讨论的方法：最短路快速算法！

考虑进行松弛操作，具体地，你只要会做 DAG 的情况就可以，你需要能够根据一个节点所有后继的状态来转移到这个节点的状态。

由于每一个节点的后继的行动方都与自己相反，我们设 $f(S)$ 表示状态 $S$ 的胜负情况，当这是一个胜态时，$f(S)=minstep-M$，负态时 $f(S)=M-maxstep$，平态时 $f(S)=0$。

首先将一定的负态的 $f(S)\leftarrow M$ 并放入队列，然后不断枚举队头的后继，转移之后看其状态是否改变，若改变则插入队列反复更新。

注意需要剪枝，从起始状态开始记搜，同时连边，保证红棋编号偏序关系一定这样的话有效状态不到 $5\times10^5$，即使显式建图也完全可以接受。

于是时间复杂度为 $O(k(nm)^3)$，其中 $k$ 是一个较小的常数，可以通过。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105,M=5e5+12;
using ll=long long;
int T,n,m,ct,d[N][N][N],et,f[M];
int hd[M],ed[M*10],to[M*10];
int Hd[M],Ed[M*10],To[M*10];
int q[M*20],L,R;
void ag(int x,int y){
    ed[++et]=y,to[et]=hd[x],hd[x]=et;
    Ed[et]=x,To[et]=Hd[y],Hd[y]=et;
}
vector<int>_O,_X;
bitset<M>vr,Iq;
char s[N*10];
int dfs(int x,int y,int z,int p){
    if(x==y||s[x]||s[y]||s[z])return 0;
    if(x>y)swap(x,y);
    if(d[x][y][z])return d[x][y][z];
    int k=++ct,g;
    f[d[x][y][z]=k]=hd[k]=Hd[k]=0;
    if(vr[k]=p){
        if(x==z||y==z)f[q[++R]=k]=M,Iq[k]=1;
        else{
            if(z%m&&(g=dfs(x,y,z-1,0)))ag(k,g);
            if(z%m<m-1&&(g=dfs(x,y,z+1,0)))ag(k,g);
            if(z/m&&(g=dfs(x,y,z-m,0)))ag(k,g);
            if(!hd[k])f[q[++R]=k]=M,Iq[k]=1;
        }
    }else{
        if(x==z||y==z||!(z/m))f[q[++R]=k]=M,Iq[k]=1;
        else{
            if(x%m&&(g=dfs(x-1,y,z,1)))ag(k,g);
            if(x%m<m-1&&(g=dfs(x+1,y,z,1)))ag(k,g);
            if(x/m&&(g=dfs(x-m,y,z,1)))ag(k,g);
            if(x/m<n-1&&(g=dfs(x+m,y,z,1)))ag(k,g);
            swap(x,y);
            if(x%m&&(g=dfs(x-1,y,z,1)))ag(k,g);
            if(x%m<m-1&&(g=dfs(x+1,y,z,1)))ag(k,g);
            if(x/m&&(g=dfs(x-m,y,z,1)))ag(k,g);
            if(x/m<n-1&&(g=dfs(x+m,y,z,1)))ag(k,g);
            if(!hd[k])f[q[++R]=k]=M,Iq[k]=1;
        }
    }return k;
}
void calc(int x){
    int k=-1e9,rp=f[x];
    for(int i=hd[x];i;i=to[i])
        k<f[ed[i]]&&(k=f[ed[i]]);
    f[x]=k<0?-k-1:k>0?-k+1:0;
    if(f[x]!=rp&&!Iq[x])Iq[q[++R]=x]=1;
}
int main(){
    ios::sync_with_stdio(false);
    int i,j,k,l,r,x,y;
    cin>>k>>T;
    while(T--){
        memset(d,0,sizeof(d));
        memset(f,0,sizeof(f));
        cin>>n>>m,_O.clear(),_X.clear();
        Iq.reset();
        string _s;ct=et=R=0,L=1;
        for(i=0;i<n;++i)
            for(j=0,cin>>_s;j<m;++j){
                s[i*m+j]=(_s[j]=='#');
                if(_s[j]=='O')_O.push_back(i*m+j);
                if(_s[j]=='X')_X.push_back(i*m+j);
            }
        dfs(_O[0],_O[1],_X[0],0);
        while(L<=R){
            x=q[L++];
            for(i=Hd[x];i;i=To[i])calc(Ed[i]);
        }
        if(f[1]<0)printf("Red %d\n",f[1]+M);
        else if(f[1]>0)printf("Black %d\n",M-f[1]);
        else puts("Tie");
    }
    return 0;
}
```
