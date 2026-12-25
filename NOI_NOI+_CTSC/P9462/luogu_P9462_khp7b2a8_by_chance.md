[Link](https://www.luogu.com.cn/problem/P9462)

分三步解决问题。

首先，以 $1$ 为根，试图确定一条与根相邻的边。我们询问所有点与 $1$ 的中点，找到可以取中点次数最大的那个点，它所取的最后一次中点的结果一定与 $1$ 相邻。

> 证明：熟知对任何正整数 $n$，$1,2,\cdots,n$ 中 $2$ 的幂次最高的数一定是 $2$ 的方幂。能取中点的次数就是深度中 $2$ 的幂次，而是 $2$ 的方幂意味着取完中点后的深度为 $1$，即相邻。

然后来确定所有点的深度。设已知 $1$ 与 $p$ 相邻，再询问所有点与 $p$ 的中点。如果点 $x$ 与 $1$ 的中点为 $y$，则 $d_x=2d_y$；如果点 $x$ 与 $p$ 的中点为 $y$，则 $d_x=2d_y \pm 1$，其中 $x,y$ 在 $p$ 的子树内时取负号，在 $p$ 的子树外时取负号。可以写一个拓扑排序来实现。

最后确定每个点的父亲。深度为 $1$ 的点已经确定。对深度为 $k$ 的点 $u$，我们随便取一个深度为 $k-2$ 的点 $v$，不断令 $v$ 变成 $u,v$ 的中点，直到 $v$ 的深度为 $k-1$，此时 $v$ 就是 $u$ 的父亲。如果中途某次 $u,v$ 不能取中点，就让$v$ 变成 $v$ 的父亲继续找。正确性在于第一次操作后 $v$ 就一定在 $u$ 到根的路径上了。

操作次数上界是 $2n+\sum_{k=1}^{n} \lceil \log_2 k \rceil$，能过。

Code：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=10006;
int id,n,c[N][2],m;
int a[N],deg[N],f[N],lst[N],p;
int b[N],dep[N],g[N],fa[N],d,st;
void query(int u,int v,int&r){
    cout<<"? "<<u<<" "<<v<<endl;
    fflush(stdout);
    cin>>r;
    if(r==-1)exit(0);
}
void ans(int u,int v){c[++m][0]=u;c[m][1]=v;}
queue<int> Q;vector<int> son[N];
int main(){
    cin>>id>>n;
    for(int i=2;i<=n;i++)query(1,i,a[i]);
    for(int i=2;i<=n;i++)if(a[i])deg[a[i]]++;
    for(int i=2;i<=n;i++)if(!deg[i])Q.push(i),f[i]=0;
    while(!Q.empty()){
        int u=Q.front(),v=a[u];Q.pop();
        --deg[v];f[v]=max(f[v],f[u]+1);
        if(!deg[v])Q.push(v);
    }f[0]=-1;
    for(int i=2;i<=n;i++)if(f[i]>f[p])p=i;dep[p]=1;
    for(int i=2;i<=n;i++)if(i!=p)query(i,p,b[i]);
    for(int i=2;i<=n;i++)if(i!=p){
        if(a[i]!=p)son[a[i]].push_back(i);
        if(b[i]!=1)son[b[i]].push_back(i);
        if(a[i]==p)dep[i]=2,Q.push(i),g[i]=1;
        if(b[i]==1)dep[i]=1,Q.push(i),g[i]=2;
    }
    while(!Q.empty()){
        int u=Q.front();d=max(d,dep[u]);Q.pop();
        for(int v:son[u]){
            g[v]=g[u];//g数组记下是否在p的子树内
            if(u==a[v])dep[v]=dep[u]*2;
            else{
                if(g[v]==1)dep[v]=2*dep[u]-1;
                else dep[v]=2*dep[u]+1;
            }
            Q.push(v);
        }
    }
    for(int i=1;i<=n;i++)if(dep[i]==1)ans(1,i),fa[i]=1;
    for(int i=2;i<=d;i++){
        for(int j=1;j<=n;j++)if(dep[j]==i-2)st=j;
        for(int u=1;u<=n;u++)if(dep[u]==i){
            int v=st,w;
            while(dep[v]!=i-1){
                query(u,v,w);
                if(w==0)v=fa[v];
                else v=w;
            }
            ans(u,v);fa[v]=u;
        }
    }
    cout<<"!"<<endl;fflush(stdout);
    for(int i=1;i<n;i++){
        cout<<c[i][0]<<" "<<c[i][1]<<endl;
        fflush(stdout);
    }
    return 0;
}
```
