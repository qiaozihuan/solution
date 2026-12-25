# [P5940](https://www.luogu.com.cn/problem/P5940)      

儿简送。     

发现这个棋子的转移与斐波那契序列的式子很像，令一个棋子摆放方案的权值为 $\sum{f_i\times num_i}$ 的形式，发现无论如何变换权值均不变，于是我们要找到这个权值的一种特殊表达方式。    

从大到小遍历斐波那契，如果当前 $f_i\le val$，就在当前位置放一个棋子，否则不放。这样显然不会出现两个棋子相邻的情况，由 $f_{i-2}+f_{i-1}=f_i$ 和 $f_{i-1}\times 2\ge f_i$ 可得。于是写个高精即可。因为棋子可能会放到负数位置，所以斐波那契需要带一个偏移量。     

代码：   

```cpp
#include<bits/stdc++.h>
using namespace std;
struct BigNum{
    int len;
    char v[4003];
}f[11003],val,bl1,bl2;
int ans[500003],tot,n,k1,k2,k3,k4,k5;
bool grt(BigNum X,BigNum Y){
    if(X.len>Y.len)return true;
    if(X.len<Y.len)return false;
    for(int i=X.len;i>0;i--){
        if(X.v[i]>Y.v[i])return true;
        if(X.v[i]<Y.v[i])return false;
    }
    return true;
}
int main(){
    ios::sync_with_stdio(false);
    f[0].len=1;
    f[0].v[1]=1;
    f[1].len=1;
    f[1].v[1]=1;
    for(int i=2;i<=11000;i++){
        f[i].len=f[i-1].len;
        for(int j=1;j<=f[i].len;j++)f[i].v[j]=f[i-1].v[j]+f[i-2].v[j];
        for(int j=1;j<=f[i].len;j++){
            f[i].v[j+1]+=(f[i].v[j]/10);
            f[i].v[j]%=10;
        }
        if(f[i].v[f[i].len+1]!=0)f[i].len++;
    }
    cin>>n;
    val.len=1;
    while(n--){
        cin>>k1>>k2;
        for(int i=1,j=0;i<=max(val.len,f[k1+800].len);i++){
            k3=(f[k1+800].v[i]*k2+j)+val.v[i];
            val.v[i]=k3%10;
            j=k3/10;
            if(i==val.len&&(j!=0||i<f[k1+800].len))val.len++;
        }
    }
    for(int i=11000;i>0;i--){
        if(!grt(val,f[i]))continue;
        ans[++tot]=i-800;
        for(int j=1;j<=val.len;j++){
            val.v[j]-=f[i].v[j];
            if(val.v[j]<0){
                val.v[j]+=10;
                val.v[j+1]--;
            }
        }
        while(val.len>1&&val.v[val.len]==0)val.len--;
    }
    for(int i=tot;i;i--)cout<<ans[i]<<" ";
    return 0;
}
```
