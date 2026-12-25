其实 kmp 很好想，但是教练让用字符串哈希硬艹，遂有这篇题解。

维护第一个串在每个长度为 $k$ 的区间内对应位置的排名的 hash，与第二个串的排名的 hash 比较，具体可以用树状数组维护小于指定数的数的个数和大于指定数的数对 hash 值的贡献。

code：

```cpp
#include<bits/stdc++.h>
#define int long long
#define maxn 100100
#define ull unsigned long long

using namespace std;

const int base=947;

int n,k,s;
int t1[maxn],t2[maxn],a[maxn],b[maxn],as[maxn],ap=0;
ull p[maxn],h2=0,h1=0,F[maxn],fs=0;

int lowbit(int x){
    return x&(-x);
}

void add(int*f,int w,int v){
    for(;w<=s;w+=lowbit(w)) f[w]+=v;
}

int sum(int*f,int w){
    int v=0;
    for(;w;w-=lowbit(w)) v+=f[w];
    return v;
}

void add(int w,ull v){
    fs+=v;
    for(;w<=s;w+=lowbit(w)) F[w]+=v;
}

ull sum(int w){
    ull v=0;
    for(;w;w-=lowbit(w)) v+=F[w];
    return fs-v;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>k>>s;
    p[0]=1;
    for(int i=1;i<=n;i++) p[i]=p[i-1]*base;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<=k;i++) cin>>b[i];
    for(int i=1;i<=k;i++) add(t1,a[i],1),add(a[i],p[i]),add(t2,b[i],1);
    for(int i=1;i<=k;i++) h1+=p[i]*sum(t1,a[i]-1),h2+=p[i]*sum(t2,b[i]-1);
    if(h1==h2) as[ap++]=1;
    for(int i=k+1,j;i<=n;i++){
        j=i-k;
        h1-=p[j]*sum(t1,a[j]-1),h1-=sum(a[j]);
        add(t1,a[j],-1),add(a[j],-p[j]);
        h1+=sum(a[i]),h1+=p[i]*sum(t1,a[i]-1);
        add(t1,a[i],1),add(a[i],p[i]);
        if(h1==h2*p[j]) as[ap++]=j+1;
    }
    cout<<ap<<"\n";
    for(int i=0;i<ap;i++) cout<<as[i]<<"\n";
    return 0;
}
```
