### 题解

首先显然可以询问 $2n$ 次将矿石分为两类。

考虑整体二分，询问一半的第一类石头将其插入在设备内，接下来询问第二类石头，左右递归即可。

这样询问次数是 $2n + 1.5n \log n$，但依旧不够，还需要优化。

注意到每次操作时都要花费 $0.5n$ 代价将第一类石头分为左右两堆，然后才能二分。

一个想法是不左右平分，改为花费 $x$ 代价将第一类石头分为 $x$ 和 $n-x$ 两堆，代价变为 $x+n$，可以通过 dp 求出最优的 $x$。

设 $f_n$ 表示将 $2n$ 个石头两两匹配花费的最小代价，$f_n=\min\limits_{1 \le x < n} f_x+f_{n-x}+x+n$，可以发现 $x=0.382$ 最优。

但优化后还是过不去，需要加一个剪枝，如果一堆第一类矿石已经完成全部匹配，就不用继续询问了。

### 代码

```
#include <bits/stdc++.h>
using namespace std;
const int N=86005,M=1005,INF=1e9;
const double K=0.381966011;
int Query(int x);
void Answer(int a,int b);
int n,last,d[N],pos[N];
vector<int>a,b;
double f[N];
double val(int x,int y){
    return ((double)x)/(y+1)+((double)y)/(x+1);
}
int query(int x){
    int t=Query(x)-last;
    d[x]^=1;
    last+=t;
    return t;
}
void solve(int m,int op,vector<int>a,vector<int>b){
    if(m==1){
        Answer(a[0],b[0]);
        return;
    }
    int mid=(m+1)>>1;
    vector<int>al,bl,ar,br;
    for(int i=0;i<mid;i++) query(a[i]),al.push_back(a[i]);
    for(int i=mid;i<m;i++) ar.push_back(a[i]);
    int wl=mid,wr=m-mid;
    for(int i=0;i<m;i++){
        int t=query(b[i]);
        if(op){
            if((d[b[i]]==1&&t==1)||(d[b[i]]==0&&t==-1)) bl.push_back(b[i]),wl-k-;
            else br.push_back(b[i]),wr--;
        }
        else{
            if(t==0) bl.push_back(b[i]),wl--;
            else br.push_back(b[i]),wr--;
        }
        if(wl==0){
            for(int j=i+1;j<m;j++)
                br.push_back(b[j]);
            break;
        }
        if(wr==0){
            for(int j=i+1;j<m;j++)
                bl.push_back(b[j]);
            break;
        }
    }
    solve(mid,op^1,al,bl),solve(m-mid,op,ar,br);
}
void Solve(int N){
    n=N;
    f[1]=0,pos[1]=1;
    for(int i=2;i<=n;i++){
        f[i]=INF;
        if(i<=1000){
            for(int j=1;j<i;j++)
                if(f[i]>f[j]+f[i-j]+j+i-val(i,j))
                    f[i]=f[j]+f[i-j]+j+i-val(i,j),pos[i]=j;
        }
        else{
            int j=i*K;
            f[i]=f[j]+f[i-j]+j+i-val(i,j),pos[i]=j;
        }
    }
    for(int i=1;i<=2*n;i++){
        int t=query(i);
        if(t==1) a.push_back(i);
        else b.push_back(i);
    }
    solve(n,1,a,b);
}
```
