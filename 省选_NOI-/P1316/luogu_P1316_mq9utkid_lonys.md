## Mivik 写书 题解

### 前言

又是一道求**期望**的组合数学小题。

### 思路

根据**期望**的定义，令期望为 $ans$，$cnt$ 表示所有情况的**权值**之和，可以写出以下的式子：
$$
ans\equiv \frac{cnt}{m^n} \pmod{10^9+7}
$$
假如枚举所有情况，显然会超时超到天上去。

观察到数据范围，发现 $n$ 特别小，在 $10$ 以内。

显而易见的想到**状态枚举**。

考虑使用**容斥原理**进行求解。

我们可以定义一个**二进制状态**，$0$ 表示该位置无限制，$1$ 表示该位置有限制。

可以指定一个子串长度 $i$，对于每个状态的每一位，如果这一位是 $1$，则表示这一位是这个长度为 $i$ 的子串的开头（每个 $1$ 开头的子串相等）。

显然可以将相等转化为第 $1$ 位互相相等，第 $2$ 位互相相等，以此类推。

可以使用**并查集**进行维护。

因为**连通块**之间字符相等，所以打字的方案数就取决与连通块数量 $k$。

对于每一个状态 $i$，根据**容斥原理**，它对答案的贡献 $c$ 即为：

$$
c=(-1)^{\rm{popcount(i)}+1}\cdot m^k
$$

最后，只需累积所有的贡献即可计算。

### 参考代码

::::success[[参考代码](https://www.luogu.com.cn/record/284685323)]

```cpp line-numbers
#include<bits/stdc++.h>
#define lowbit(x) (x&-x)
#define int long long
using namespace std;
constexpr int K=1e9+7;
int n,m;
int f[25];
bool fl[25];
void init(){
    memset(fl,0,sizeof(fl));
    for(int i=1;i<=20;i++){
        f[i]=i;
    }
}
int find(int x){
    if(f[x]!=x)f[x]=find(f[x]);
    return f[x];
}
int fpow(int x,int y){
    int sum=1;
    while(y){
        if(y&1)sum*=x,sum%=K;
        x=x*x;
        x%=K;
        y>>=1;
    }
    return sum;
}
int count(){
    int cnt=0;
    for(int i=1;i<=n;i++){
        int pi=find(i);
        if(!fl[pi]){
            fl[pi]=1;
            cnt++;
        }
    }
    return cnt;
}
signed main(){
    cin>>n>>m;
    int ans=0;
    for(int i=1;i<=n;i++){
        for(int p=1;p<=(1<<n)-1;p++){
            if(n-__lg(lowbit(p))+i-1>n)continue;
            init();
            int j=p;
            int r=-1;
            while(j){
                int t=n-__lg(lowbit(j));
                j-=lowbit(j);
                for(int k=1;k<=i;k++){
                    if(r==-1)continue;
                    if(find(t+k-1)^find(r+k-1)){
                        f[find(t+k-1)]=find(r+k-1);
                    }
                }
                r=t;
            }
            ans+=fpow(-1,__builtin_popcount(p)+1)*fpow(m,count());
            ans=(K+ans%K)%K;
        }
    }
    cout<<ans*fpow(fpow(m,n),K-2)%K;
    return 0;
}   
```

::::
