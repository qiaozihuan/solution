### 题意简述

给定一个矩阵，每次可以沿着一条横的或纵的对称轴折叠矩阵，输出经过若干次折叠后至少有多少个 $0$ 组成的连通块。

### 做法简析

首先我们可以分别沿横、纵轴折叠。以水平折为例，沿着一条轴折叠时，需要保证所有的行以轴为中心对称，形成一个回文串。这启示我们可以用与 [P8131](https://www.luogu.com.cn/problem/P8131) 类似的方法折叠。

于是，在横、纵两轴上跑两次 Manacher，折叠之后再求一下连通块数量即可。

### code

`vector` 太难了。

```cpp
#include<algorithm>
#include<iostream>
using namespace std;
const int N=1e6+10;
char val[N];
char tmp[N];
int d[N];
int n,m;
int x1,x2,y1,y2;
bool equ(int a,int b){//判断行相等
    a=a*m-m;
    b=b*m-m;
    for(int i=1;i<=m;i++){
        if(val[a+i]!=val[b+i]) return false;
    }
    return true;
}
void Manacher(){
    int c=0,r=0;
    for(int i=1;i<=n;i++){
        d[i]=i>r?0:min(r-i,d[2*c-i]);
        while(i-d[i]>=1 && i+d[i]+1<=n && equ(i-d[i],i+d[i]+1)) d[i]++;
        if(i+d[i]>r){
            r=i+d[i];
            c=i;
        }
    }
    return;
}
pair<int,int> shrink(){//折叠
    int l=1,r=n;
    for(int i=1;i<=n;i++){
        if(i-d[i]+1<=l) l=i+1;
    }
    for(int i=n;i>=l;i--){
        if(i+d[i]>=r) r=i;
    }
    return {l,r};
}
void trans(){//莫名其妙的矩阵转置
    for(int i=1;i<=n*m;i++) tmp[i]=val[i];
    for(int i=0;i<m;i++){
        for(int j=1;j<=n;j++){
            val[i*n+j] = tmp[(j-1)*m+i+1];
        }
    }
    swap(n,m);
}
void fill(int x,int y){//沉岛求连通块
    if(val[x*m-m+y]=='1') return;
    val[x*m-m+y]='1';
    if(x>y1) fill(x-1,y);
    if(x<y2) fill(x+1,y);
    if(y>x1) fill(x,y-1);
    if(y<x2) fill(x,y+1);
}
int count(){//连通块计数
    int cnt=0;
    for(int i=y1;i<=y2;i++){
        for(int j=x1;j<=x2;j++){
            if(val[i*m-m+j]=='0'){
                cnt++;
                fill(i,j);
            }
        }
    }
    return cnt;
}
int solve(){
    cin>>n>>m;
    for(int i=0;i<n;i++){
        for(int j=1;j<=m;j++){
            cin>>val[i*m+j];
        }
    }
    Manacher();
    pair<int,int> r1=shrink();
    trans();
    Manacher();
    pair<int,int> r2=shrink();
    x1=r1.first;
    x2=r1.second;
    y1=r2.first;
    y2=r2.second;
    return count();
}
int main(){
    int t;
    cin>>t;
    while(t--) cout<<solve()<<'\n';
}
```
